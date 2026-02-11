## Documentação da API - MBServer

API do MERNBoard para gerenciamento de tarefas.

## Base URL
```
http://localhost:{PORT}
```

---

## Autenticação

Rotas protegidas requerem token JWT no header:
```
Authorization: Bearer <token>
```

---

## Rotas Públicas

### 1. Health Check
**GET** `/`

Verifica se a API está funcionando.

**Response:**
- **200 OK**
```json
"Hello!"
```

---

### 2. Login
**POST** `/auth/login`

Autentica um usuário e retorna token de acesso.

**Request Body:**
```json
{
  "email": "usuario@example.com",
  "password": "senha123"
}
```

**Responses:**
- **200 OK**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

- **400 Bad Request**
```json
{
  "error": "Email e senha são obrigatórios"
}
```

- **401 Unauthorized**
```json
{
  "error": "Credenciais inválidas"
}
```

- **500 Internal Server Error**
```json
{
  "error": "Erro no servidor ao processar login"
}
```

---

### 3. Registrar
**POST** `/auth/registrar`

Cria uma nova conta de usuário.

**Request Body:**
```json
{
  "nome": "João Silva",
  "email": "joao@example.com",
  "password": "senha123"
}
```

**Responses:**
- **201 Created**
```json
{
  "message": "Usuário registrado com sucesso! Realize o login para obter seu token de acesso."
}
```

- **400 Bad Request**
```json
{
  "error": "Nome, email e senha são obrigatórios"
}
```

- **409 Conflict**
```json
{
  "error": "Email já cadastrado"
}
```

- **500 Internal Server Error**
```json
{
  "error": "Erro no servidor ao processar registro"
}
```

---

## Rotas Protegidas (Tarefas)

Todas as rotas abaixo requerem autenticação via token JWT.

### 4. Listar Minhas Tarefas
**GET** `/usuario/tarefas`

Retorna todas as tarefas do usuário autenticado.

**Headers:**
```
Authorization: Bearer <token>
```

**Responses:**
- **200 OK**
```json
[
  {
    "id": "507f1f77bcf86cd799439011",
    "usuarioID": "507f191e810c19729de860ea",
    "titulo": "Estudar Node.js",
    "descricao": "Revisar conceitos de async/await",
    "status": "EM_ANDAMENTO",
    "prioridade": "ALTA",
    "categoria": "Estudos",
    "tags": ["nodejs", "javascript"],
    "deadline": "2024-12-31T23:59:59.000Z",
    "completadaEm": null,
    "criadoEm": "2024-01-15T10:00:00.000Z",
    "atualizadoEm": "2024-01-15T10:00:00.000Z"
  }
]
```

- **401 Unauthorized**
```json
{
  "error": "Usuário não autenticado!"
}
```

- **500 Internal Server Error**
```json
{
  "error": "Ocorreu um erro ao listar tarefas"
}
```

---

### 5. Criar Tarefa
**POST** `/usuario/tarefas`

