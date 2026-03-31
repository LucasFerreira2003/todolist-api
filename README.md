# 📋 To-Do List API

API REST para gerenciamento de tarefas desenvolvida com Spring Boot.

## 🚀 Tecnologias
- Java 17
- Spring Boot 3
- Spring Data JPA
- H2 Database
- Lombok

## ⚙️ Como rodar
```bash
mvn spring-boot:run
```
Acesse: http://localhost:8080

## 📌 Endpoints
| Método | URL | Descrição |
|--------|-----|-----------|
| GET | /tarefas | Lista todas as tarefas |
| GET | /tarefas/{id} | Busca tarefa por ID |
| POST | /tarefas | Cria nova tarefa |
| PUT | /tarefas/{id} | Atualiza tarefa |
| PATCH | /tarefas/{id}/concluir | Conclui tarefa |
| DELETE | /tarefas/{id} | Remove tarefa |

## 📦 Exemplo de requisição
```json
POST /tarefas
{
  "titulo": "Estudar Spring Boot",
  "descricao": "Focar na camada de Service"
}
```
```

Depois faz o commit:
```
docs: adiciona README com descrição e endpoints da API
