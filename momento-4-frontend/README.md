# Momento 4 — Front-end e acabamento

Com a API no ar, falta a parte que as pessoas realmente veem. Neste momento você publica o front-end, liga ele à API e resolve o problema que sempre aparece nessa hora: o CORS.

## O que você vai fazer

* [Publicar o front-end no Vercel](vercel.md) e conectá-lo à API publicada
* [Resolver o CORS](cors.md), liberando na API apenas o endereço do seu front-end
* [Lidar com o cold start](cold-start.md), mantendo a API acordada com o Uptime Robot
* Dica: conseguir um domínio gratuito com conta escolar
* Dica: enviar e-mails com o Resend

## Ao final deste momento

Você terá um projeto completo e funcional, acessível por uma URL pública:

```
Vercel (front-end)  →  Render (API)  →  Neon (banco de dados)
```

Tudo com planos gratuitos e atualização automática do back-end a cada push.

## Conceitos deste momento

| Termo | Significado |
|---|---|
| **Build do front-end** | Etapa que transforma o código React em arquivos estáticos prontos para servir |
| **Variável `VITE_*`** | Configuração embutida no JavaScript no momento do build; não guarde segredos nela |
| **CORS** | Regra do navegador que só deixa um site chamar a API de outra origem se a API autorizar |
| **Cold start** | Demora na primeira requisição, quando o serviço gratuito "dormiu" por falta de uso |
