# Dockerfile: empacotando a API

Até aqui a API roda na sua máquina porque você instalou Python, uv e as dependências nela. Em outro computador, ou num servidor, nada disso existe. O **Docker** resolve isso: você descreve o ambiente uma vez e ele roda igual em qualquer lugar.

## Conceitos rápidos

| Termo | O que é |
|---|---|
| **Imagem** | Um "pacote" pronto com o sistema, o Python, as dependências e o seu código |
| **Container** | Uma imagem em execução |
| **Dockerfile** | A receita que diz como montar a imagem |
| **Registry** | Onde as imagens ficam guardadas (o Docker Hub, que usaremos no Momento 2) |

## Passo 1: criar o `.dockerignore`

Na raiz do projeto, crie o arquivo `.dockerignore`. Ele lista o que **não** deve entrar na imagem.

{% code title=".dockerignore" %}
```
.venv/
.git/
.idea/
.env
__pycache__/
*.pyc
.pytest_cache/
.ruff_cache/
tests/
```
{% endcode %}

Por quê:

* `.venv/` e `__pycache__/`: são artefatos da sua máquina. A imagem instala as dependências por conta própria.
* `.git/`, `.idea/` e caches: só deixam a imagem maior sem ajudar em nada.
* `.env`: pode ter segredos. **Nunca** coloque credenciais dentro de uma imagem. Em produção, as variáveis entram de fora (Momento 3).
* `tests/`: os testes rodam no pipeline (Momento 2), não dentro da imagem de produção.

## Passo 2: criar o `Dockerfile`

Ainda na raiz do projeto, crie o arquivo `Dockerfile`:

{% code title="Dockerfile" %}
```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN pip install uv

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY . .

ENV PATH="/app/.venv/bin:$PATH"

EXPOSE 8000

CMD sh -c "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"
```
{% endcode %}

### Linha por linha

| Instrução | O que faz |
|---|---|
| `FROM python:3.12-slim` | Ponto de partida: Linux enxuto com Python 3.12, a mesma versão do projeto |
| `WORKDIR /app` | Define `/app` como pasta de trabalho dentro da imagem |
| `RUN pip install uv` | Instala o uv, que usamos para instalar as dependências |
| `COPY pyproject.toml uv.lock ./` | Copia **só** os arquivos de dependências primeiro |
| `RUN uv sync --frozen --no-dev --no-install-project` | Instala as dependências exatas do `uv.lock`, sem as de desenvolvimento (pytest, ruff) |
| `COPY . .` | Agora copia o resto do código |
| `ENV PATH="/app/.venv/bin:$PATH"` | Faz os comandos `alembic` e `uvicorn` virem do ambiente virtual criado pelo uv |
| `EXPOSE 8000` | Documenta a porta em que a API escuta |
| `CMD ...` | Comando executado ao iniciar o container |

{% hint style="info" %}
**Por que copiar as dependências antes do código?** O Docker guarda cada instrução em cache. Como o código muda toda hora e as dependências quase nunca, separando os dois o Docker só reinstala as dependências quando o `uv.lock` muda. O build fica muito mais rápido.
{% endhint %}

### O comando de inicialização

```bash
alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}
```

Ele faz duas coisas, nesta ordem:

1. `alembic upgrade head` aplica as migrações no banco, então a tabela existe antes de a API receber requisições.
2. `uvicorn ...` sobe a API.

Dois detalhes importantes:

* `--host 0.0.0.0` faz a API aceitar conexões de fora do container. Com o padrão (`127.0.0.1`) ela só responderia dentro dele.
* `${PORT:-8000}` usa a variável `PORT` se existir e `8000` se não. Plataformas como o Render definem a porta por essa variável.

{% hint style="warning" %}
Como as migrações rodam na inicialização, o container precisa da `DATABASE_URL` e de um banco acessível para subir. Sem isso, ele cai logo no `alembic`.
{% endhint %}

## Passo 3: construir a imagem

Na raiz do projeto:

```bash
docker build -t achados-api .
```

* `-t achados-api` dá um nome (tag) à imagem.
* O `.` diz que o contexto de build é a pasta atual.

Confira que a imagem existe:

```bash
docker images
```

## Passo 4: rodar o container

Suba o banco local, como no passo de rodar a API:

```bash
docker compose up -d db
```

Depois rode a API em um container:

```bash
docker run --rm -p 8000:8000 \
  -e DATABASE_URL=postgresql+psycopg://postgres:postgres@host.docker.internal:5432/achados \
  -e CORS_ORIGINS=http://localhost:5173 \
  achados-api
```

| Parte | Significado |
|---|---|
| `--rm` | Apaga o container quando ele para |
| `-p 8000:8000` | Liga a porta 8000 da sua máquina à porta 8000 do container |
| `-e VARIAVEL=valor` | Passa uma variável de ambiente para dentro do container |

{% hint style="warning" %}
Dentro do container, `localhost` é **o próprio container**, não a sua máquina. Por isso a `DATABASE_URL` usa `host.docker.internal`, que aponta para o seu computador, onde o banco está rodando.

No Linux esse nome não existe por padrão. Adicione `--add-host=host.docker.internal:host-gateway` ao `docker run`.
{% endhint %}

## Resultado esperado

Abra http://localhost:8000/health e você deve ver:

```json
{"status": "ok"}
```

A documentação interativa continua em http://localhost:8000/docs.

## Se der erro

| Sintoma | Causa provável |
|---|---|
| `Cannot connect to the Docker daemon` | O Docker Desktop não está aberto |
| O container sobe e cai logo, com erro de conexão no log | O banco não está de pé (`docker compose up -d db`) ou a `DATABASE_URL` usa `localhost` em vez de `host.docker.internal` |
| `port is already allocated` | Outra coisa usa a porta 8000. Pare o `fastapi dev` ou troque para `-p 8001:8000` |
| Build muito lento toda vez | Verifique se o `.dockerignore` existe e se o `COPY pyproject.toml uv.lock` vem antes do `COPY . .` |

## Resumo

* O `.dockerignore` mantém a imagem pequena e sem segredos.
* O `Dockerfile` descreve o ambiente e como iniciar a API.
* A imagem é a mesma em qualquer lugar. É ela que vamos publicar no Docker Hub no próximo momento.
