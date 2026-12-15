<p align="center">
  <img src="./assets/profile-java-coffee.svg" width="100%" alt="Vinícius Oliveira — Backend Java · Spring Boot · APIs REST. Xícara de café com vapor animado.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vin%C3%ADcius-oliveira-1770b7306"><img src="https://img.shields.io/badge/LinkedIn-162337?style=for-the-badge&logo=linkedin&logoColor=61DBCA" alt="LinkedIn"></a>
  <a href="mailto:vine.og23@gmail.com"><img src="https://img.shields.io/badge/Email-162337?style=for-the-badge&logo=gmail&logoColor=61DBCA" alt="E-mail"></a>
  <a href="https://vinicode.dev"><img src="https://img.shields.io/badge/Portf%C3%B3lio-162337?style=for-the-badge&logo=firefox&logoColor=6CA6FF" alt="Portfólio"></a>
  <a href="https://vistoria-app.com"><img src="https://img.shields.io/badge/Vistoria%20no%20ar-162337?style=for-the-badge&logo=googlechrome&logoColor=61DBCA" alt="Vistoria — aplicação online"></a>
</p>

<p align="center">
  <strong>Desenvolvedor back-end Java · buscando estágio ou primeira vaga júnior</strong><br>
  São Carlos/SP · Remoto ou híbrido
</p>

Construo APIs com **Java e Spring Boot**: persistência com PostgreSQL e Flyway, mensageria com Kafka e testes contra banco e broker reais. Curso Engenharia de Software e a pós em Arquitetura e Desenvolvimento Java na FIAP, depois de concluir Fisioterapia na UFSCar.

<sub>Java back-end developer (Spring Boot, PostgreSQL, Kafka, Testcontainers) looking for an internship or first junior role. Remote or hybrid.</sub>

## Projetos em destaque

### 🩺 [Medflow](https://github.com/vineog23-boop/medflow) · projeto pessoal

API clínica de pacientes, exames, ordens e laudos. O ponto central é evitar a escrita dupla entre banco e broker: a ordem e o evento são gravados na mesma transação (**Transactional Outbox**), um publicador envia ao Kafka e cada consumidor deduplica por `(event_id, consumer_group)`. Falha repetida vai para **Dead Letter Topic** com backoff.

**140 testes** (domínio, Mockito, MockMvc, Testcontainers com PostgreSQL e Kafka reais), erros em RFC 9457, Flyway com `ddl-auto=validate` e CI no GitHub Actions. Próximos passos: Spring Security e OpenAPI.

`Java 21` `Spring Boot 4` `PostgreSQL` `Kafka` `Flyway` `Testcontainers` `GitHub Actions`

### 🏗️ [Vistoria](https://vistoria-app.com) · projeto em equipe · 2º lugar no Tech4Change FIAP 2026

App web que guia o comprador na vistoria da entrega das chaves: captura de fotos por ambiente, análise por IA e relatório em PDF. Atuei no back-end e no front-end: integração com o Gemini, com validação das respostas e tratamento de falhas; autenticação e autorização com JWT; e o PDF com fotos marcadas na área de cada achado. **36 pull requests meus integrados** no repositório do time.

O app está no ar; o repositório é privado, da organização do grupo. [Acessar a aplicação →](https://vistoria-app.com)

`Java 21` `Spring Boot 3.2` `Spring Security` `JWT` `Gemini` `Next.js` `TypeScript`

### 🍽️ [GastroHub](https://github.com/GabouKing/gastrohub) · Tech Challenge FIAP · equipe de 5

CRUD de itens de cardápio em Clean Architecture, **38 testes** e gate de cobertura de **80% no JaCoCo**; o [PR #5](https://github.com/GabouKing/gastrohub/pull/5) registra 93,38% de cobertura de linhas. Na fase 1, entreguei a [documentação Swagger, testes e README](https://github.com/Joaomacosdev/gastrohub/pull/15).

`Java` `Spring Boot` `Clean Architecture` `JUnit` `Mockito` `JaCoCo`

### ☁️ [Tech Challenge Cloud](https://github.com/RafaelSoaresA/Tech-Challenge-4---Cloud) · FIAP · equipe

Aplicação serverless com Lambdas em Java e Quarkus. Participei das histórias de [segurança, monitoramento e qualidade](https://github.com/RafaelSoaresA/Tech-Challenge-4---Cloud/pull/8), com infraestrutura em AWS SAM e deploy por GitHub Actions.

`Java 21` `Quarkus` `AWS Lambda` `AWS SAM` `DynamoDB`

<details>
<summary><strong>Mais projetos</strong></summary>

- [Lanchonete API](https://github.com/vineog23-boop/lanchonete-api): API REST em camadas para clientes, produtos, pedidos e entregadores, com DTOs, Bean Validation e Swagger.
- [TechNews](https://github.com/vineog23-boop/technews): clone do TabNews no curso.dev, com Next.js, PostgreSQL, testes Jest e deploy na Vercel.
- [Java Studies Portfolio](https://github.com/vineog23-boop/java-studies-portfolio): lógica, orientação a objetos e pequenos projetos em Java.

</details>

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,kafka,docker" alt="Java, Spring, PostgreSQL, Kafka, Docker">
</p>

- **Back-end:** Java 21 · Spring Boot · Spring Data JPA · Bean Validation · APIs REST
- **Dados e mensageria:** PostgreSQL · MySQL · Flyway · Kafka · Outbox transacional
- **Testes:** JUnit 5 · Mockito · MockMvc · Testcontainers · JaCoCo
- **Entrega:** Git · Maven · Docker Compose · GitHub Actions · OpenAPI

## Formação

- **Engenharia de Software, FIAP:** previsão de conclusão em 2028.
- **Pós-graduação em Arquitetura e Desenvolvimento Java, FIAP:** em andamento, conclusão prevista em dez/2026.
- **Fisioterapia, UFSCar:** concluída em 2025.
- **Em andamento:** curso.dev (Filipe Deschamps) e mentoria em back-end com Fernanda Kipper.

<details>
<summary><strong>🎮 Minhas contribuições em versão arcade</strong></summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/activity/galaga-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/activity/galaga.svg">
    <img src="./assets/activity/galaga-dark.svg" width="100%" alt="Galaga animado com as contribuições de Vinícius no GitHub">
  </picture>
</p>

</details>

---

<p align="center">
  <a href="https://www.linkedin.com/in/vin%C3%ADcius-oliveira-1770b7306">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:vine.og23@gmail.com">vine.og23@gmail.com</a>
  &nbsp;·&nbsp;
  <a href="https://vinicode.dev">vinicode.dev</a>
</p>
