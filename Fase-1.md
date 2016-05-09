## Aplicação web minima com Spring Boot

1. Crie um diretório com nome ```spring-boot```
2. Dentro deste diretório crie a estrutura de um projeto maven:
    ````
    $ mkdir -p src/main/java 
    $ mkdir -p src/main/resurces
    
    $ mkdir -p src/test/java 
    $ mkdir -p src/resources/java  
    ````
3. Copie para a raiz do projeto este [pom.xml](https://gist.github.com/diegoicosta/86e9ad94d5b795de5d8a08f471df8167)
4. Crie um controller 
    ````
    package moip.poc.web;

    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RestController;

    @RestController
    public class HelloController {

        @RequestMapping("/")
        public String home() {
            return "Hello World!";
        }
    }
    ````
5. Crie uma classe que inicie a aplicação
    ````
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

    ````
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
