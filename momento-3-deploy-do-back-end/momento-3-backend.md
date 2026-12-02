# Momento 3 — Deploy do back-end

A imagem está no Docker Hub, mas ainda ninguém acessa a sua API. Neste momento ela vai para a internet, com banco de dados na nuvem e atualização automática a cada push.

## O que você vai fazer

* [Criar o serviço no Render](render.md) a partir da imagem do Docker Hub e configurar as variáveis de ambiente
* [Criar o banco PostgreSQL no Neon](neon.md) e conectar a API a ele
* [Ligar o pipeline ao Render com um deploy hook](deploy-hook.md), para o deploy acontecer sozinho
* Entender o cold start do plano gratuito e monitorar a API com o Uptime Robot
* Dica: storage de arquivos com um bucket S3 (Cloudflare R2)

## Ao final deste momento

Você terá a API acessível por uma URL pública, conectada a um banco PostgreSQL na nuvem, e um fluxo completo de CI/CD:

```
push na main → lint → testes → build → imagem no Docker Hub → deploy no Render
```

## Conceitos deste momento

| Termo | Significado |
|---|---|
| **Variável de ambiente** | Configuração que muda entre ambientes (local, produção) sem alterar o código |
| **Deploy hook** | URL secreta que, ao ser chamada, manda o Render atualizar o serviço |
| **Cold start** | Demora na primeira requisição, quando o serviço gratuito "dormiu" por falta de uso |
