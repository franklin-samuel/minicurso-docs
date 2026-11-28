# Conta no Docker Hub

No Momento 1 você criou uma imagem na sua máquina. Para o Render (e qualquer servidor) conseguir usá-la, ela precisa estar guardada em um lugar acessível pela internet. Esse lugar é um **registry**, e o mais conhecido é o **Docker Hub**.

O fluxo que vamos montar é este:

```
seu código → GitHub → GitHub Actions (build) → Docker Hub (imagem) → Render (deploy)
```

Neste passo você só precisa da conta. O envio da imagem fica a cargo do pipeline, nas próximas páginas.

## Passo 1: criar a conta

1. Acesse https://hub.docker.com e clique em **Sign up**.
2. Preencha e-mail, nome de usuário e senha. Você também pode entrar com a conta do GitHub.
3. Confirme o e-mail pelo link que o Docker Hub enviar.
4. Escolha o plano **Personal (gratuito)**. Não é preciso cadastrar cartão.

{% hint style="info" %}
**Escolha bem o nome de usuário.** Ele faz parte do nome de todas as suas imagens, no formato `usuario/nome-da-imagem` (por exemplo, `samuel/achados-api`). Ele aparece em portfólio e em comandos, então prefira algo simples e profissional.
{% endhint %}

## Passo 2: conferir o login no terminal

Com o Docker aberto, rode:

```bash
docker login
```

Siga as instruções: o comando mostra um código e um endereço para você autorizar o acesso pelo navegador. Se preferir, informe usuário e senha.

## Resultado esperado

O terminal deve responder:

```
Login Succeeded
```

Anote o seu **nome de usuário** e lembre da sua **senha**: os dois serão usados no próximo passo, ao cadastrar os secrets do GitHub Actions. O nome de usuário também será usado na criação do serviço no Render.

## Se der erro

| Sintoma | Causa provável |
|---|---|
| Não chega o e-mail de confirmação | Verifique o spam. Se não houver, peça o reenvio no painel do Docker Hub |
| `Cannot connect to the Docker daemon` | O Docker Desktop não está aberto |
| `unauthorized: incorrect username or password` | Use o nome de usuário, não o e-mail, ou confira a senha |
