---
description: Material de apoio do minicurso. Do notebook para a internet sem gastar 1,00.
---

# Deploy gratuito

**Coloque seus projetos pessoais no ar sem gastar 1,00 com infraestrutura.**

Muitos projetos pessoais morrem no notebook de quem os criou porque subir uma aplicação parece caro e complicado. Neste minicurso vamos pegar uma API em Python (FastAPI) e levá-la do computador até a internet usando apenas planos gratuitos.

Ao final, você terá um projeto funcional e acessível por uma URL pública.

## O que você vai fazer

* Containerizar a aplicação com **Docker**
* Automatizar lint, testes, build e deploy com **GitHub Actions**
* Conectar um banco **PostgreSQL** na nuvem (Neon)
* Publicar o back-end (Render) e o front-end (Vercel)
* Resolver na prática os problemas do caminho: **variáveis de ambiente, CORS e cold start**
* Levar dicas para conseguir **domínio** e **envio de e-mail** gratuitos

## Roteiro

| Momento                                                     | Tema                   | O que sai dele                                            |
| ----------------------------------------------------------- | ---------------------- | --------------------------------------------------------- |
| [1](momento-1-preparando-a-api/momento-1-api.md)            | Preparando a API       | API rodando local, testes, imagem Docker                  |
| [2](momento-2-pipeline-de-ci-cd/momento-2-cicd.md)          | Pipeline de CI/CD      | Workflow publicando a imagem no Docker Hub, banco no Neon |
| [3](momento-3-deploy-do-back-end/momento-3-backend.md)      | Deploy do back-end     | API no ar no Render, conectada ao banco                   |
| [4](momento-4-front-end-e-acabamento/momento-4-frontend.md) | Front-end e acabamento | Front no Vercel falando com a API, sem erro de CORS       |

## Pré-requisitos

* Lógica de programação e noções básicas de Python
* Noção do que é uma API REST (requisição, resposta, rota)
* Git e GitHub básicos (clone, commit, push)
* Uso básico do terminal

## Antes da primeira aula

Crie as contas abaixo (todas têm plano gratuito):

| Serviço    | Para quê                | Link                   |
| ---------- | ----------------------- | ---------------------- |
| GitHub     | Código e pipeline       | https://github.com     |
| Docker Hub | Guardar a imagem da API | https://hub.docker.com |
| Neon       | Banco PostgreSQL        | https://neon.tech      |
| Render     | Hospedar o back-end     | https://render.com     |
| Vercel     | Hospedar o front-end    | https://vercel.com     |

Instale também: **Git**, **Python 3.12**, **uv**, **Docker** e um editor (VS Code ou outro).

{% hint style="info" %}
Confirme que sua rede não bloqueia os sites acima antes do dia do minicurso.
{% endhint %}

## Repositórios

O minicurso usa dois repositórios **template**, um para o back-end e outro para o front-end. Você não vai clonar nem fazer fork deles: vai criar o **seu próprio repositório** a partir de cada um.

| Template                                                                                                      | Descrição                                     |
| ------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| [api-deploy-free-minicurso-etal](https://github.com/franklin-samuel/api-deploy-free-minicurso-etal)           | API FastAPI + PostgreSQL (Achados e Perdidos) |
| [frontend-deploy-free-minicurso-etal](https://github.com/franklin-samuel/frontend-deploy-free-minicurso-etal) | Front-end React + Vite                        |

### Criando o seu repositório a partir do template

Repita para cada um dos dois templates:

1. Abra o repositório do template no GitHub.
2. Clique em **Use this template** e depois em **Create a new repository**.
3. Escolha a sua conta como dona, dê um nome ao repositório e crie.
4. Clone o **seu** repositório (não o template) na sua máquina.

O passo a passo completo, inclusive pelo terminal, está em [Criando o seu repositório a partir do template](momento-1-preparando-a-api/clonando-template.md).

{% hint style="info" %}
Os secrets e o deploy automático ficam no **seu** repositório. Em um template, você não tem permissão para configurá-los.
{% endhint %}

## Sobre o ministrante

**Samuel Franklin de Oliveira Lopes**
