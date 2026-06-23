Rodar um projeto Spring Boot pela linha de comando é uma das formas mais práticas de testar a aplicação localmente.

Para a grande maioria dos projetos, você usará o **Maven** (`mvn`) ou o **Gradle** (`gradlew`) como gerenciador de dependências.

Aqui está como disparar a aplicação e, logo em seguida, a lista com os **15 principais comandos** que você precisa conhecer.

---

## Como rodar o projeto pela linha de comando

Abra o terminal na pasta raiz do seu projeto (onde fica o arquivo `pom.xml` ou `build.gradle`) e execute o comando correspondente:

### Se o seu projeto usa Maven:

```bash
./mvnw spring-boot:run

```

*(Nota: Se você tiver o Maven instalado globalmente, pode usar `mvn spring-boot:run`, mas usar o wrapper `./mvnw` garante que a versão correta do Maven do projeto seja usada).*

### Se o seu projeto usa Gradle:

```bash
./gradlew bootRun

```

---

## Os 15 principais comandos para Spring Boot (Maven & Gradle)

Aqui estão os comandos mais vitais para o dia a dia de desenvolvimento, divididos por sua função.

### 🛠️ Compilação e Build

* **1. Limpar o projeto**
* **Maven:** `./mvnw clean`
* **Gradle:** `./gradlew clean`
* *O que faz:* Apaga a pasta de builds anteriores (`target` ou `build`), garantindo que nenhum arquivo antigo interfira na nova compilação.


* **2. Compilar o projeto**
* **Maven:** `./mvnw compile`
* **Gradle:** `./gradlew compileJava`
* *O que faz:* Apenas compila as classes Java do projeto, sem gerar o arquivo final (.jar) e sem rodar testes.


* **3. Empacotar a aplicação (Gerar o .jar/.war)**
* **Maven:** `./mvnw package`
* **Gradle:** `./gradlew build`
* *O que faz:* Compila o código, roda os testes e gera o arquivo executável na pasta `target` (Maven) ou `build/libs` (Gradle).


* **4. Empacotar pulando os testes (Rápido)**
* **Maven:** `./mvnw package -DskipTests`
* **Gradle:** `./gradlew build -x test`
* *O que faz:* Gera o arquivo executável ignorando a etapa de testes unitários. Útil para builds rápidos em ambiente local.


* **5. Limpar e empacotar (O mais recomendado antes do deploy)**
* **Maven:** `./mvnw clean package`
* **Gradle:** `./gradlew clean build`
* *O que faz:* Garante um build 100% novo, deletando arquivos antigos e gerando um novo pacote do zero.



### 🧪 Testes e Qualidade

* **6. Executar os testes**
* **Maven:** `./mvnw test`
* **Gradle:** `./gradlew test`
* *O que faz:* Executa todos os testes unitários e de integração do projeto e exibe o relatório no terminal.


* **7. Executar apenas um teste específico**
* **Maven:** `./mvnw test -Dtest=NomeDaClasseTest`
* **Gradle:** `./gradlew test --tests "NomeDaClasseTest"`
* *O que faz:* Roda apenas os testes da classe especificada, poupando tempo durante a depuração.



### 🚀 Execução Avançada e Ambientes (Profiles)

* **8. Rodar a aplicação com um Profile específico**
* **Maven:** `./mvnw spring-boot:run -Dspring-boot.run.profiles=prod`
* **Gradle:** `./gradlew bootRun --args='--spring.profiles.active=prod'`
* *O que faz:* Ativa configurações específicas (ex: `application-prod.properties`) para rodar simulando o ambiente de produção.


* **9. Rodar o arquivo .jar diretamente (Sem Maven/Gradle)**
* **Comando:** `java -jar target/nome-do-projeto.jar`
* *O que faz:* Executa o pacote final gerado. É exatamente assim que a aplicação roda dentro de um servidor de produção ou container Docker.


* **10. Rodar o .jar definindo uma porta diferente na hora**
* **Comando:** `java -jar target/nome-do-projeto.jar --server.port=8081`
* *O que faz:* Sobrescreve a porta padrão (8080) definida no código, permitindo subir várias instâncias da mesma aplicação na máquina.



### 🔍 Dependências e Diagnóstico

* **11. Ver a árvore de dependências**
* **Maven:** `./mvnw dependency:tree`
* **Gradle:** `./gradlew dependencies`
* *O que faz:* Mostra todas as bibliotecas do projeto e as subdependências delas. Crucial para resolver conflitos de versões de JARs ("Jar Hell").


* **12. Baixar dependências sem buildar**
* **Maven:** `./mvnw dependency:go-offline`
* **Gradle:** `./gradlew build --refresh-dependencies`
* *O que faz:* Força o download de todas as bibliotecas necessárias para o repositório local, preparando o ambiente para trabalhar offline.



### ⚡ Produtividade e Ferramentas

* **13. Spring Boot DevTools (Reload automático no terminal)**
* Se você tiver a dependência `spring-boot-devtools` no projeto, ao rodar `./mvnw spring-boot:run`, basta abrir outro terminal e rodar `./mvnw compile`. O Spring Boot vai reiniciar a aplicação instantaneamente apenas com as alterações.


* **14. Exibir a versão do gerenciador**
* **Maven:** `./mvnw -v`
* **Gradle:** `./gradlew -v`
* *O que faz:* Exibe a versão do Java e do Maven/Gradle que o projeto está utilizando. Bom para checar incompatibilidades.


* **15. Ajuda do Plugin do Spring Boot**
* **Maven:** `./mvnw spring-boot:help`
* **Gradle:** `./gradlew tasks`
* *O que faz:* Lista todas as ações e customizações possíveis que o plugin do Spring Boot oferece nativamente no terminal.