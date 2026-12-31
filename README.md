# Claro Dev Week 2024

Projeto de estudo desenvolvido durante a Claro Dev Week 2024, na plataforma DIO. É uma API REST em Java com Spring Boot para cadastro e consulta de usuários, com conta, cartão, notícias (news) e funcionalidades (features) associados ao modelo de domínio.

## Tecnologias utilizadas

- Java 17
- Spring Boot 3.3.5 (Spring Web e Spring Data JPA)
- Gradle (com Gradle Wrapper)
- H2 (runtime) e PostgreSQL (runtime)
- Springdoc OpenAPI (Swagger UI)

## Estrutura do projeto

O código principal fica na pasta `claro-dev-week-2024/`:

- `src/main/java/me/dio/Application.java` — classe principal da aplicação
- `src/main/java/me/dio/controlller/` — controller REST de usuários (`/users`, com busca por id e criação) e tratamento global de exceções
- `src/main/java/me/dio/domain/model/` — entidades do domínio (`User`, `Account`, `Card`, `Feature`, `News`)
- `src/main/java/me/dio/domain/repository/` — repositório de usuários (Spring Data JPA)
- `src/main/java/me/dio/domain/service/` — camada de serviço de usuários
- `src/main/resources/` — configurações da aplicação, com perfis `dev` e `prd`
- `build.gradle` — dependências e configuração do build
- `Procfile` — comando de execução do `.jar` gerado, usado na tentativa de publicação no Railway

Na raiz do repositório também há uma cópia compactada do projeto (`claro-dev-week-2024.zip`) e uma pasta `untitled/` com um projeto Java simples de estudo.

## Como executar

Pré-requisito: Java 17.

```bash
git clone https://github.com/wallyssonSantos81/claro-dev-week-2024
cd claro-dev-week-2024/claro-dev-week-2024
./gradlew bootRun
```

A aplicação sobe com o perfil configurado em `src/main/resources/application.properties`; os perfis `dev` e `prd` estão nos arquivos `application-dev.yml` e `application-prd.yml`.

## Autor

Wallisson Santos
