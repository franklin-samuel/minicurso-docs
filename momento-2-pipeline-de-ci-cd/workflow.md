# Workflow: lint, testes, build e push

Agora vamos fazer o GitHub trabalhar por você: a cada `push` na branch `main`, ele verifica o código (lint e testes), constrói a imagem Docker e envia para o Docker Hub, sem você rodar nada na mão.

Isso é **CI/CD**:

* **CI (integração contínua):** a cada mudança, o código é preparado e verificado automaticamente.
* **CD (entrega contínua):** o resultado vai para onde precisa ir, sem passos manuais.

Nesta etapa o workflow faz lint, testes, build e push. O deploy automático no Render entra no Momento 3, com o [deploy hook](../momento-3-deploy-do-back-end/deploy-hook.md).

## Pré-requisito

Os secrets `DOCKER_USERNAME` e `DOCKER_PASSWORD` precisam existir no seu repositório. Veja [Secrets do GitHub Actions](secrets-github.md).

## Passo 1: criar o arquivo do workflow

O GitHub Actions lê os workflows da pasta `.github/workflows/`. Crie o arquivo:

{% code title=".github/workflows/deploy-pipeline.yml" %}
```yaml
name: Deploy Pipeline

on:
  push:
    branches: [main]

env:
  IMAGE: docker.io/SEU_USUARIO/achados-e-perdidos-backend
  TAG: sha-${{ github.sha }}

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install uv
        uses: astral-sh/setup-uv@v5

      - name: Install dependencies
        run: uv sync --frozen

      - name: Lint
        run: uv run ruff check .

      - name: Testes
        run: uv run pytest

      - name: Login Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build Docker image
        run: docker build -t $IMAGE:$TAG -t $IMAGE:latest .

      - name: Push Docker image
        run: |
          docker push $IMAGE:$TAG
          docker push $IMAGE:latest
```
{% endcode %}

{% hint style="danger" %}
**Troque `SEU_USUARIO` pelo seu nome de usuário do Docker Hub.** Se deixar o de outra pessoa, o push será negado: você só pode enviar imagens para o seu próprio namespace.
{% endhint %}

## Entendendo o arquivo

### Gatilho

```yaml
on:
  push:
    branches: [main]
```

O workflow roda sempre que alguém dá push na `main`.

### Variáveis do workflow

```yaml
env:
  IMAGE: docker.io/SEU_USUARIO/achados-e-perdidos-backend
  TAG: sha-${{ github.sha }}
```

* `IMAGE` é o nome completo da imagem: `registry/usuário/nome`.
* `TAG` identifica a versão. Usamos `sha-` seguido do hash do commit (`github.sha`), então **cada commit gera uma tag única**.

Cada build recebe **duas tags**: a `sha-...` e a `latest`.

| Tag          | Para quê                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| `sha-<hash>` | Identifica exatamente qual commit gerou a imagem. Serve para rastrear e voltar para uma versão anterior |
| `latest`     | Sempre aponta para a imagem mais recente. É a que o Render vai usar                                     |

{% hint style="info" %}
`latest` não é mágica: é só o nome de uma tag, e o Docker Hub só a tem se alguém a enviar. Por isso o workflow a publica a cada push, e ela sempre aponta para a última versão.
{% endhint %}

### Os passos do job

| Passo                    | O que faz                                                                                                                                    |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Checkout Code**        | Baixa o código do repositório para a máquina do GitHub                                                                                       |
| **Set up Python**        | Instala o Python 3.12                                                                                                                        |
| **Install uv**           | Instala o uv                                                                                                                                 |
| **Install dependencies** | Instala as dependências do projeto com `uv sync --frozen`, respeitando o `uv.lock`. Aqui entram também as de desenvolvimento (ruff e pytest) |
| **Lint**                 | Roda o `ruff check` e acusa erros de estilo e código suspeito, como imports sem uso                                                          |
| **Testes**               | Roda o `pytest`. Os testes usam um banco SQLite em memória, então não precisam do Postgres                                                   |
| **Login Docker Hub**     | Autentica no Docker Hub usando os secrets                                                                                                    |
| **Build Docker image**   | Constrói a imagem com o `Dockerfile` do Momento 1 e aplica as duas tags (`$IMAGE:$TAG` e `$IMAGE:latest`)                                    |
| **Push Docker image**    | Envia as duas tags para o Docker Hub                                                                                                         |

{% hint style="info" %}
**A ordem importa.** Lint e testes vêm antes do login, do build e do push. Se qualquer um falhar, o job para ali e **a imagem não é publicada**. Assim, código quebrado nunca chega ao Docker Hub, e depois nem ao Render.
{% endhint %}

Cada `uses:` é uma **action** pronta, mantida pela comunidade ou pelo próprio GitHub. Elas evitam que você escreva à mão coisas como instalar Python ou fazer login. O `@v4` fixa a versão da action.

## Passo 2: subir para o GitHub

```bash
git add .github/workflows/deploy-pipeline.yml
git commit -m "Adiciona workflow de build e push"
git push
```

## Passo 3: acompanhar a execução

1. No repositório, abra a aba **Actions**.
2. Clique na execução **Deploy Pipeline** mais recente.
3. Abra o job **build** e veja cada passo rodando em tempo real.

Um ícone verde significa que tudo passou. Um vermelho indica o passo que falhou, e você pode clicar nele para ler o log.

## Resultado esperado

* Todos os passos do job **build** ficam verdes, incluindo **Lint** e **Testes**.
* No Docker Hub, dentro do repositório `achados-e-perdidos-backend`, na aba **Tags**, aparecem `sha-<hash do commit>` e `latest`, ambas com a data do último push.

{% hint style="info" %}
O Docker Hub cria o repositório automaticamente no primeiro push. Se ele aparecer como **privado**, o Render precisará de credenciais para baixar a imagem. Veremos isso no Momento 3.
{% endhint %}

## Se der erro

| Sintoma                                                                                     | Causa provável                                                                                            |
| ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| A aba **Actions** não mostra nenhuma execução                                               | O arquivo não está em `.github/workflows/`, a extensão não é `.yml`, ou o push não foi na `main`          |
| Falha em **Login Docker Hub** com `unauthorized`                                            | Secret com nome diferente, valor errado ou espaço sobrando                                                |
| Falha em **Push Docker image** com `denied` ou `requested access to the resource is denied` | O `IMAGE` aponta para o usuário de outra pessoa. Troque pelo seu                                          |
| Falha em **Lint**                                                                           | O `ruff` encontrou problemas. Rode `uv run ruff check .` localmente, corrija (ou use `--fix`) e dê commit |
| Falha em **Testes**                                                                         | Algum teste quebrou. Rode `uv run pytest` localmente, veja o erro, corrija e dê commit                    |
| Falha em **Install dependencies**                                                           | `uv.lock` desatualizado em relação ao `pyproject.toml`. Rode `uv lock` localmente e dê commit             |
| Erro de sintaxe no workflow                                                                 | Indentação do YAML. Use sempre espaços, nunca tabs                                                        |
