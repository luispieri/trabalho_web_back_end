# API de Gerenciamento de Tarefas

API RESTful para gerenciamento de tarefas desenvolvida com Spring Boot.

## Tecnologias Utilizadas

- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- MySQL
- Maven

## Configuração do Banco de Dados

Criar banco de dados MySQL:

```sql
CREATE DATABASE tarefas_db;
```

Configurar usuário e senha no arquivo `application.properties`.

## Executar a Aplicação

```bash
mvn spring-boot:run
```

A aplicação estará disponível em `http://localhost:8080`

## Endpoints da API

### Criar Tarefa
- **POST** `/api/tarefas`
- Body:
```json
{
  "nome": "Implementar API",
  "dataEntrega": "2025-11-15",
  "responsavel": "João Silva"
}
```

### Listar Todas as Tarefas
- **GET** `/api/tarefas`

### Buscar Tarefa por ID
- **GET** `/api/tarefas/{id}`

### Atualizar Tarefa
- **PUT** `/api/tarefas/{id}`
- Body:
```json
{
  "nome": "Implementar API Atualizada",
  "dataEntrega": "2025-11-20",
  "responsavel": "Maria Santos"
}
```

### Remover Tarefa
- **DELETE** `/api/tarefas/{id}`

## Estrutura do Projeto

```
src/
├── main/
│   ├── java/
│   │   └── com/api/tarefas/
│   │       ├── controller/
│   │       │   └── TarefaController.java
│   │       ├── model/
│   │       │   └── Tarefa.java
│   │       ├── repository/
│   │       │   └── TarefaRepository.java
│   │       └── TarefasApplication.java
│   └── resources/
│       └── application.properties
```

## Testando a API

Importar o arquivo `Tarefas_API.postman_collection.json` no Postman para testar todos os endpoints.
