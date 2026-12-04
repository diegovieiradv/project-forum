# ForumHub

API REST para um fórum, criada como desafio da formação Oracle Next Education (ONE/Alura). O projeto pratica CRUD, persistência e autenticação com Java e Spring Boot.

## O que o projeto demonstra

- Cadastro e gerenciamento de usuários e tópicos.
- Login com JWT e validação de token por filtro do Spring Security.
- Separação entre controllers, DTOs, modelos e repositórios JPA.

## Para começar

- Requisitos: JDK 17+ e MySQL local.
- Use um banco exclusivo para desenvolvimento. Configure `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` no seu ambiente, sem publicar credenciais no Git.
- Linux/macOS: `bash ./mvnw spring-boot:run`. Windows: `.\mvnw.cmd spring-boot:run`.

| Recurso | Ponto de entrada |
| --- | --- |
| Usuários | `/usuarios` |
| Tópicos | `/topicos` |
| Login | `POST /login` |

Consulte o [guia técnico original](src/README.md) para os exemplos de requisição. É um projeto de estudo: o teste presente verifica a inicialização; a cobertura do fluxo completo de login e autorização é uma evolução separada.
