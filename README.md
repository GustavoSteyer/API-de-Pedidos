# Workshop Spring Boot 4 com JPA — API REST de pedidos

[![Licença](https://img.shields.io/github/license/GustavoSteyer/workshop-springboot4-jpa)](https://github.com/GustavoSteyer/workshop-springboot4-jpa/blob/main/LICENSE)
[![Java](https://img.shields.io/badge/Java-25-orange)](https://www.java.com)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-build-blue)](https://maven.apache.org)
[![H2](https://img.shields.io/badge/Banco-H2-lightgrey)](https://www.h2database.com)

## Sobre o projeto

API REST em Java com Spring Boot para gerenciar **usuários, pedidos, produtos e categorias**, como em um pequeno sistema de vendas.

É um **projeto de estudo**, desenvolvido durante o curso *Java COMPLETO Programação Orientada a Objetos + Projetos* (Udemy, professor Nelio Alves). O curso foi feito com Spring Boot 2 e Java 11, e eu refiz tudo na versão atual: **Spring Boot 4, Java 25 e `jakarta.persistence`** (no lugar de `javax`). Isso me obrigou a entender e resolver as diferenças de versão, e não apenas copiar o código.

O objetivo foi praticar o desenvolvimento de uma API em camadas, o mapeamento objeto-relacional com JPA/Hibernate e o tratamento de erros.

## Modelo de domínio

```mermaid
classDiagram
    User "1" --> "*" Order : faz
    Order "1" --> "0..1" Payment : tem
    Order "1" --> "*" OrderItem : contém
    OrderItem "*" --> "1" Product : refere
    Product "*" -- "*" Category : pertence
    class User {
        Long id
        String name
        String email
        String phone
    }
    class Payment {
        Long id
        Instant moment
    }
    class Product {
        Long id
        String name
        String description
        Double price
        String imgUrl
    }
    class Category {
        Long id
        String name
    }
    class Order {
        Instant moment
        OrderStatus orderStatus
        getTotal()
    }
    class OrderItem {
        Integer quantity
        Double price
        subTotal()
    }
    class OrderStatus {
        <<enumeration>>
        WAITING_PAYMENT
        PAID
        SHIPPED
        DELIVERED
        CANCELED
    }
    Order --> OrderStatus
```

## Funcionalidades

- Consulta de **usuários, pedidos, produtos e categorias** (listar todos e buscar por id).
- **CRUD completo de usuários**: inserir (`201`), atualizar (`200`) e excluir (`204`).
- **Senha protegida na resposta**: o campo `password` é aceito ao cadastrar o usuário, mas nunca é devolvido pela API (`@JsonProperty` com acesso `WRITE_ONLY`).
- Pedidos com itens, pagamento e **total calculado**.
- **Tratamento de exceções** com resposta padronizada (ex.: `404` quando o recurso não existe):

```json
{
  "timestamp": "2026-12-02T13:48:23Z",
  "status": 404,
  "error": "Resource not found",
  "message": "Resource not found. Id 999",
  "path": "/users/999"
}
```

## Tecnologias utilizadas

### Back end
- Java 25
- Spring Boot 4.2.0 (Spring Web MVC e Spring Data JPA)
- JPA / Hibernate
- Maven

### Banco de dados
- H2 (em memória, perfil de teste)

### Ferramentas
- Postman (testes das requisições)
- Eclipse (Spring Tools)
- Git e GitHub

## Competências praticadas

- Arquitetura em camadas: `resources` (controllers), `services`, `repositories` e `entities`
- Mapeamento JPA: associações um-para-muitos, muitos-para-muitos, um-para-um e chave composta (`@EmbeddedId`)
- API REST com os verbos GET, POST, PUT e DELETE e códigos HTTP corretos
- Tratamento de exceções com `@ControllerAdvice`
- Carga inicial de dados para testes (`TestConfig`)
- Controle de versão com Git e GitHub

## Como executar o projeto

### Back end
Pré-requisitos: Java 25

```bash
# clonar repositório
git clone https://github.com/GustavoSteyer/workshop-springboot4-jpa.git

# entrar na pasta do projeto
cd workshop-springboot4-jpa

# executar o projeto
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`. Exemplos para testar: `/users`, `/orders`, `/products` e `/categories`.

O banco H2 é em memória, então os dados são recriados a cada vez que a aplicação inicia. O console do banco fica em `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:testdb`, usuário `sa`, senha vazia).

## Publicação (deploy)

O curso traz uma etapa **opcional** de publicar a API na nuvem (Heroku com PostgreSQL), que é paga e exige cartão de crédito. Por isso **não fiz o deploy**: o projeto roda localmente, com o banco H2 em memória.

## Autor

**Gustavo Baccin Steyer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gustavo%20Steyer-blue)](https://www.linkedin.com/in/gustavo-steyer-1aa43a357)
[![GitHub](https://img.shields.io/badge/GitHub-GustavoSteyer-black)](https://github.com/GustavoSteyer)

## Agradecimentos

Projeto desenvolvido a partir do curso *Java COMPLETO Programação Orientada a Objetos + Projetos*, do professor Nelio Alves (Udemy / DevSuperior).

O repositório original do professor, que serviu de guia, está em [acenelio/workshop-springboot4-jpa](https://github.com/acenelio/workshop-springboot4-jpa).
