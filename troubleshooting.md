# Problemas comuns

Os erros que mais aparecem no caminho, agrupados por ferramenta. Cada página do minicurso também tem a sua própria tabela "Se der erro", e cada seção abaixo aponta para ela.

## Onde procurar o erro

Quase todo problema deixa uma mensagem em algum lugar. Antes de mudar qualquer coisa, leia-a.

| Onde está o problema | Onde ler a mensagem |
|---|---|
| Pipeline | Aba **Actions** do GitHub → clique na execução → clique no passo que ficou vermelho |
| API no Render | Aba **Logs** do serviço |
| Front-end no navegador | DevTools (F12) → aba **Console** (erros) e **Network** (requisições) |
| Build no Vercel | Log do deploy, dentro do projeto |
| Docker local | A saída do próprio terminal e `docker logs` |

## Git e GitHub

Detalhes em [Criando o seu repositório a partir do template](momento-1-api/clonando-template.md).

| Sintoma | Causa provável |
|---|---|
| `fatal: repository ... not found` | Usuário ou nome do repositório errado, ou repositório privado sem login |
| `Authentication failed` | O GitHub não aceita a senha da conta. Use o Git Credential Manager |
| Não aparece **Use this template** | Você não está logado, ou o repositório não está marcado como template. Avise o instrutor |
| `git remote -v` mostra `franklin-samuel` | Você clonou o template em vez do seu repositório. Refaça a partir da criação |
| Não aparece **Settings** no repositório | O repositório não é seu. Use o criado a partir do template |

## Docker (na sua máquina)

Detalhes em [Dockerfile](momento-1-api/dockerfile.md).

| Sintoma | Causa provável |
|---|---|
| `Cannot connect to the Docker daemon` | O Docker Desktop não está aberto |
| Container sobe e cai logo, com erro de conexão | O banco não está de pé, ou a `DATABASE_URL` usa `localhost` em vez de `host.docker.internal` |
| `port is already allocated` | Outra coisa usa a porta 8000 |
| Build lento toda vez | `.dockerignore` ausente, ou `COPY pyproject.toml uv.lock` depois do `COPY . .` |

## Docker Hub e secrets

Detalhes em [Conta no Docker Hub](momento-2-cicd/docker-hub.md) e [Secrets do GitHub Actions](momento-2-cicd/secrets-github.md).

| Sintoma | Causa provável |
|---|---|
| `unauthorized: incorrect username or password` | Use o nome de usuário, não o e-mail, ou confira a senha |
| Login falha no workflow, com os secrets criados | Nome do secret diferente do usado no workflow, ou espaço sobrando no valor |
| Login falha depois de trocar a senha | O secret guarda o valor antigo. Atualize `DOCKER_PASSWORD` |

## GitHub Actions

Detalhes em [Workflow](momento-2-cicd/workflow.md).

| Sintoma | Causa provável |
|---|---|
| A aba **Actions** não mostra execução | Arquivo fora de `.github/workflows/`, extensão diferente de `.yml`, ou push em outra branch |
| **Lint** falha | O `ruff` achou problemas. Rode `uv run ruff check .` localmente e corrija |
| **Testes** falha | Rode `uv run pytest` localmente, veja o teste que quebrou e corrija |
| **Install dependencies** falha | `uv.lock` desatualizado. Rode `uv lock` e dê commit |
| **Push Docker image** com `denied` | O `IMAGE` aponta para o usuário de outra pessoa. Troque pelo seu |
| Erro de sintaxe no workflow | Indentação do YAML. Use espaços, nunca tabs |

## Render

Detalhes em [Deploy no Render](momento-3-backend/render.md) e [Deploy hook](momento-3-backend/deploy-hook.md).

| Sintoma | Causa provável |
|---|---|
| Não encontra ou não baixa a imagem | A tag `latest` não existe no Docker Hub, ou o nome da imagem no Render está diferente. Confira Actions e Tags |
| Pede credenciais para baixar a imagem | Repositório do Docker Hub privado. Deixe-o público |
| **Trigger Render Deploy** com `401` | Chave do hook ausente ou inválida. Copie a URL inteira, com `?key=...` |
| **Trigger Render Deploy** com `404` | Hook de outro serviço, ou regenerado no Render com o secret antigo |
| Render rejeita o deploy | O `imgURL` não bate com a imagem do serviço. Confira o `IMAGE` do workflow |
| `curl: (3) URL rejected` | O secret `RENDER_DEPLOY_HOOK` não existe ou tem nome diferente |
| Passo verde, mas o Render não muda | Já havia um deploy em andamento. Aguarde o atual terminar |

## Banco de dados (Neon)

Detalhes em [Banco de dados no Neon](momento-3-backend/neon.md).

| Sintoma | Causa provável |
|---|---|
| Erro de driver ou `Can't load plugin` | A URL precisa começar com `postgresql+psycopg://` |
| `password authentication failed` | Senha errada na URL, ou espaço sobrando |
| Erro de conexão ou timeout | URL copiada incompleta. Confira host, banco e opções |
| Erro de SSL | As opções `?sslmode=require&...` foram removidas |
| Serviço continua com a configuração antiga | Faltou **Manual Deploy → Deploy latest reference** |

## Front-end e Vercel

Detalhes em [Deploy do front-end no Vercel](momento-4-frontend/vercel.md).

| Sintoma | Causa provável |
|---|---|
| `Failed to fetch` localmente | `VITE_API_URL` errada, ou a API está acordando (cold start). Espere e recarregue |
| Mudei o `.env` e nada mudou | O Vite lê o `.env` ao iniciar. Reinicie o `npm run dev` |
| `npm install` falha | Node abaixo da versão 20. Confira com `node -v` |
| No Vercel, as requisições vão para `localhost` | Faltou `VITE_API_URL` nas variáveis do Vercel. Adicione e faça Redeploy |
| Adicionei a variável e nada mudou | Variáveis `VITE_*` só entram no build. Faça Redeploy |
| O Vercel não lista o repositório | A integração não tem acesso a ele. Ajuste as permissões no GitHub |

## Cold start e Uptime Robot

Detalhes em [Cold start: Uptime Robot](momento-4-frontend/cold-start.md).

| Sintoma | Causa provável |
|---|---|
| A primeira requisição demora cerca de um minuto | Cold start: o Render desligou o serviço por 15 minutos sem tráfego. Configure o monitor HTTP |
| O cold start continua com o monitor criado | Monitor pausado, URL de outro serviço, ou caminho diferente de `/health` |
| Monitor Down com `404` | A URL do monitor precisa terminar em `/health` |
| O Render suspendeu os serviços gratuitos | As 750 horas do mês acabaram. Mantenha apenas um serviço acordado |

## CORS

Detalhes em [Resolvendo o CORS](momento-4-frontend/cors.md).

| Sintoma | Causa provável |
|---|---|
| Continua o erro de CORS | Serviço não redeployado, ou valor diferente da origem (barra no final, `http` em vez de `https`, domínio errado) |
| Funciona no domínio principal, mas não em URL com código aleatório | URLs de *preview* do Vercel são outras origens. Teste pelo domínio de produção |
| A lista não carrega e não há erro de CORS | Cold start ou `VITE_API_URL` errada no Vercel |
| Parou de funcionar na minha máquina | Esperado: `localhost` saiu da lista de origens. Rode a API local para desenvolver |
