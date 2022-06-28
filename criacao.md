## Criação inicial do Spring Boot

1. Abra o intellij e clique em File > New > Project...

![img.png](https://github.com/F4NT0/Magic_Spring/blob/main/imgs/img.png)

2. Depois coloque os dados necessários para o seu projeto

![img.png](https://github.com/F4NT0/Magic_Spring/blob/main/imgs/dadosSpring.png)

3. Defina quais dependencias seu projeto precisa e clique em **Finalizar**

![img.png](https://github.com/F4NT0/Magic_Spring/blob/main/imgs/springDependency.png)

4. Pronto! deixe o projeto carregar e ele ja vai configurar tudo sozinho.

## Criando um repositorio externo

1. Foi criado no Github um repositório para o nosso projeto:

![img.png](https://github.com/F4NT0/Magic_Spring/blob/main/imgs/repo.png)

2. Vamos transformar o nosso projeto em um projeto git usando o **Git init**

![img.png](https://github.com/F4NT0/Magic_Spring/blob/main/imgs/gitInit.png)

3. Vamos pegar o código do nosso repositório do Github e adicionar no nosso projeto com o **Git remote**

![img.png](https://github.com/F4NT0/Magic_Spring/blob/main/imgs/gitRemote.png)

4. Para darmos um commit, devemos dizer o nome (github) do repositório externo

```shell
> git add .
> git commit -m "#1 Commit inicial do projeto"
> git pull github main
> git push --set-upstream github main
```