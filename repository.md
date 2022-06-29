### Utilizando um repository

O repository é uma interface para tratamendo de dados para acesso ao banco de dados, ele é uma forma melhor de fazer tratamento de acesso ao banco pelo Controller, criado pela equipe do Spring para uma melhor estrutura.

Normalmente não precisa colocar uma anotação para saber se o arquivo é um repository, mas eu coloco como praxe

```java
@Repository
public interface CardRepository {}
```


Existem diferentes interfaces que podem ser herdadas do JPA para lidar com os acessos pelo repository, no meu caso utilizo o JpaRepository<T, ID> que é a interface oficial do JPA.

Passamos para essa interface os atributos o objeto que estamos querendo interagir, vindo do model e o tipo do ID que pertence a esse Model

```java
import br.com.store.magic.model.Card;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CardRepository extends JpaRepository<Card, Long> {}
```

Pronto! cada Entidade (arquivo do Model) deve possuir um Repository para o tratamento dos dados no Controller

Depois disso injetamos a dependencia do repository no Controller:

```java
@RestController
public class CardController {
   
   @Autowired
   private CardRepository cardRepository;
   //...
}
```

Mais informações nas informações do [Controller](controller)