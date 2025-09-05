# Take-Home Challenges for Back-End Developers

This set of challenges will require about **3 to 5 months** of study and effort to simulate real-world scenarios.

---

## 📚 Additional Resources

- For Design Patterns, bookmark this amazing resource: [https://refactoring.guru/design-patterns](https://refactoring.guru/design-patterns)

---

## Instructions for Participants

- **Fork** this project to get started with the challenges.
- If you are one of my mentees, **open a Pull Request** with the link to your public GitHub repo.

> 💡 **Tip:** Install [Podman Desktop](https://podman.io/). It is 98% of the time better and safer (no daemon and no root) and usually faster than Docker for using containers, with the exception of Docker Swarm and a few plugins.

**Before Starting:**  
Set up a **SonarQube Docker instance** for your project and try to maintain an **85% code coverage** with no code smells.

```sh
docker pull sonarqube:community
```

---

## Challenge 1: CRUD + Tests + Dockerfile

### Base Requirement

Create a web API CRUD in any programming language with a web-based database (use Neon, Turso, Supabase, PlanetScale, MongoDB Atlas, or another). The topic can be of your interest (Coffee, Gym, Restaurant Orders, etc.).

### Main Requirements

- **Req 1:** Dockerfile
- **Req 2:** Unit and Integration tests for the service layer (mock only the DB if possible).
- **Req 3:** Use Copilot, Codeium, or another AI to assist only with tests.
- **Req 4:** README with a detailed explanation on GitHub (an image is a plus).
- **Req 5:** GitHub Actions to publish to Docker Hub.

### Next Level (Challenge +)

- **Req Mid-Level 1:** Docker Compose with the challenge and a Postgres 17 with Alpine for local development.
- **Req Mid-Level 2:** An extra microservice for Authentication/Authorization, getting users from [randomuser.me](https://randomuser.me/). Save 3 users as admins in the DB and the remaining 97 users as regular users.
- **Req Mid-Level 3:** The README must have an image of the System Design and Database.
- **Req Mid-Level 4:** GitHub Actions to deploy to AWS, Azure, or GCP (using the Free Tier).

**📅 Due Date:** This challenge should take about one month. If it takes longer, you may have a gap in some technology or tool; focus on that and then resubmit the Pull Request.

#### Bonus Points

- **Junior:** TestContainers
- **Mid-Level:** Messaging between the authentication microservice and the CRUD.

---

## Challenge 2: Versioning + Caching

### Base Requirement

Add versioning and DragonFly or KeyDB for caching requests from Challenge 1.

### Main Requirements

- **Req 1:** Create a new version with `/v2/` endpoints and new features:
  - Get all entities paginated.
  - Search by entity name (ascending or descending) via **query params**.
  - Create an **ENUM** that makes sense for your CRUD.
  - An endpoint to get all entities from an ENUM with validation.
- **Req 2:** Choose between [DragonFly](https://www.dragonflydb.io/) or [KeyDB](https://docs.keydb.dev/), which are multithreaded alternatives to Redis, to cache the new endpoints and also the Get One Entity. (**DO NOT USE REDIS or VALKEY**)
- **Req 3:** Keep the old CRUD from Challenge 1 on endpoints starting with `/v1/` still online.
- **Req 4:** GitHub Actions → deploy the project to AWS, Azure, or GCP (using the Free Tier).
- **Req 5:** OpenAPI Docs for **ALL** endpoints (v1 and v2).

### Next Level (Challenge +)

- **Req Mid-Level 1:** Benchmark DragonFly, KeyDB, ValKey, and Redis with your CRUD V2 endpoints, using k6 or Gatling. (At least 100k requests for each endpoint for timing).
- **Req Mid-Level 2:** Use RabbitMQ to send messages from the CRUD V2 to the Authentication Service from Challenge 1.
- **Req Mid-Level 3:** Get all data paginated by limit and offset.

**📅 Due Date:** Two months after completing Challenge 1.

#### Bonus Points

- **Mid-Level:** Rate Limiting

---

## Challenge 3: New Frontier - MonoRepo

### Base Requirement

Create a new CRUD microservice in the same GitHub project (MonoRepo). This new service will communicate with the one from Challenge 1 via tRPC or gRPC.

### Main Requirements

- **Req 1:** Create a new CRUD microservice in the same GitHub project (MonoRepo). This new service will communicate with the one from Challenge 1 via tRPC or gRPC.
- **Req 2:** Architecture image in the README.
- **Req 3:** Kubernetes with API Gateway, Load Balancer, and 2 Pods for each CRUD (Challenge 1 and Challenge 3).
- **Req 4:** Update the OpenAPI to deprecate the v1 endpoints, **BUT DO NOT REMOVE THEM**. (This simulates real-world deprecation, which usually takes 6 to 12 months for clients to migrate).
- **Req 5:** HealthCheck and Status endpoints.

### Next Level (Challenge +)

- **Req Mid-Level 1:** Use KEDA to horizontally scale the application.
- **Req Mid-Level 2:** Configure your Kubernetes deployment with Graceful Shutdown.
- **Req Mid-Level 3:** Observability with OpenTelemetry.
- **Req Mid-Level 4:** Grafana

**📅 Due Date:** Two months after completing Challenge 2.

---

🎉 **If you manage to finish all this ahead of schedule, your skill level is a little above the competition! Focus on Data Structures and Algorithms (DSA) and LeetCode, and you'll soon land a great job!**
