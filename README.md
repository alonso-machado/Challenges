# Desafios Take-Home para Desenvolvedores Back-End

Este conjunto de desafios exigirá cerca de **3 a 5 meses** de estudo e esforço para simular cenários do mundo real.

---

## 📚 Recursos Adicionais

- Para Design Patterns, salve este recurso incrível: [https://refactoring.guru/design-patterns](https://refactoring.guru/design-patterns)

---

## Instruções para Participantes

- **Faça um fork** deste projeto para começar os desafios.
- Se você é um dos meus mentorados, **abra um Pull Request** com o link para o seu repositório público no GitHub.

> 💡 **Dica:** Instale o [Podman Desktop](https://podman.io/). Ele é melhor e mais seguro na maioria dos casos (sem daemon e sem root) e geralmente mais rápido que o Docker para usar containers, exceto pelo Docker Swarm e alguns plugins.

**Antes de começar:**  
Configure uma **instância Docker do SonarQube** para seu projeto e tente manter **85% de cobertura de código** sem code smells.

```sh
docker pull sonarqube:community
```

---

## Desafio 1: CRUD + Testes + Dockerfile

### Requisito Base

Crie um CRUD de API web em qualquer linguagem de programação com um banco de dados baseado na web (use Neon, Turso, Supabase, PlanetScale, MongoDB Atlas ou outro). O tema pode ser de seu interesse (Café, Academia, Pedidos de Restaurante, etc.).

### Requisitos Principais

- **Req 1:** Dockerfile
- **Req 2:** Testes unitários e de integração para a camada de serviço (mock apenas o BD se possível).
- **Req 3:** Use Copilot, Codeium ou outra IA apenas para auxiliar nos testes.
- **Req 4:** README com explicação detalhada no GitHub (uma imagem é um diferencial).
- **Req 5:** GitHub Actions para publicar no Docker Hub.

### Próximo Nível (Challenge +)

- **Req Nível Médio 1:** Docker Compose com o desafio e um Postgres 17 com Alpine para desenvolvimento local.
- **Req Nível Médio 2:** Um microserviço extra para Autenticação/Autorização, obtendo usuários de [randomuser.me](https://randomuser.me/). Salve 3 usuários como admins no BD e os outros 97 como usuários comuns.
- **Req Nível Médio 3:** O README deve ter uma imagem do Design do Sistema e do Banco de Dados.
- **Req Nível Médio 4:** GitHub Actions para deploy na AWS, Azure ou GCP (usando o Free Tier).

**📅 Prazo:** Este desafio deve levar cerca de um mês. Se demorar mais, pode haver uma lacuna em alguma tecnologia ou ferramenta; foque nisso e depois envie novamente o Pull Request.

#### Pontos Bônus

- **Júnior:** TestContainers
- **Nível Médio:** Mensageria entre o microserviço de autenticação e o CRUD.

---

## Desafio 2: Versionamento + Cache

### Requisito Base

Adicione versionamento e DragonFly ou KeyDB para cachear requisições do Desafio 1.

### Requisitos Principais

- **Req 1:** Crie uma nova versão com endpoints `/v2/` e novos recursos:
  - Buscar todas as entidades paginadas.
  - Buscar por nome da entidade (ascendente ou descendente) via **query params**.
  - Crie um **ENUM** que faça sentido para seu CRUD.
  - Um endpoint para buscar todas as entidades de um ENUM com validação.
- **Req 2:** Escolha entre [DragonFly](https://www.dragonflydb.io/) ou [KeyDB](https://docs.keydb.dev/), que são alternativas multithreaded ao Redis, para cachear os novos endpoints e também o Get One Entity. (**NÃO USE REDIS ou VALKEY**)
- **Req 3:** Mantenha o CRUD antigo do Desafio 1 nos endpoints começando com `/v1/` ainda online.
- **Req 4:** GitHub Actions → deploy do projeto na AWS, Azure ou GCP (usando o Free Tier).
- **Req 5:** OpenAPI Docs para **TODOS** os endpoints (v1 e v2).

### Próximo Nível (Challenge +)

- **Req Nível Médio 1:** Benchmark DragonFly, KeyDB, ValKey e Redis com seus endpoints do CRUD V2, usando k6 ou Gatling. (Pelo menos 100k requisições para cada endpoint para medir o tempo).
- **Req Nível Médio 2:** Use RabbitMQ para enviar mensagens do CRUD V2 para o Serviço de Autenticação do Desafio 1.
- **Req Nível Médio 3:** Buscar todos os dados paginados por limit e offset.

**📅 Prazo:** Dois meses após concluir o Desafio 1.

#### Pontos Bônus

- **Nível Médio:** Rate Limiting

---

## Desafio 3: Nova Fronteira - MonoRepo

### Requisito Base

Crie um novo microserviço CRUD no mesmo projeto GitHub (MonoRepo). Este novo serviço irá se comunicar com o do Desafio 1 via tRPC ou gRPC.

### Requisitos Principais

- **Req 1:** Crie um novo microserviço CRUD no mesmo projeto GitHub (MonoRepo). Este novo serviço irá se comunicar com o do Desafio 1 via tRPC ou gRPC.
- **Req 2:** Imagem da arquitetura no README.
- **Req 3:** Kubernetes com API Gateway, Load Balancer e 2 Pods para cada CRUD (Desafio 1 e Desafio 3).
- **Req 4:** Atualize o OpenAPI para depreciar os endpoints v1, **MAS NÃO OS REMOVA**. (Isso simula a depreciação real, que geralmente leva de 6 a 12 meses para os clientes migrarem).
- **Req 5:** Endpoints de HealthCheck e Status.

### Próximo Nível (Challenge +)

- **Req Nível Médio 1:** Use KEDA para escalar horizontalmente a aplicação.
- **Req Nível Médio 2:** Configure seu deployment no Kubernetes com Graceful Shutdown.
- **Req Nível Médio 3:** Observabilidade com OpenTelemetry.
- **Req Nível Médio 4:** Grafana

**📅 Prazo:** Dois meses após concluir o Desafio 2.

---

🎉 **Se você conseguir terminar tudo isso antes do prazo, seu nível está um pouco acima da concorrência! Foque em Estruturas de Dados e Algoritmos (EDA) e LeetCode, e logo conseguirá um ótimo emprego!**
