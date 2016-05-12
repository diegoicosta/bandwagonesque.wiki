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
1. Repare a dependência `h2`. Este é um banco de dados relacional que roda junto com a aplicação (*embedded*),  Por simplicidade estamos usando ele (nada precisa ser instalado/criado), mas poderia ser um banco mysql. JPA abstrai em grande parte as particularidades dos vários possíveis bancos relacionais.

1. Configuração de acesso ao banco de *"produção"* com arquivo `application.properties` em `src\main\resources`
    
    ````properties
    spring.datasource.initialize=true
    spring.datasource.url=jdbc:h2:file:~/grana;MODE=MySQL
    spring.datasource.driverClassName=org.h2.Driver
    spring.datasource.username=sa
    spring.datasource.password=
    spring.h2.console.enabled=true
    
    spring.jpa.hibernate.ddl-auto=update
    ````
1. A configuração acima define que um banco de nome `grana` será criado e gravado em seu `home` *(~)* e o esquema de tabelas será atualizado cada vez que sua aplicação subir (`spring.jpa.hibernate.ddl-auto=update`). Por default, um banco *embedded* como o H2 seria recriado a cada restart pelo Spring.

### Criando uma ENTIDADE 

Como já foi dito, **Entidade** é um tipo especial de objeto que representa um registro em uma tabela de banco de dados. Por ter essa característica especial, a classe a ser criada deve ter algumas *annotations* que marcam esta classe como uma entidade.

#### Entidade: Lançamento Financeiro (Entry) 
Esta entidade identifica um débito ou crédito. No banco de dados existirá uma tabela com este nome e cada registro é um *Entidade* que terá como atributos: um id único, valor é uma descrição.
 
1. Crie uma classe que represente este lançamento
    ````java
    package grana.entry.domain;
    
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
1. Essas *Annotations* sinalizam que uma tabela de nome `entry` existe e que o campo `id` é uma unique key auto-incrementada pelo próprio banco de dados. Existirá também os campos `description` e `amount`.

### Repositório 
Acessando diretamente um banco de dados você criaria uma *cláusula insert* na tabela `entry` e um novo registro seria criado. Em um programa Orientado à Objetos usando JPA, a maneira obviamente não vai ser essa.  
Há a entidade `Entry`, mas como ela será salva no banco de dados ?  
*Spring* facilita muito este trabalho fornecendo o conceito de **Repositório** que fará a *"magica"* de salvar uma `entry` no banco de dados.

1. Crie uma interface *Repository* vinculada à Entry

    ````java
    package grana.entry.domain;
    
    import org.springframework.data.repository.JpaRepository;
    
    public interface EntryRepository extends JpaRepository<Entry, Long> {
    
    }
    ````
1. Apenas isso é suficiente para fazer um **CRUD** na tabela `entry`. Ao estender `JpaRepository`, os metódos `save`, `update`, `delete` e `find` podem ser usados. 


### Testando 

Testes devem ser alto-suficientes, ou seja, devem garantir que as pré-condições para seu sucesso existam e que possam ser executados aleatóriamente e até mesmo em paralelo.   
Testar o Repositório implica em usar um banco de dados e este banco não dever ser o mesmo de produção. Tipicamente, esses são testes de integração que exigem um banco usado para esses testes disponível no ambiente onde o build for feito (lembre-se, um build para produção não é gerado na sua maquina).   
Uma alternativa é usar um banco em memória que sube automaticamente pelo próprio teste, sem nenhuma dependência com o ambiente onde esta sendo executado. Não é o 100% ideal porque um banco em memória não é igual ao banco de produção, mas algum teste é melhor que teste nenhum.

1. Configuração de banco específica a ser usada no teste com arquivo `application.properties` em `src\test\resources`
    
    ````properties
    spring.datasource.initialize=true
    spring.datasource.url=jdbc:h2:mem:grana;MODE=MySQL;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
    spring.datasource.driverClassName=org.h2.Driver
    spring.datasource.username=sa
    spring.datasource.password=
    spring.datasource.auto-commit=false
    ````
