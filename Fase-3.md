### REST + Banco de dados
Até agora temos:

1. Um *end-point* REST em `/` que retorna uma saudação "Hello World!" em forma de json
1. Um *Repository* para a *Entidade* `Entry` que pode fazer **CRUD**

O que, isoladamente, não tem utilidade alguma.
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
    package grana.entry.web;
    
    import grana.entry.domain.Entry;
    import grana.entry.domain.EntryRepository;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.http.HttpStatus;
    import org.springframework.web.bind.annotation.*;
    import java.util.Collection;

    @RestController
    public class EntryController {
    
        @Autowired
        private EntryRepository repository;
        
        @RequestMapping(value = "/entry/{id}", method = RequestMethod.GET, produces = "application/json")
        public @ResponseBody Entry findById(@PathVariable("id") long id) {
            Entry entry = repository.findOne(id);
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
*Mas, e esse a entry do ID indicado não existir ?* 

A solução mais apropriada é usar os status HTTP para sinalizar isso: **404 = NOT_FOUND**  
Uma pequena melhoria no controller basta para resolver isso.

````java

    @RequestMapping(value = "/entry/{id}", method = RequestMethod.GET, produces = "application/json")
    public @ResponseBody Entry findById(@PathVariable("id") long id) {

        Entry entry = repository.findOne(id);
        if (entry == null) {
            throw new EntryNotFound("No entry with id");
        }
        return entry;
    }

    @ResponseStatus(HttpStatus.NOT_FOUND)
    class EntryNotFound extends RuntimeException {
        public EntryNotFound(String message) {
            super(message);
        }
    }
````

#### GET entry/
1. Listagem de entries

    ````java
    @RequestMapping(value = "/entry", method = RequestMethod.GET)
    public @ResponseBody Collection<Entry> findAll() {
        return repository.findAll();
    }
    ````

#### POST entry/
1. Criação de entry

    ````java
    @RequestMapping(value = "/entry", method = RequestMethod.POST)
    public @ResponseBody Entry create(@RequestBody Entry entry) {
        Entry newEntry = repository.save(entry);
        return newEntry;
    } 
    ````

### Testando

Testes são feitos em níveis diferentes e cada um tem um certo propósito e cobrem aspectos diferentes da aplicação.     
Quantos mais próximo do ambiente real de execução da aplicação, melhor. A chance de surpresas diminui com esta proximidade, mas há custos envolvidos: Ambiente de execução destes testes é mais complexo, caro e o tempo de execução maior.  

#### Unitário x Integração
É comum uma divisão entre testes unitários e testes de integração.   
Testes de integração são os mais próximos do ambiente de produção e por conta das características já descritas, não são executados na maquina do desenvolvedor, mas sim em um servidor de integração responsável pela geração dos builds que irá gerar as instalações nos ambientes de testes ou produção.   
Testes unitários são mais focados em partes especificas internas da aplicação e procuram isolar aquilo que não é o objetivo do teste. Usar *Mocks*, *stubs* são maneiras desse isolamento ser obtido. Por ignorarem aspectos externos da unidade testada, estes testes costumam ser mais rápidos, baratos e fáceis de serem criados. São sempre executados na maquina do desenvolvedor. 

O mundo perfeito é ter testes de integração sendo criados como testes unitários, o que não é simples de ser atingido. Spring facilita esta proximidade ...

#### Testando  EntryController

Antes de criar o teste, inclua estas duas dependências no `pom.xml`

````xml
        <dependency>
            <groupId>com.jayway.restassured</groupId>
            <artifactId>rest-assured</artifactId>
            <version>2.9.0</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>com.jayway.restassured</groupId>
            <artifactId>spring-mock-mvc</artifactId>
            <version>2.9.0</version>
            <scope>test</scope>
        </dependency>
````

Crie então a classe abaixo
 
````java
package grana.entry.web;

import grana.ApplicationStart;
import grana.entry.domain.Entry;
import grana.entry.domain.EntryRepository;
import org.apache.http.HttpStatus;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.SpringApplicationConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;
import org.springframework.test.context.web.WebAppConfiguration;
import org.springframework.web.context.WebApplicationContext;

import java.util.Random;

import static com.jayway.restassured.module.mockmvc.RestAssuredMockMvc.*;
import static org.hamcrest.Matchers.*;
import static org.springframework.test.web.servlet.setup.MockMvcBuilders.webAppContextSetup;

@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = ApplicationStart.class)
@WebAppConfiguration
public class EntryControllerTest {

    @Autowired
    private WebApplicationContext webApplicationContext;

    @Before
    public void before() {
        mockMvc(webAppContextSetup(webApplicationContext).build());
    }

    @Test
    public void findByIdWhenNotExists()  {
        given()
            .when().get("/entry/666")
                .then()
                .statusCode(HttpStatus.SC_NOT_FOUND);
    }
}
````

Neste teste estamos usando um pouco mais do que *Spring*. ***RestAssured*** melhora muito a maneira de se fazer "asserts" e deixa muito mais fácil o entendimento do que esta sendo feito. 

Um teste mais interessante agora. Ao invés de um NOT_FOUND, vai retornar uma `entry`.

````java
    @Test
    public void findOneEntry() throws Exception {
        Entry entry = createEntry() ;

        given()
            .when().get("/entry/" + entry.getId())
                .then().statusCode(HttpStatus.SC_OK)
                .body("description", equalTo(entry.getDescription()))
                .body("amount", equalTo(entry.getAmount()));

    }

    private Entry createEntry() {
        Entry entry = new Entry();
        entry.setAmount(new Random().nextInt());
        entry.setDescription("Lancamento qualquer");
        return repository.save(entry);
    }
````




#### Referências
* https://spring.io/guides/tutorials/bookmarks/
* https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-testing.html
* https://www.jayway.com/2014/07/04/integration-testing-a-spring-boot-application/
* http://blog.czeczotka.com/2015/01/20/spring-mvc-integration-test-with-rest-assured-and-mockmvc/