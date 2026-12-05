# Lista de Tarefas — Parte 01: API REST com Spring Boot + Thymeleaf

- **Aluno:** Carlos Eduardo de Andrade Gonçalves (GitHub: [car-los-oss](https://github.com/car-los-oss))
- **Escola:** ETEC Pedro D'Arcádia Neto — Assis/SP
- **Curso:** Técnico em Informática para Internet integrado ao Médio (MTEC) — 3º ano A
- **Professor:** Ricardo Lucas Pires
- **Disciplina:** Sistemas Web II

API REST central (fonte única da verdade) consumida pelo cliente web Svelte (Parte 02) e pelo cliente desktop Java Swing (Parte 03).

## Tecnologias
- Java 17+ · Spring Boot (Maven) · Spring Web · Spring Data JPA · Thymeleaf · H2 (em memória)
- CORS liberado em `TarefaRestController` (`@CrossOrigin(origins = "*")`) para o Svelte na porta 5173

## Endpoints
| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/tarefas` | Lista todas as tarefas |
| POST | `/api/tarefas` | Cria uma tarefa |
| PUT | `/api/tarefas/{id}` | Atualiza descrição/status |
| DELETE | `/api/tarefas/{id}` | Exclui uma tarefa |
| GET | `/tarefas` | Interface web Thymeleaf |
| GET | `/h2-console` | Console do banco H2 (JDBC URL: `jdbc:h2:mem:testdb`, usuário `sa`) |

## Como executar (Windows / PowerShell)
```powershell
.\mvnw.cmd spring-boot:run
```
A API sobe em http://localhost:8080/api/tarefas

## Repositórios relacionados
- Cliente Web (Svelte): https://github.com/car-los-oss/web-svelte
- Cliente Desktop (Java Swing): https://github.com/car-los-oss/desktop-swing