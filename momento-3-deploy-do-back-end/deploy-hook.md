# Deploy hook: CI/CD completo

Até aqui, o pipeline testa o código, constrói a imagem e a envia ao Docker Hub. Mas **a API no Render não atualiza sozinha**: serviços criados a partir de uma imagem não são redeployados automaticamente quando uma imagem nova é publicada. Hoje você precisaria clicar em **Manual Deploy** a cada mudança.

O **deploy hook** fecha esse ciclo. É uma URL secreta do Render: quando o pipeline faz uma requisição para ela, o Render baixa a imagem nova e reinicia o serviço.

```
push na main → lint → testes → build → push da imagem → deploy hook → Render atualiza
```

## Passo 1: copiar o deploy hook no Render

1. Abra o serviço da API no Render.
2. Vá em **Settings**.
3. Procure a seção **Deploy Hook** e copie a URL. Ela tem este formato:

```
https://api.render.com/deploy/srv-XXXXXXXX?key=YYYYYYYY
```

{% hint style="danger" %}
Essa URL é um **segredo**. Quem a tiver pode disparar deploys do seu serviço. Não coloque no código nem compartilhe.
{% endhint %}

## Passo 2: criar o secret no GitHub

Do mesmo jeito que você cadastrou os secrets do Docker Hub, no repositório do **back-end**:

1. **Settings → Secrets and variables → Actions → New repository secret**.
2. Preencha:

| Name | Secret |
|---|---|
| `RENDER_DEPLOY_HOOK` | A URL completa copiada do Render, incluindo `?key=...` |

3. Clique em **Add secret**.

Agora o repositório tem três secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD` e `RENDER_DEPLOY_HOOK`.

## Passo 3: adicionar o passo no workflow

No `.github/workflows/deploy-pipeline.yml`, acrescente este passo **no final**, depois do `Push Docker image`:

```yaml
      - name: Trigger Render Deploy
        env:
          RENDER_DEPLOY_HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}
        run: |
          curl -fsS -X POST "$RENDER_DEPLOY_HOOK&imgURL=${IMAGE//\//%2F}%3A${TAG}"
```

### Entendendo o comando

| Trecho | O que faz |
|---|---|
| `env: RENDER_DEPLOY_HOOK` | Entrega o secret ao passo como variável de ambiente |
| `curl -X POST` | Faz a requisição para o hook |
| `-f` | Faz o `curl` falhar se o Render responder com erro (assim o pipeline fica vermelho) |
| `-sS` | Fica em silêncio, mas ainda mostra mensagens de erro |
| `$RENDER_DEPLOY_HOOK&imgURL=...` | O hook já termina com `?key=...`, então o parâmetro extra entra com `&` |
| `imgURL` | Diz ao Render **qual imagem** implantar |

### O parâmetro `imgURL`

Queremos que o Render implante exatamente a imagem que acabou de ser construída, com a tag `sha-<commit>`. O valor precisa estar com **codificação de URL**:

* `${IMAGE//\//%2F}` troca cada `/` do nome da imagem por `%2F`.
* `%3A` é o caractere `:` codificado.
* `${TAG}` é a tag do commit.

O resultado, para um commit de exemplo, é:

```
&imgURL=docker.io%2FSEU_USUARIO%2Fachados-e-perdidos-backend%3Asha-3f2a9c1...
```

{% hint style="warning" %}
O Render exige que tudo no `imgURL`, **exceto a tag**, seja igual à imagem cadastrada no serviço (`docker.io/SEU_USUARIO/achados-e-perdidos-backend`). Se o `IMAGE` do workflow for diferente, o Render rejeita o deploy.
{% endhint %}

## Passo 4: commitar e testar

```bash
git add .github/workflows/deploy-pipeline.yml
git commit -m "Dispara deploy no Render"
git push
```

Para ver o ciclo completo funcionando, faça uma mudança pequena e visível na API. Por exemplo, altere a resposta do `/health` em `app/main.py`, e dê commit e push.

## Resultado esperado

1. Na aba **Actions**, todos os passos ficam verdes, inclusive **Trigger Render Deploy**.
2. No Render, abra a aba **Events** do serviço: aparece um deploy novo, disparado pelo hook.
3. Quando o status voltar a **Live**, a URL pública já reflete a sua mudança.

{% hint style="success" %}
A partir de agora, todo `git push` na `main` leva o código, passando pelos testes, até a internet, sem você tocar em nada.
{% endhint %}

## Se der erro

| Sintoma | Causa provável |
|---|---|
| **Trigger Render Deploy** falha com erro `401` | A chave (`key`) do hook está ausente ou inválida. Confira se copiou a URL inteira, com `?key=...` |
| Falha com erro `404` | O hook é de outro serviço, ou foi regenerado no Render e o secret ainda guarda o valor antigo. Copie de novo e atualize o secret |
| Falha com erro `400` ou o Render rejeita o deploy | O `imgURL` não bate com a imagem do serviço. Confira o `IMAGE` no workflow |
| `curl: (3) URL rejected` ou URL vazia | O secret `RENDER_DEPLOY_HOOK` não existe ou tem nome diferente |
| O passo fica verde, mas o Render não mostra mudança | Já havia um deploy em andamento. O Render inicia o novo quando o atual terminar. Aguarde |
| O pipeline não dispara o deploy quando lint ou testes falham | É o esperado: o job para antes e nada é publicado |
