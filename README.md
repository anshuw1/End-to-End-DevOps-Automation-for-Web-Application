# End-to-End DevOps Automation for a Web Application

A Spring Boot web application with a CI/CD pipeline: Maven build, Docker image, and Jenkins automation.

## Tech stack

Java, Spring Boot, Maven, Docker, Jenkins

## Project layout

- `src/main/java/` — application source and static assets
- `pom.xml` — Maven build configuration
- `DockerFile` — container image definition
- `JeniknsFiles` — Jenkins pipeline definition

## Run locally

```bash
mvn spring-boot:run
```

## Build with Docker

```bash
docker build -f DockerFile -t web-app .
docker run -p 8080:8080 web-app
```

## Licence

MIT — see [LICENSE](LICENSE).
