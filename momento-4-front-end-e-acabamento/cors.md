# Resolvendo o CORS

O front-end está no ar, mas a lista de itens não carrega e o console do navegador acusa um erro de **CORS**. Neste passo entendemos o motivo e corrigimos, liberando na API apenas o endereço do nosso front-end.

## O que é CORS

O front-end está em um endereço (`https://NOME-DO-PROJETO.vercel.app`) e a API em outro (`https://NOME-DO-SERVICO.onrender.com`). Para o navegador, são **origens diferentes**.

Por segurança, ele só deixa uma página chamar a API de outra origem se a **API autorizar** essa origem. Essa autorização é o **CORS** (*Cross-Origin Resource Sharing*):

1. O navegador envia a requisição informando de onde ela vem (cabeçalho `Origin`).
2. A API responde dizendo quais origens aceita (cabeçalho `Access-Control-Allow-Origin`).
3. Se a origem da página não estiver na lista, o navegador **bloqueia a resposta** e mostra o erro no console.

{% hint style="info" %}
O bloqueio é feito pelo **navegador**, não pela API. Ferramentas como `curl` e o Postman não aplicam CORS. Por isso a API "funciona" quando você a testa por elas e só falha no front-end.
{% endhint %}

## Onde a API define isso

No back-end, a lista de origens permitidas vem da variável de ambiente `CORS_ORIGINS`, separadas por vírgula:

{% code title="app/main.py" %}
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins_list,
    allow_methods=["*"],
    allow_headers=["*"],
)
```
{% endcode %}

Até aqui, no Render, essa variável tem o valor copiado do `.env` local (`http://localhost:5173,http://localhost:3000`). Ela libera o front rodando na sua máquina, mas **não** o do Vercel.

## Passo 1: copiar a URL do front-end

No Vercel, abra o projeto e copie o domínio de produção, no formato:

```
https://NOME-DO-PROJETO.vercel.app
```

{% hint style="warning" %}
O valor precisa ser **exatamente a origem**: protocolo + domínio, **sem barra no final** e **sem caminho**.

| Certo | Errado |
|---|---|
| `https://meu-projeto.vercel.app` | `https://meu-projeto.vercel.app/` |
| | `https://meu-projeto.vercel.app/items` |

A comparação é literal: uma barra a mais e a origem deixa de ser reconhecida.
{% endhint %}

## Passo 2: trocar o `CORS_ORIGINS` no Render

1. Abra o serviço da API no Render.
2. Vá em **Environment**.
3. Edite a variável `CORS_ORIGINS` e substitua o valor **apenas** pela URL do front-end:

| Nome | Valor |
|---|---|
| `CORS_ORIGINS` | `https://NOME-DO-PROJETO.vercel.app` |

4. Salve.

Se um dia precisar liberar mais de uma origem, separe por vírgula, sem espaços desnecessários:

```
https://NOME-DO-PROJETO.vercel.app,https://outro-dominio.com
```

{% hint style="info" %}
**Por que remover o `localhost`?** Em produção, a API só deve aceitar quem realmente precisa. Liberar a origem local deixa uma porta aberta sem necessidade.

Consequência: o front rodando na sua máquina deixa de conseguir chamar a API do Render. Para desenvolver localmente, rode também a API local, como no Momento 1.
{% endhint %}

## Passo 3: refazer o deploy

A variável só vale depois que o serviço reinicia:

1. No serviço do Render, clique em **Manual Deploy**.
2. Escolha **Deploy latest reference**.
3. Aguarde o status voltar a **Live**.

## Resultado esperado

1. Abra a URL do Vercel e recarregue a página.
2. A lista de itens carrega.
3. Cadastre um item e confirme que ele aparece.

Para ver o CORS funcionando, abra o DevTools (F12) → aba **Network**, clique em uma requisição para a API e procure nos cabeçalhos da resposta:

```
access-control-allow-origin: https://NOME-DO-PROJETO.vercel.app
```

{% hint style="success" %}
Front-end e API publicados, conversando entre si, e a API só aceita o seu front-end.
{% endhint %}

## Se der erro

| Sintoma | Causa provável |
|---|---|
| Continua o erro de CORS no console | O serviço não foi redeployado, ou o valor está diferente da origem (barra no final, `http` em vez de `https`, domínio digitado errado) |
| Funciona no domínio principal, mas não em uma URL com código aleatório | Essas URLs são de *preview deployments* do Vercel, e cada uma é uma origem diferente. Teste sempre pelo domínio de produção |
| A lista não carrega, mas não há erro de CORS | Pode ser *cold start* (a API está acordando) ou `VITE_API_URL` errada no Vercel |
| Deixou de funcionar na minha máquina depois da troca | Esperado: `localhost` não está mais na lista. Rode a API local para desenvolver |