1. Repare que esta configuração é um pouco diferente de produção (`src\main\resources\application.properties`). Este banco continua sendo o `H2` mas em memória `jdbc:h2:mem:grana`
2. Classe de teste `EntryRepositoryTest`

    ````java
    package grana.entry.domain;
    
    import grana.ApplicationStart;
    import org.junit.Test;
    import org.junit.runner.RunWith;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.boot.test.SpringApplicationConfiguration;
    import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;
    import org.springframework.transaction.annotation.Transactional;
    
    import java.util.List;
    
    import static org.hamcrest.CoreMatchers.*;
    import static org.junit.Assert.assertThat;
    
    @RunWith(SpringJUnit4ClassRunner.class)
    @SpringApplicationConfiguration(classes = ApplicationStart.class)
    @Transactional
    public class EntryRepositoryTest {
    
        @Autowired
        private EntryRepository repository;
    
        @Test
        public void repositoryIsNotNull() {
            assertThat(repository, notNullValue());
        }
    
        @Test
        public void findByIdWhenNotExists() {
            Entry entry = repository.findOne(666L);
            assertThat(entry, is(nullValue()));
        }
    
        @Test
        public void findNoEntriesWhenEmpty() {
            List<Entry> entries = repository.findAll();
            assertThat(entries.size(), is(0));
        }
    
        @Test
        public void save() {
            Entry entry = new Entry();
            entry.setAmount(1234);
            entry.setDescription("Creditando na conta");
            entry = repository.save(entry);
    
            assertThat(entry.getId(), not(0));
            assertThat(repository.findOne(entry.getId()), notNullValue());
        }    
    }

    ````
1. Execute o build `$ mvn clean package`

### Acessando o Banco de Dados H2
O banco de dados esta *embedded* na aplicação e somente é acessível quando a aplicação estiver up. 

1. Suba a aplicação: `$ java -jar ./target/spring-grana.1.0.0.jar` 
1. Confirme que esta ok em http://localhost:8080
1. Abra uma outra janela em http://localhost:8082/h2-console
1. Altere o campo *JDBC URL* para `jdbc:h2:file:~/grana` e clique em *Connect* e o console do H2 aparecerá
1. Faça um insert na tabela `entry`

*ps: Ao derrubar a aplicação, o banco também cai*

### Juntando os pontos: REST + Banco de dados
Até agora temos:

1. Um *end-point* REST em `/` que retorna uma saudação "Hello World!" em forma de json
1. Um *Repository* para a *Entidade* `Entry` que pode fazer **CRUD**

Falta integrar *end-points* REST com as ações possíveis da entidade `Entry`

* **GET** `/entry` (retornar uma lista dos últimos lançamentos) 
* **GET** `/entry/{id}` (retornar o lançamento com o id) 
* **POST** `/entry` (cria novo lançamento com json a ser passado no body da requisição)
* **PUT** `/entry/{id}` (altera lançamento do id específico com o json passado no body da requisição)
* **DELETE** `/entry/{id}` (remove o lançamento com o id específico)

#### GET entry/{id}
Este é o mais fácil.

1. Crie o seguinte Controller
 
    ````java
    package grana.entry;
    
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.web.bind.annotation.*;
    
    @RestController
    public class EntryController {
    
        @Autowired
        private EntryRepository repository;
        
        @RequestMapping(value = "/entry/{id}", method = RequestMethod.GET)
        public @ResponseBody Entry findById(@PathVariable("id") long id) {
    
            Entry entry = repository.findOne(id);
            System.out.println(entry);
            return entry;
        }
    }
    ````
1. Faça novamente o build da aplicação: `$ mvn clean package`
1. Suba a aplicação: `$ java -jar ./target/spring-grana.1.0.0.jar`
1. Acesse novamente o console do banco de dados H2 e pegue o `id` do registro inserido anteriormente na tabela `entry`
1. Em outra janela do browser http://localhost:8080/entry/{id}
1. Espera-se que um json deste tipo apareça

    ````json
{
    "id": 1,
    "description": "Teste de Lancamento",
    "amount": 525
}
    ````

#### Referências
* http://stackoverflow.com/questions/24655684/spring-boot-default-h2-jdbc-connection-and-h2-console
* http://www.h2database.com/html/tutorial.html#tutorial_starting_h2_console
* https://docs.spring.io/spring-boot/docs/current/reference/html/howto-database-initialization.html