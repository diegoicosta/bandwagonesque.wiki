## Aplicação web minima com Spring Boot

1. Crie um diretório com nome ```spring-boot```
2. Dentro deste diretório crie a estrutura de um projeto maven:
    ````shell
    $ mkdir -p src/main/java 
    $ mkdir -p src/main/resurces
    
    $ mkdir -p src/test/java 
    $ mkdir -p src/resources/java  
    ````
3. Copie para a raiz do projeto este [pom.xml](https://gist.github.com/diegoicosta/86e9ad94d5b795de5d8a08f471df8167)
4. Crie um controller 
    ````java
    package moip.poc.web;
    
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.ResponseBody;
    import org.springframework.web.bind.annotation.RestController;
    
    @RestController
    public class HelloController {
    
        @RequestMapping(value = "/", produces = "application/json")
        public @ResponseBody String home() {
    
            return "{\"greetings\":\"Hello World!\"}";
        }
    }
    ````
5. Crie uma classe que inicie a aplicação
    ````java
    package moip.poc;
    
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
    import org.springframework.context.annotation.ComponentScan;
    import org.springframework.context.annotation.Configuration;
    
    @Configuration
    @EnableAutoConfiguration
    @ComponentScan
    public class ApplicationStart {
    
        public static void main(String[] args) throws Exception {
            SpringApplication.run(ApplicationStart.class, args);
        }
    }
    ````
6. Inicie a aplicação com o comando: ```$ mvn spring-boot:run```
7. Abra o browser e vá em [http://localhost:8080](http://localhost:8080)

### Melhoria 
A aplicação como esta, embora funcional, depende do maven até mesmo para ser iniciada. Nada de ruim nisso se estivermos ainda em desenvolvimento. Para torná-la independente, é necessário um pequeno ajuste. 

1. Inclua no pom.xml o seguinte:

    ````xml
    <build>
     ...
        <plugins>
         ...
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
         ...
        </plugins>
    ...
    </build>
    ````
1. Faça o build da aplicação com o maven: ``$ mvn clean package``
1. Em seguida, suba a aplicação com: ``$ java -jar ./target/spring-boot-1.0.0.jar``
1. Abra o browser e vá em [http://localhost:8080](http://localhost:8080)

#### Referências
* https://docs.spring.io/spring-boot/docs/current/reference/html/getting-started-first-application.html


### Test Automatizado
Nossa aplicação não faz grande coisa, eu sei, mas nunca é demais ter um teste automatizado. Demonstrar como isso pode ser feito é mostrado a seguir, 

1. Inclua essas novas dependências no pom.xml
    ````xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
        </dependency>

        <dependency>
            <groupId>com.jayway.restassured</groupId>
            <artifactId>rest-assured</artifactId>
            <version>2.9.0</version>
            <scope>test</scope>
        </dependency>
    ````
2. em ``src/test/java`` crie o pacote `moip.poc.web` e dentro dele a seguinte classe de teste
    ````java
    package moip.poc.web;
    
    import com.jayway.restassured.RestAssured;
    import moip.poc.ApplicationStart;
    import org.apache.http.HttpStatus;
    import org.junit.Before;
    import org.junit.Test;
    import org.junit.runner.RunWith;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.boot.context.embedded.EmbeddedWebApplicationContext;
    import org.springframework.boot.test.SpringApplicationConfiguration;
    import org.springframework.boot.test.WebIntegrationTest;
    import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;
    import static org.hamcrest.Matchers.equalTo;
    
    @RunWith(SpringJUnit4ClassRunner.class)
    @SpringApplicationConfiguration(classes = ApplicationStart.class)
    @WebIntegrationTest(randomPort = true)
    public class HelloControllerTest {
    
        @Autowired
        private EmbeddedWebApplicationContext server;
    
        @Value("${local.server.port}")
        int port;
    
        @Before
        public void before() {
            RestAssured.port = port;
        }
    
        @Test
        public void showHelloWorldUsingGET() {
            RestAssured.when().get("/")
                    .then().statusCode(HttpStatus.SC_OK)
                    .body("greetings", equalTo("Hello World!"));
        }
    
    }

    ````

#### Referências
* https://www.jayway.com/2014/07/04/integration-testing-a-spring-boot-application/