## Adicionando um banco de dados no spring boot


### Atualizando o POM.xml com as dependencias necessárias
* O sistema se conecta a um banco de dados utilizando o JPA
* Vamos colocar no nosso **pom.xml** as duas dependencias necessárias para adicionar um JPA do PostgreSQL

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
     <groupId>org.postgresql</groupId>
     <artifactId>postgresql</artifactId>
</dependency>
```

* O **spring-boot-starter-data-jpa** serve para termos as informações necessárias do JPA para o nosso projeto
* O **org.postgresql** adiciona informações necessárias do banco de dados postgreSQL

### Adicionando as configurações no arquivo application.properties do Spring boot
Depois de adicionado no POM.xml esses dados e atualizado com o maven, vamos botar algumas configurações no arquivo **application.properties**

* Esse arquivo serve para colocarmos informações importantes de configuração
* Vamos colocar os seguintes dados:

1) URL para o banco de dados, onde passamos a localização (localhost), a porta que vai se conectar ao banco e o nome do database

```properties
spring.datasource.url=jdbc:postgresql://127.0.0.1:5432/magic
```

2) O nome e a senha que vão ser usadas para se conectar

```properties
spring.datasource.username=postgres
spring.datasource.password=postgres
```

3) Qual dialeto o hibernate deve esperar, nesse caso o dialeto do PostgreSQL

```properties
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQL9Dialect
```

4) Quando vai ser feito a atualização do banco quando algo é alterado ou criado novo, no nosso caso sempre faz update de alguma alteração

```properties
spring.jpa.hibernate.ddl-auto=update
```

### Utilizando as notações para transformar o Model em uma entidade do banco de dados

#### Definindo o Model como Entidade

* Deve ser configurado o Model para ser no formato de entidade do banco de dados
* Utilizamos o **@Entity** no inicio de um arquivo Model para dizer que esse Model é uma entidade.

```java
@Entity
public class Card {
   // infos
}
```

#### Arrumando o ID para uma coluna no banco de dados
* No ID do seu model, deve utilizar as seguintes anotações:
  * A anotação **@Id** mostra que o dado apresentado é o ID da sua entidade
  * A anotação **@GeneratedValue(strategy = GenerationType.IDENTITY)** diz que é gerado o id e a estratégia de geração é incremental, ou seja, se o ID anterior era 1 o próximo ID será 2 e assim por diante
  * A anotação **@Column(name = "")** é a anotação para criar a coluna na tabela do banco, assim ele vai gerar a coluna para serem adicionados os dados

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name = "i_card")
private Long iCard;
```

#### Conectando um Enum

* Enum são um tipo de dado que ele tem valores específicos, definido com chave-descricao
* Enums ficam na pasta **enums** e eles podem ser chamados direto
* Deve-se colocar a anotação **@Enumerated(EnumType.STRING)** para dizer que aquele dados é um Enum

```java
@Enumerated(EnumType.STRING)
@Column(name = "tipo_card")
private TipoCard tipoCard;
```

* Estrutura de um arquivo enum

```java
package br.com.store.magic.enums;

import com.fasterxml.jackson.annotation.JsonValue;

public enum TipoCard {
    T("T", "Terreno"),
    C("C", "Criatura"),
    A("A", "Artefato"),
    AC("AC", "Artefato-Criatura"),
    TO("TO", "Token");

    private final String chave;
    private final String descricao;

    TipoCard(String chave, String descricao) {
        this.chave = chave;
        this.descricao = descricao;
    }

    public String getChave() {
        return chave;
    }

    public String getDescricao() {
        return descricao;
    }

    @JsonValue
    public String getValor() {
        switch (this) {
            case T:
            case A:
            case C:
            case AC:
            case TO:
                return getChave();
        }
        return "Valor Inválido";
    }
}
```

#### Testando o funcionamento da criação das tabelas

1) Como estamos mexendo com postgreSQL, devemos acessar o Pgadmin

![image](https://user-images.githubusercontent.com/18719295/176068261-9872b654-0851-4232-b88f-fdefea30ab15.png)

2) Crie um novo database com o nome de magic, como definido no application.properties

![image](https://user-images.githubusercontent.com/18719295/176068556-47193ef4-8a67-411d-bd79-590b50da2112.png)

![image](https://user-images.githubusercontent.com/18719295/176068571-2ab6397d-3032-4b65-8167-9ca14e31970b.png)

![image](https://user-images.githubusercontent.com/18719295/176068580-cbd1341a-8c51-420a-9a84-08657750e798.png)

3) acesse o datagrip e crie uma nova conexão

![image](https://user-images.githubusercontent.com/18719295/176068675-978e5c6d-82a0-407f-8695-8eeaa826d070.png)

4) coloque os dados definidos no application.properties para poder conectar o spring ao banco

![image](https://user-images.githubusercontent.com/18719295/176068868-0517898f-6e1a-45b3-9b5a-ea3323865c0a.png)

5) rode o projeto spring boot e atualize o banco, tem que aparecer a tabela da entidade que definimos

![image](https://user-images.githubusercontent.com/18719295/176069063-03cc2f31-7e66-4703-b9ce-0aa84475e56f.png)

