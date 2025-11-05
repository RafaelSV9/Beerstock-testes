🍺 Beer Stock API — Spring Boot + JUnit + Mockito (TDD)

Projeto desenvolvido como parte de um Labs de Testes Unitários com Spring Boot, focando em boas práticas de TDD (Test Driven Development) e uso de frameworks como JUnit 5 e Mockito para criação e validação de testes automatizados.

📘 Descrição do Projeto

O objetivo é implementar e testar uma API REST para o gerenciamento de estoques de cervejas, incluindo as operações de:

Criação de cervejas (evitando duplicidade);

Listagem de todas as cervejas cadastradas;

Consulta por nome;

Exclusão de registros;

Incremento e decremento de estoque, respeitando os limites definidos.

Durante o desenvolvimento, foram aplicados os princípios de TDD, escrevendo os testes antes da implementação das funcionalidades.

🧰 Tecnologias Utilizadas
Categoria	Tecnologias
Back-end	Java 17, Spring Boot 3
Banco de dados	H2 (em memória)
Build e Gestão de Dependências	Maven
Testes	JUnit 5, Mockito, MockMvc
Cobertura de Testes	JaCoCo
⚙️ Estrutura de Pacotes
com.rafaelsv.beerstock
├── controller   # Controladores REST
├── dto          # Objetos de transferência de dados (BeerDTO)
├── exception    # Exceções personalizadas
├── mapper       # Conversão entre DTO e entidade
├── model        # Entidades JPA (Beer)
├── repository   # Interfaces do Spring Data JPA
├── service      # Regras de negócio e TDD aplicado
└── BeerstockApplication.java

🚀 Como Executar
Pré-requisitos

Java 17+

Maven 3.9+

Executando os testes
mvn clean test


Após rodar os testes, o relatório de cobertura estará disponível em:

target/site/jacoco/index.html

Subindo a aplicação
mvn spring-boot:run


A API será iniciada em:
👉 http://localhost:8080

Console do H2 Database:
👉 http://localhost:8080/h2-console
(JDBC URL: jdbc:h2:mem:beerdb)

📡 Endpoints Principais
Método	Endpoint	Descrição
POST	/api/v1/beers	Cadastra uma nova cerveja
GET	/api/v1/beers	Lista todas as cervejas
GET	/api/v1/beers/byName?name=IPA	Busca cerveja pelo nome
DELETE	/api/v1/beers/{id}	Exclui uma cerveja
PATCH	/api/v1/beers/{id}/increment?quantity=10	Incrementa o estoque
PATCH	/api/v1/beers/{id}/decrement?quantity=5	Decrementa o estoque
Exemplo de JSON
{
  "name": "IPA",
  "brand": "BrewCo",
  "max": 50,
  "quantity": 10
}

🧪 Testes Implementados
🧱 BeerServiceTest

Criação de cerveja nova

Erro ao cadastrar duplicada

Listagem e busca por nome

Exclusão de registro

Incremento/decremento com validações

Testes de exceções específicas:

BeerAlreadyRegisteredException

BeerNotFoundException

BeerStockExceededException

BeerStockInsufficientException

🌐 BeerControllerTest

Validação dos endpoints REST via MockMvc

Códigos de retorno (201, 200, 204)

Validação de JSONs retornados

🧩 TDD na Prática

1️⃣ Escreva um teste que falha (exemplo: increment_shouldThrow_whenExceedsMax)
2️⃣ Implemente o código mínimo necessário para passar no teste
3️⃣ Refatore mantendo todos os testes verdes
4️⃣ Repita o ciclo até completar as funcionalidades

📊 Relatório de Cobertura

Após mvn test, abra o arquivo:

target/site/jacoco/index.html


E veja o percentual de cobertura de classes, métodos e linhas.
📈 Meta recomendada: acima de 85%.

🧑‍💻 Autor

Rafael dos Santos Vicente
GitHub: RafaelSV9

Projeto criado com foco em aprendizado, portfólio e boas práticas de testes automatizados.
