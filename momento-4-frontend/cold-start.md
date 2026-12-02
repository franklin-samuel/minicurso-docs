# Cold start: mantendo a API acordada com o Uptime Robot

Se você abriu o front-end depois de um tempo parado, deve ter notado: a primeira requisição demorou muito, e as seguintes foram rápidas. Esse é o **cold start**, e é o último ajuste para o projeto ficar agradável de usar.

## O que acontece

No plano gratuito, o Render **desliga o serviço** quando ele fica 15 minutos sem receber requisições. Quando chega uma nova requisição, ele precisa ligar o container de novo antes de responder, e isso leva em torno de um minuto.

```
15 min sem tráfego → serviço dorme → próxima requisição acorda (demora) → serviço volta a responder
```

Para quem acessa o seu portfólio, isso parece uma página quebrada.

## A solução

Se alguém "visitar" a API a cada poucos minutos, ela nunca passa 15 minutos parada e não dorme. Vamos usar o **Uptime Robot**, um serviço de monitoramento gratuito que faz exatamente isso: ele verifica se o seu site está no ar em intervalos regulares, e cada verificação conta como tráfego para o Render.

O plano gratuito do Uptime Robot permite 50 monitores, com verificações a cada 5 minutos, suficiente para manter a API acordada.

## Qual endereço monitorar

Use a rota `/health` da sua API:

```
https://NOME-DO-SERVICO.onrender.com/health
```

Ela só devolve `{"status": "ok"}`, sem consultar o banco, então é leve e barata de chamar a cada 5 minutos.

## Passo 1: criar a conta

1. Acesse https://dashboard.uptimerobot.com e crie uma conta (ou faça login).
2. Confirme o e-mail, se for pedido.

## Passo 2: criar o monitor de website (HTTP)

Este é o monitor que **mantém a API acordada**.

1. No painel, clique em **Add New Monitor**.
2. Em **Monitor Type**, escolha **HTTP(s)**, o monitoramento de website.
3. Em **Friendly Name**, dê um nome. Sugestão: `achados-api`.
4. Em **URL**, cole o endereço completo:

   ```
   https://NOME-DO-SERVICO.onrender.com/health
   ```

5. Em **Monitoring Interval**, deixe **5 minutes**.
6. Em notificações (**Alert contacts**), marque o seu e-mail para ser avisado se a API cair.
7. Clique em **Create Monitor**.

Em alguns segundos o monitor aparece com o status **Up**.

## Passo 3: criar o monitor de ping

1. Clique em **Add New Monitor** de novo.
2. Em **Monitor Type**, escolha **Ping**.
3. Em **Friendly Name**, use `achados-api-ping`.
4. Em **IP or Host** (**URL or IP**), informe apenas o domínio, **sem** `https://` e **sem** caminho:

   ```
   NOME-DO-SERVICO.onrender.com
   ```

5. Mantenha o intervalo de **5 minutes**, marque o seu e-mail e clique em **Create Monitor**.

### Qual a diferença entre os dois?

| Monitor | O que verifica | Mantém a API acordada? |
|---|---|---|
| **HTTP(s)** | Faz uma requisição à rota `/health` e confere se a resposta é válida | **Sim**: é tráfego HTTP de verdade |
| **Ping** | Confere se o servidor responde na rede | **Não**: o Render conta tráfego de requisições HTTP e de WebSocket, e o ping não é nenhum dos dois |

Os dois são úteis: o HTTP diz se a **aplicação** está funcionando, e o ping diz se o **servidor** está alcançável. Se só o HTTP cair, o problema está na API. Se os dois caírem, o problema é de rede ou do servidor.

{% hint style="warning" %}
**O monitor de ping não evita o cold start.** Quem faz isso é o monitor HTTP. Não remova o HTTP achando que o ping basta.
{% endhint %}

## Conferir se funcionou

1. No painel do Uptime Robot, os dois monitores devem estar **Up** (verdes).
2. No Render, abra a aba **Logs** do serviço. A cada 5 minutos aparece uma requisição `GET /health`.
3. Espere mais de 15 minutos sem abrir o front-end e abra a URL do Vercel. A lista deve carregar na hora, sem a demora de antes.

{% hint style="success" %}
Sua API agora fica acordada o tempo todo, de graça.
{% endhint %}

## Limites que você precisa conhecer

* **Horas gratuitas do Render.** O Render dá 750 horas gratuitas por mês para todo o seu workspace, e um serviço ligado o mês inteiro consome cerca de 744 horas. Com **um** serviço acordado, você cabe. Se criar um segundo serviço gratuito e mantê-lo acordado também, as horas acabam e o Render suspende os serviços gratuitos até o mês seguinte.
* **O Render pode reiniciar o serviço a qualquer momento**, mesmo no plano gratuito. Algum cold start ocasional ainda pode acontecer.
* **Serviço gratuito não é para produção.** Para um projeto de portfólio, é a escolha certa. Se o projeto crescer e precisar de resposta garantida, o plano pago do Render elimina o cold start.

## Se der erro

| Sintoma | Causa provável |
|---|---|
| Monitor HTTP fica **Down** logo ao criar | Serviço ainda acordando, ou em deploy. Espere uma ou duas verificações |
| Monitor HTTP **Down** com resposta `404` | Caminho errado. A URL tem que terminar em `/health` |
| Monitor de ping **Down** com o HTTP **Up** | O servidor pode não responder a ping. Confie no monitor HTTP para saber se a API está no ar |
| O cold start continua acontecendo | Monitor HTTP pausado, URL de outro serviço, ou intervalo acima de 15 minutos. Confira nos logs do Render se `GET /health` chega a cada 5 minutos |
| Não chega e-mail de alerta | O contato de alerta não foi marcado no monitor. Edite o monitor e ative o seu e-mail |
| O Render suspendeu os serviços gratuitos | As 750 horas do mês acabaram. Mantenha apenas um serviço acordado |
