# Secrets do GitHub Actions

O pipeline vai precisar entrar no Docker Hub para enviar a imagem. Mas você **não pode escrever usuário e senha dentro do código**: o repositório é versionado, e qualquer pessoa com acesso a ele veria as credenciais.

A solução são os **secrets**: valores guardados pelo GitHub, fora do código, e entregues ao workflow só na hora em que ele roda.

## Quais secrets criar

Agora vamos criar dois secrets. Mais adiante, no Momento 3, você acrescenta um terceiro, o `RENDER_DEPLOY_HOOK`, no mesmo lugar (veja [Deploy hook](../momento-3-deploy-do-back-end/deploy-hook.md)).

| Nome              | Valor                             |
| ----------------- | --------------------------------- |
| `DOCKER_USERNAME` | Seu nome de usuário do Docker Hub |
| `DOCKER_PASSWORD` | Sua senha do Docker Hub           |

{% hint style="warning" %}
Os nomes precisam ser **exatamente** esses, com maiúsculas e underline. O workflow vai referenciá-los por nome (`secrets.DOCKER_USERNAME` e `secrets.DOCKER_PASSWORD`). Um nome diferente faz o login falhar.
{% endhint %}

## Passo a passo

Faça isso no **seu** repositório do GitHub, o que você criou a partir do template.

1. Abra o repositório no GitHub.
2. Clique em **Settings** (Configurações).
3. No menu lateral, abra **Secrets and variables** e clique em **Actions**.
4. Clique em **New repository secret**.
5. Em **Name**, digite `DOCKER_USERNAME`. Em **Secret**, cole o seu nome de usuário do Docker Hub. Clique em **Add secret**.
6. Repita para `DOCKER_PASSWORD`, colando a sua senha.

## Resultado esperado

Na aba **Repository secrets**, devem aparecer os dois nomes:

* `DOCKER_USERNAME`
* `DOCKER_PASSWORD`

O GitHub **nunca mostra o valor de volta** depois de salvo. Se você errou, não dá para editar o texto: clique em **Update** e digite o valor de novo.

## Boa prática: usar access token em vez da senha

O secret se chama `DOCKER_PASSWORD`, mas o valor dele não precisa ser a senha da sua conta. Você pode usar um **access token** do Docker Hub, que:

* tem permissões limitadas (por exemplo, só ler e escrever imagens);
* pode ser revogado a qualquer momento, sem trocar a senha da conta;
* limita o estrago se o valor vazar.

Para trocar, crie o token no Docker Hub (**Account settings → Personal access tokens → Generate new token**), copie o valor assim que ele aparecer e atualize o secret `DOCKER_PASSWORD` com ele. O workflow não muda.

{% hint style="info" %}
No minicurso o importante é entender o mecanismo. Em um projeto real, prefira sempre o token.
{% endhint %}

## Se der erro

| Sintoma                                               | Causa provável                                                                           |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Não aparece a opção **Settings** no repositório       | Você não é o dono do repositório. Use o que foi criado a partir do template na sua conta |
| Login falha no workflow, mesmo com os secrets criados | Nome do secret digitado diferente, ou espaço sobrando no começo ou no fim do valor       |
| Login falha só depois de trocar a senha da conta      | O secret guarda o valor antigo. Atualize o `DOCKER_PASSWORD`                             |
