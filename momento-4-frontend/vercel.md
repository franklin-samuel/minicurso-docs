# Deploy do front-end no Vercel

A API já está no ar. Falta o front-end: uma aplicação em **React + Vite** que consome a API de achados e perdidos. Primeiro vamos conferir que ele funciona na sua máquina falando com a API publicada. Depois publicamos no **Vercel**.

## Parte 1: testar localmente

### Passo 1: clonar o repositório

Use o repositório do front-end que você criou a partir do template:

```bash
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO_DO_FRONT.git
cd NOME_DO_REPOSITORIO_DO_FRONT
```

### Passo 2: configurar a URL da API

O front-end descobre onde está a API pela variável `VITE_API_URL`. Copie o arquivo de exemplo:

{% tabs %}
{% tab title="Linux e macOS" %}
```bash
cp .env.example .env
```
{% endtab %}

{% tab title="Windows (PowerShell)" %}
```powershell
Copy-Item .env.example .env
```
{% endtab %}
{% endtabs %}

Abra o `.env` e troque o valor pela URL da **sua API no Render**:

{% code title=".env" %}
```
VITE_API_URL=https://NOME-DO-SERVICO.onrender.com
```
{% endcode %}

{% hint style="warning" %}
A URL vai **sem barra no final**. Com a barra, as requisições ficam com `//` no meio do caminho.
{% endhint %}

### Passo 3: instalar e rodar

Requer **Node.js 20 ou superior**.

```bash
npm install
npm run dev
```

Abra http://localhost:5173.

### Passo 4: testar o funcionamento

1. A lista de itens deve carregar (vazia, se ninguém cadastrou nada ainda).
2. Cadastre um item pelo formulário.
3. Confirme que ele aparece na lista.
4. Atualize a página. O item deve continuar lá, porque agora está salvo no banco do Neon.

{% hint style="info" %}
**A primeira requisição pode demorar** (cerca de um minuto). No plano gratuito do Render a API "dorme" quando fica sem uso, e acordar leva um tempo. Isso se chama *cold start* e vamos tratá-lo mais adiante.
{% endhint %}

Se funcionou, o front-end e a API publicada já conversam. Falta só publicar o front-end.

## Parte 2: publicar no Vercel

### Passo 1: criar o projeto

1. Acesse https://vercel.com e crie uma conta ou faça login. Entrar com o GitHub facilita o próximo passo.
2. Clique em **Add New → Project**.
3. Na lista de repositórios, selecione o repositório do **front-end** e clique em **Import**.

### Passo 2: conferir as configurações de build

O Vercel reconhece o Vite sozinho e preenche:

| Campo | Valor |
|---|---|
| Framework Preset | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Não precisa mudar nada aqui.

### Passo 3: variável de ambiente

Abra **Environment Variables** e adicione:

| Nome | Valor |
|---|---|
| `VITE_API_URL` | `https://NOME-DO-SERVICO.onrender.com` |

{% hint style="danger" %}
O arquivo `.env` **não vai para o GitHub** (está no `.gitignore`), então o Vercel não o enxerga. Sem essa variável, o front-end publicado tenta falar com `http://localhost:8000` e nada funciona.

Como as variáveis `VITE_*` são embutidas no código durante o **build**, nunca coloque segredos nelas. Qualquer pessoa consegue ver o conteúdo no navegador.
{% endhint %}

### Passo 4: publicar

Clique em **Deploy** e aguarde o build terminar. O Vercel mostra uma URL pública no formato:

```
https://NOME-DO-PROJETO.vercel.app
```

## Resultado esperado

A URL do Vercel abre a aplicação. Com isso o front-end está no ar.

{% hint style="warning" %}
Ao testar, a lista pode **não carregar**, e o console do navegador (F12 → Console) mostra um erro de **CORS**. Isso é esperado: a API só aceita requisições de origens que ela conhece, e ainda não conhece a URL do Vercel. Resolvemos isso no próximo passo.
{% endhint %}

## Se der erro

| Sintoma | Causa provável |
|---|---|
| Local: a lista não carrega e o console mostra `Failed to fetch` | `VITE_API_URL` errada, ou a API ainda está acordando (cold start). Espere e recarregue |
| Local: mudei o `.env` e nada mudou | O Vite lê o `.env` ao iniciar. Pare o `npm run dev` e rode de novo |
| `npm install` falha | Versão do Node abaixo da 20. Verifique com `node -v` |
| Vercel: a página abre mas nada carrega, e as requisições vão para `localhost` | Faltou a variável `VITE_API_URL` no Vercel. Adicione e faça um novo deploy |
| Vercel: adicionei a variável e nada mudou | Variáveis `VITE_*` só entram no **build**. Faça **Redeploy** |
| Vercel: não aparece o repositório na lista | O Vercel não tem acesso a ele. Ajuste as permissões da integração com o GitHub |
