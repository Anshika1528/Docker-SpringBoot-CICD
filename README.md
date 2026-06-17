<img width="1440" height="860" alt="Untitled 2" src="https://github.com/user-attachments/assets/6fb366ec-7e4b-4c4d-9af9-458a13703e64" />

# Docker Spring Boot CI/CD

A simple Spring Boot application containerized using Docker.

## Technologies Used

- Java 21
- Spring Boot
- Maven
- Docker

## Build the Project

```bash
./mvnw clean package
```

## Build Docker Image

```bash
docker build -t springboot-app:v1 .
```

## Run Docker Container

```bash
docker run -d -p 8080:8080 --name springboot-container springboot-app:v1
```

## Access Application

Open in browser:

```text
http://localhost:8080
```

Output:

```text
Hello Docker CI/CD
```

## Stop Container

```bash
docker stop springboot-container
```
