# Banco de dados no Neon

O deploy anterior falhou porque a API tentou se conectar a um Postgres em `localhost`, que não existe dentro do Render. Precisamos de um banco **acessível pela internet**. O **Neon** oferece PostgreSQL gratuito na nuvem.

## Passo 1: criar o projeto no Neon

1. Acesse https://neon.tech e crie uma conta ou faça login.
2. Clique em **New Project**.
3. Dê um nome ao projeto (por exemplo, `achados`).
4. Em **Region**, escolha **AWS US West 2 (Oregon)**.

{% hint style="info" %}
**Por que Oregon?** O banco e a API conversam o tempo todo. Quanto mais perto um do outro, menor a latência de cada consulta. Crie o serviço do Render também em **Oregon** (você escolheu a região ao criá-lo) para que os dois fiquem na mesma região.
{% endhint %}

5. Crie o projeto. O Neon já cria um banco chamado `neondb`.

## Passo 2: copiar a URL de conexão

1. No painel do projeto, clique no botão **Connect**.
2. Copie a **connection string**. Ela terá este formato:

```
postgresql://neondb_owner:SUA_SENHA@ep-exemplo-pooler.c-4.us-west-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require
```

{% hint style="danger" %}
Essa URL contém a **senha do banco**. Trate-a como um segredo: não coloque no código, em prints, nem em mensagens públicas. Se ela vazar, gere uma nova senha no painel do Neon.
{% endhint %}

## Passo 3: converter a URL para o formato da API

A API usa o SQLAlchemy com o driver `psycopg`. Para ele, a URL precisa informar o driver logo no início. O Neon entrega `postgresql://`, e a API espera `postgresql+psycopg://`.

**A conversão é só trocar o começo da URL.** Todo o resto continua igual.

| | URL |
|---|---|
| Neon entrega | `postgresql://`**neondb_owner:SUA_SENHA@ep-exemplo-pooler...** |
| A API espera | `postgresql+psycopg://`**neondb_owner:SUA_SENHA@ep-exemplo-pooler...** |

A URL final fica assim:

```
postgresql+psycopg://neondb_owner:SUA_SENHA@ep-exemplo-pooler.c-4.us-west-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require
```

### Entendendo as partes

É a mesma estrutura da URL local que você já usa no `.env`:

```
postgresql+psycopg://  USUARIO : SENHA  @  HOST  /  BANCO  ?  OPÇÕES
```

| Parte | Local | Neon |
|---|---|---|
| Driver | `postgresql+psycopg://` | `postgresql+psycopg://` |
| Usuário | `postgres` | `neondb_owner` |
| Senha | `postgres` | a que o Neon gerou |
| Host | `localhost:5432` | `ep-...neon.tech` |
| Banco | `achados` | `neondb` |
| Opções | nenhuma | `sslmode=require&channel_binding=require` |

As opções no final (`sslmode` e `channel_binding`) exigem conexão criptografada. O Neon só aceita conexões assim, então **não remova**.

## Passo 4: colocar a URL no Render

1. Abra o seu serviço no Render.
2. Vá em **Environment**.
3. Edite a variável `DATABASE_URL` e cole a URL já convertida (com `postgresql+psycopg://`).
4. Salve.

## Passo 5: refazer o deploy

Alterar a variável pode não reiniciar o serviço sozinho. Faça o deploy manualmente:

1. No serviço do Render, clique em **Manual Deploy**.
2. Escolha **Deploy latest reference**.

O Render reinicia o container. Ao subir, ele roda `alembic upgrade head`, que cria as tabelas no banco do Neon, e depois inicia a API.

## Resultado esperado

* Nos logs, o Alembic aplica a migração e o Uvicorn inicia sem erro.
* O serviço fica com status **Live**.
* Abra a URL pública do serviço acrescentando `/health`:

```
https://NOME-DO-SERVICO.onrender.com/health
```

Resposta:

```json
{"status": "ok"}
```

A documentação interativa fica em `/docs`, na mesma URL.

{% hint style="success" %}
Sua API está no ar, com banco na nuvem e acessível por uma URL pública.
{% endhint %}

## Se der erro

| Sintoma | Causa provável |
|---|---|
| `Can't load plugin: sqlalchemy.dialects:postgresql` ou erro de driver | Faltou trocar o início da URL para `postgresql+psycopg://` |
| `password authentication failed` | Senha errada na URL, ou um espaço sobrando no começo ou no fim |
| Erro de conexão ou timeout | A URL foi copiada incompleta. Confira host, banco e as opções no final |
| O serviço continua com a configuração antiga | Faltou o **Manual Deploy**. Rode **Deploy latest reference** |
| Erro de SSL | As opções `?sslmode=require&...` foram removidas da URL |
