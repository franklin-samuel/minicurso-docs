# Criando o seu repositório a partir do template

Antes de rodar qualquer coisa, você precisa ter o código na sua máquina **e** num repositório que seja seu. Isso é obrigatório: o pipeline, os secrets e o deploy automático só funcionam em um repositório do qual você é dono.

Para isso o minicurso usa **templates**. Esta página mostra como criar o seu repositório a partir deles, pelo site do GitHub, e como trazê-lo para o computador com o terminal.

## Os dois templates

| Template | Para quê | Quando usa |
|---|---|---|
| [api-deploy-free-minicurso-etal](https://github.com/franklin-samuel/api-deploy-free-minicurso-etal) | API FastAPI | Já neste momento |
| [frontend-deploy-free-minicurso-etal](https://github.com/franklin-samuel/frontend-deploy-free-minicurso-etal) | Front-end React + Vite | No Momento 4 (pode criar já) |

## Template, fork e clone: qual a diferença?

| Termo | O que faz |
|---|---|
| **Template** | Cria um repositório **novo e seu**, com os arquivos do original e **sem o histórico** dele |
| **Fork** | Cria uma cópia ligada ao original, pensada para propor mudanças a ele |
| **Clone** | Baixa um repositório do GitHub para o seu computador |

{% hint style="warning" %}
**Não clone o template diretamente.** Se você clonar o repositório do instrutor, não vai conseguir dar `push` (ele não é seu) e não vai ter onde configurar secrets. O caminho certo é: **criar o seu repositório a partir do template** e só então **clonar o seu**.
{% endhint %}

## Passo a passo

### 1. Criar o repositório a partir do template

1. Entre no GitHub e abra o template da API: https://github.com/franklin-samuel/api-deploy-free-minicurso-etal
2. Clique no botão verde **Use this template** e depois em **Create a new repository**.
3. Em **Owner**, deixe a **sua conta**.
4. Em **Repository name**, escolha um nome. Sugestão: `achados-api`.
5. Deixe como **Public** (ou **Private**, se preferir; para o minicurso funciona nos dois).
6. Clique em **Create repository**.

O GitHub abre o repositório novo, já na sua conta.

### 2. Clonar o seu repositório

1. No **seu** repositório, clique no botão verde **Code**.
2. Na aba **HTTPS**, copie a URL.
3. No terminal, vá até a pasta onde guarda seus projetos e rode:

```bash
git clone https://github.com/SEU_USUARIO/achados-api.git
cd achados-api
```

Troque `SEU_USUARIO` pelo seu usuário do GitHub.

## Autenticação: o GitHub não aceita sua senha

Ao clonar um repositório **privado**, ou ao dar `git push`, o Git pode pedir usuário e senha. O GitHub **não aceita mais a senha da conta** nesse caso. Use o **Git Credential Manager**, que acompanha o Git no Windows: ele abre uma janela do navegador para você entrar na sua conta. Em geral, basta fazer o login uma vez.

## Conferir se deu certo

Dentro da pasta do projeto:

```bash
git remote -v
```

A saída deve mostrar a URL com o **seu usuário**:

```
origin  https://github.com/SEU_USUARIO/achados-api.git (fetch)
origin  https://github.com/SEU_USUARIO/achados-api.git (push)
```

Se aparecer `franklin-samuel`, você clonou o template em vez do seu repositório. Apague a pasta e refaça a partir do Passo 1.

Para abrir o projeto no VS Code:

```bash
code .
```

## Repita para o front-end

Faça o mesmo processo com o template do front-end: https://github.com/franklin-samuel/frontend-deploy-free-minicurso-etal. Clique em **Use this template**, dê um nome ao repositório (sugestão: `achados-front`) e clone:

```bash
git clone https://github.com/SEU_USUARIO/achados-front.git
```

{% hint style="info" %}
Guarde o **seu usuário do GitHub** e o **nome dos dois repositórios**. Eles são usados mais adiante, na configuração do pipeline e do Vercel.
{% endhint %}

## Se der erro

| Sintoma | Causa provável |
|---|---|
| `fatal: repository ... not found` | Usuário ou nome do repositório digitado errado, ou o repositório é privado e você não está logado |
| `Authentication failed` ou pedido de senha que não funciona | O GitHub não aceita senha da conta. Use o Git Credential Manager |
| Não aparece o botão **Use this template** | Você não está logado no GitHub. Se estiver logado e mesmo assim não aparecer, avise o instrutor |
| `A repository with this name already exists` | Você já tem um repositório com esse nome. Escolha outro |
| Erro dizendo que a pasta já é um repositório Git | Você está dentro de outro projeto. Volte uma pasta (`cd ..`) e clone de novo |
