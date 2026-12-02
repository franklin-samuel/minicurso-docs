# Momento 2 — Pipeline de CI/CD

Rodar `docker build` e `docker push` na mão funciona uma vez. Na terceira vez já é chato, e na quinta alguém esquece um passo. Neste momento você entrega esse trabalho ao GitHub.

## O que você vai fazer

* [Criar a conta no Docker Hub](docker-hub.md), onde as imagens ficam guardadas
* [Cadastrar os secrets no GitHub Actions](secrets-github.md), para o pipeline entrar no Docker Hub sem expor sua senha
* [Montar o workflow](workflow.md) que roda lint e testes, constrói a imagem e a publica

## Ao final deste momento

A cada `push` na branch `main`:

1. o código passa por lint e testes;
2. se tudo passar, a imagem é construída;
3. a imagem é publicada no Docker Hub, pronta para ser usada pelo servidor.

Se lint ou testes falharem, nada é publicado.

## Conceitos deste momento

| Termo | Significado |
|---|---|
| **CI** | Integração contínua: verificar o código automaticamente a cada mudança |
| **CD** | Entrega contínua: levar o resultado ao destino sem passos manuais |
| **Workflow** | Arquivo YAML que descreve o que o GitHub Actions executa |
| **Secret** | Valor guardado fora do código, entregue ao workflow só quando ele roda |