Cria uma nova tarefa para o usuário autenticado.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "titulo": "Estudar Node.js",
  "descricao": "Revisar conceitos de async/await",
  "status": "PENDENTE",
  "prioridade": "ALTA",
  "categoria": "Estudos",
  "tags": ["nodejs", "javascript"],
  "deadline": "2024-12-31T23:59:59.000Z"
}
```

**Campos:**
- `titulo` (obrigatório): string
- `descricao` (opcional): string
- `status` (opcional): enum ["PENDENTE", "EM_ANDAMENTO", "CONCLUIDA"] - padrão: "PENDENTE"
- `prioridade` (opcional): enum ["BAIXA", "MEDIA", "ALTA"] - padrão: "MEDIA"
- `categoria` (opcional): string
- `tags` (opcional): array de strings
- `deadline` (opcional): data ISO 8601

**Responses:**
- **201 Created**
```json
{
  "id": "507f1f77bcf86cd799439011",
  "usuarioID": "507f191e810c19729de860ea",
  "titulo": "Estudar Node.js",
  "descricao": "Revisar conceitos de async/await",
  "status": "PENDENTE",
  "prioridade": "ALTA",
  "categoria": "Estudos",
  "tags": ["nodejs", "javascript"],
  "deadline": "2024-12-31T23:59:59.000Z",
  "completadaEm": null,
  "criadoEm": "2024-01-15T10:00:00.000Z",
  "atualizadoEm": "2024-01-15T10:00:00.000Z"
}
```

- **400 Bad Request**
```json
{
  "error": "Mensagem de erro de validação"
}
```

- **401 Unauthorized**
```json
{
  "error": "Usuário não autenticado!"
}
```

- **500 Internal Server Error**
```json
{
  "error": "Ocorreu um erro ao criar tarefa"
}
```

---

### 6. Atualizar Tarefa
**PUT** `/usuario/tarefas/:id`  
**PATCH** `/usuario/tarefas/:id`

Atualiza uma tarefa existente do usuário autenticado.

**Headers:**
```
Authorization: Bearer <token>
```

**URL Parameters:**
- `id`: ID da tarefa (MongoDB ObjectId)

**Request Body:**
```json
{
  "titulo": "Estudar Node.js - Atualizado",
  "status": "CONCLUIDA",
  "completadaEm": "2024-01-20T15:30:00.000Z"
}
```

**Campos (todos opcionais):**
- `titulo`: string
- `descricao`: string
- `status`: enum ["PENDENTE", "EM_ANDAMENTO", "CONCLUIDA"]
- `prioridade`: enum ["BAIXA", "MEDIA", "ALTA"]
- `categoria`: string
- `tags`: array de strings
- `deadline`: data ISO 8601
- `completadaEm`: data ISO 8601

**Responses:**
- **202 Accepted**
```json
{
  "id": "507f1f77bcf86cd799439011",
  "usuarioID": "507f191e810c19729de860ea",
  "titulo": "Estudar Node.js - Atualizado",
  "descricao": "Revisar conceitos de async/await",
  "status": "CONCLUIDA",
  "prioridade": "ALTA",
  "categoria": "Estudos",
  "tags": ["nodejs", "javascript"],
  "deadline": "2024-12-31T23:59:59.000Z",
  "completadaEm": "2024-01-20T15:30:00.000Z",
  "criadoEm": "2024-01-15T10:00:00.000Z",
  "atualizadoEm": "2024-01-20T15:30:00.000Z"
}
```

- **400 Bad Request**
```json
{
  "error": "O ID fornecido é inválido!"
}
```

- **401 Unauthorized**
```json
{
  "error": "Usuário não autenticado!"
}
```

- **404 Not Found**
```json
{
  "error": "Tarefa não encontrada ou permissão negada"
}
```

- **500 Internal Server Error**
```json
{
  "error": "Ocorreu um erro ao atualizar tarefa"
}
```

---

### 7. Deletar Tarefa
**DELETE** `/usuario/tarefas/:id`

Remove uma tarefa do usuário autenticado.

**Headers:**
```
Authorization: Bearer <token>
```

**URL Parameters:**
- `id`: ID da tarefa (MongoDB ObjectId)

**Responses:**
- **204 No Content**
  - Sem corpo de resposta

- **400 Bad Request**
```json
{
  "error": "O ID fornecido é inválido!"
}
```

- **401 Unauthorized**
```json
{
  "error": "Usuário não autenticado!"
}
```

- **404 Not Found**
```json
{
  "error": "Tarefa não encontrada"
}
```

- **500 Internal Server Error**
```json
{
  "error": "Ocorreu um erro ao deletar tarefa"
}
```

---

## Modelos de Dados

### Usuario
```typescript
{
  id: string,
  nome: string,
  email: string,
  usuarioRole: "USUARIO" | "ADMIN",
  criadoEm: Date,
  atualizadoEm: Date
}
```

### Tarefa
```typescript
{
  id: string,
  usuarioID: string,
  titulo: string,
  descricao?: string,
  status: "PENDENTE" | "EM_ANDAMENTO" | "CONCLUIDA",
  prioridade: "BAIXA" | "MEDIA" | "ALTA",
  categoria?: string,
  tags?: string[],
  deadline?: Date,
  completadaEm?: Date,
  criadoEm: Date,
  atualizadoEm: Date
}
```

---

## Códigos de Status HTTP

- **200 OK**: Requisição bem-sucedida
- **201 Created**: Recurso criado com sucesso
- **202 Accepted**: Requisição aceita e processada
- **204 No Content**: Requisição bem-sucedida sem conteúdo de retorno
- **400 Bad Request**: Dados inválidos ou ausentes
- **401 Unauthorized**: Autenticação necessária ou falhou
- **404 Not Found**: Recurso não encontrado
- **409 Conflict**: Conflito com estado atual (ex: email duplicado)
- **500 Internal Server Error**: Erro interno do servidor

---

## Notas

- Todas as datas seguem o formato ISO 8601
- O token JWT expira em 7 dias
- Senhas são criptografadas com bcrypt antes de serem armazenadas
- Cada usuário só pode acessar suas próprias tarefas
