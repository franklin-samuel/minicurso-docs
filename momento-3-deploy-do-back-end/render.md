# Deploy no Render

A imagem já está no Docker Hub. Agora vamos pedir para o **Render** baixá-la e colocá-la no ar com uma URL pública.

{% hint style="info" %}
Neste passo o deploy vai **falhar de propósito**. Vamos colocar as variáveis de ambiente locais, que não funcionam na nuvem, e isso mostra por que precisamos de um banco de dados online. Esse é o gancho para o próximo passo.
{% endhint %}

## Passo 1: criar o serviço

1. Acesse https://render.com e crie uma conta ou faça login.
2. Crie um novo projeto (**New Project**).
3. Dentro dele, clique em **Create new service**.
4. Escolha **Web Service**.
5. Em vez de conectar um repositório, escolha **Existing Image**.
6. No campo da imagem, informe:

```
docker.io/SEU_USUARIO/achados-e-perdidos-backend:latest
```

Troque `SEU_USUARIO` pelo seu usuário do Docker Hub. Clique em **Connect** (ou **Next**).

{% hint style="info" %}
O Render só encontra essa imagem se a tag `latest` existir no Docker Hub. Ela é publicada pelo workflow, então confirme antes que a execução na aba **Actions** terminou com sucesso e que `latest` aparece na aba **Tags** do repositório.
{% endhint %}

## Passo 2: configurar o serviço

Com a imagem reconhecida, preencha as informações do serviço:

1. Dê um **nome** ao serviço. Ele vai compor a URL pública.
2. Escolha a **região** mais próxima de você.
3. Em **Instance Type**, escolha a opção **Free** (gratuita).

## Passo 3: variáveis de ambiente

Na seção **Environment Variables**, adicione as mesmas variáveis do seu `.env` local:

| Nome | Valor |
|---|---|
| `DATABASE_URL` | O valor do seu `.env` (`postgresql+psycopg://postgres:postgres@localhost:5432/achados`) |
| `CORS_ORIGINS` | O valor do seu `.env` |

Cole os valores locais mesmo, **sabendo que estão errados para a nuvem**.

## Passo 4: criar o serviço

Clique em **Deploy Web Service** (ou **Create Web Service**) e acompanhe os logs.

## Resultado esperado: o deploy falha

O deploy não conclui, e o log mostra um erro de conexão com o banco, vindo do `alembic upgrade head`, que o container roda ao iniciar.

Isso é esperado, e o motivo é:

* A `DATABASE_URL` aponta para `localhost`.
* Dentro do Render, `localhost` é o próprio container, onde não existe nenhum Postgres.
* A API depende do banco e roda as migrações ao subir, então o container cai.

{% hint style="success" %}
Descobrimos o que falta: um **banco PostgreSQL acessível pela internet**. É isso que criamos no próximo passo, com o Neon.
{% endhint %}

## Se der erro

| Sintoma | Causa provável |
|---|---|
| O Render diz que não encontrou ou não conseguiu baixar a imagem | A tag `latest` não existe no Docker Hub. Confira se o workflow rodou com sucesso, se o `IMAGE` tem o seu usuário e se o nome digitado no Render é igual ao da imagem |
| O Render pede credenciais para baixar a imagem | O repositório no Docker Hub está **privado**. Deixe-o público ou informe as credenciais ao Render |
| O serviço não aparece como **Free** | Verifique o **Instance Type** antes de criar |
