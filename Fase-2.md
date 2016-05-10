## Salvando em banco de dados

Hora de fazer algo útil.  
Digamos que se queira gravar, mostrar e deletar lançamentos financeiros (`entries`) tudo isso via um serviço REST. 
Salvar algo em banco de dados pode ser feito de várias maneiras, a mais comum é usar JPA (Java Persistence API). Simplificando, com JPA você trabalha com **ENTIDADES** (objetos) que representam registros de uma tabela no banco de dados (*mapeamento objeto-relacional* - **ORM**)

### Configurando JPA

1. Incluir novas dependências no pom.xml

    ````xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
        </dependency>
    ````
1. Repare a dependência `h2`. É um banco de dados relacional em memória e por simplicidade estamos usando ele, mas poderia ser um banco mysql. JPA abstrai em grande parte as particularidades dos vários possíveis bancos relacionais.


### Criando uma ENTIDADE 

Como já foi dito, **Entidade** é um tipo especial de objeto que representa um registro em uma tabela de banco de dados. Por ter essa característica especial, a classe a ser criada deve ter algumas *annotations* que marcam esta classe como uma entidade.

#### Entidade: Lançamento Financeiro (Entry) 
Esta entidade identifica um débito ou crédito. No banco de dados existirá uma tabela com este nome e cada registro é um *Entidade*  que terá como atributos: identificador único, um valor é uma descrição.
 
1. Crie uma classe que represente este lançamento
    ````java
    package grana.entry;
    
    import javax.persistence.Entity;
    import javax.persistence.GeneratedValue;
    import javax.persistence.GenerationType;
    import javax.persistence.Id;
    
    @Entity
    public class Entry {
    
        @Id
        @GeneratedValue(strategy= GenerationType.AUTO)
        private long id;
        private String description;
        private int amount ;

        // gets ... 
        // sets ...
    }
    ````

### Repositório 
Em um banco de dados usual você criaria uma *cláusula insert* na tabela `entry` e um novo registro seria criado. Como estamos em um programa Orientado à Objetos, usando JPA, a maneira obviamente não vai ser essa.  
Temos a entidade `Entry`, mas como ela será salva no banco de dados ?  
*Spring* facilita muito este trabalho fornecendo o conceito de **Repositório** que fará a *"magica"* de salvar uma `entry` no nosso banco de dados `H2`.

1. Crie uma interface *Repository* vinculada à Entry

    ````java
    package grana.entry;
    
    import org.springframework.data.repository.CrudRepository;
    
    public interface EntryRepository extends CrudRepository<Entry, Long> {
    
    }

    ````
1. Apenas isso é suficiente para fazer um **CRUD** na tabela `entry`


### Testando 






