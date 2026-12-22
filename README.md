# API Fórum

API REST de fórum feita com Java e Spring Boot. Usuários cadastrados criam, listam, atualizam e excluem tópicos, e o acesso às rotas protegidas é controlado com autenticação JWT.

Projeto desenvolvido como desafio da Alura, com foco em back-end: regras de negócio, persistência com JPA e segurança com Spring Security.

## O que a API faz

- Cadastro de usuário com senha protegida por BCrypt
- Login com e-mail e senha, retornando um token JWT assinado
- CRUD completo de tópicos: criar, listar, detalhar, atualizar e excluir
- Rotas protegidas: sem token válido no cabeçalho `Authorization: Bearer`, a requisição é recusada
- Validação dos dados de entrada com Bean Validation

## Como a autenticação funciona

1. O usuário se cadastra e faz login em `POST /auth` com e-mail e senha.
2. A API valida as credenciais e devolve um token JWT assinado, com prazo de expiração.
3. Nas próximas requisições, o token vai no cabeçalho `Authorization: Bearer <token>`.
4. Um filtro de segurança valida o token em cada requisição antes de liberar as rotas protegidas. A sessão é stateless, ou seja, o servidor não guarda estado de login.

## Tecnologias

- Java 17
- Spring Boot
- Spring Web (REST)
- Spring Security + JWT
- Spring Data JPA + Hibernate
- MySQL
- Maven

## Como rodar

Pré-requisitos: Java 17, Maven e MySQL instalados.

```bash
git clone https://github.com/kauan-meirelles/forum-desafioalura.git
cd forum-desafioalura/forumhub
```

Configure o acesso ao banco e o segredo do JWT em `src/main/resources/application.properties` e rode:

```bash
mvn spring-boot:run
```

A API sobe em `http://localhost:8080`.

## Autor

Kauan Meirelles, desenvolvedor full stack júnior de Salvador.
LinkedIn: https://www.linkedin.com/in/kauan-meirelles
