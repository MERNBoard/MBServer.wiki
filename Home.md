# MBServer Wiki

Bem-vindo à documentação do **MBServer** - Backend da aplicação MERNBoard.


## Sobre o Projeto

MBServer é a API REST do MERNBoard, um sistema de gerenciamento de tarefas construído com a stack MERN (MongoDB, Express, React, Node.js).

## Tecnologias

- **Node.js** + **TypeScript**
- **Express** - Framework web
- **MongoDB** + **Mongoose** - Banco de dados
- **JWT** - Autenticação
- **Zod** - Validação de schemas
- **Bcrypt** - Criptografia de senhas

## 📚 Documentação

- **[Documentação da API](./API)** - Referência completa de todas as rotas

## Configuração

### Pré-requisitos
- Node.js 18+
- MongoDB 4.4+ (rodando localmente para DEV/TEST)

### Instalação

```bash
# Instalar dependências
yarn install

# Iniciar MongoDB localmente (necessário para DEV/TEST)
mongod
# Ou com Docker: docker run -d -p 27017:27017 --name mongodb mongo:latest

# Configurar variáveis de ambiente
cp .env.example .env

# Executar em desenvolvimento
yarn dev

# Build para produção
yarn build

# Iniciar em produção
yarn start
```

### Variáveis de Ambiente

```env
NODE_ENV=DEVELOPMENT
PORT=3000
MONGO_CONNECTION_STRING=mongodb://localhost:27017/mbserver
JWT_ACCESS_SECRET=seu_secret_aqui
BCRYPT_SALT_ROUNDS=10
```

**Nota:** Em modo PRODUCTION, a variável `MONGO_CONNECTION_STRING` é obrigatória e deve apontar para seu cluster MongoDB.

## 🛠️ Scripts Disponíveis

- `yarn dev` - Inicia servidor em modo desenvolvimento (tsx watch)
- `yarn build` - Compila o projeto para produção (tsup com minificação)
- `yarn start` - Inicia servidor em produção (requer build)
- `yarn lint` - Verifica código com Biome
- `yarn format` - Formata código com Biome
- `yarn typecheck` - Verifica tipos TypeScript

## 📁 Estrutura do Projeto

```
src/
├── config/          # Configurações (DB, env)
├── controllers/     # Controladores das rotas
├── middlewares/     # Middlewares (autenticação)
├── models/          # Modelos do MongoDB
├── schemas/         # Schemas de validação (Zod)
├── services/        # Lógica de negócio
├── types/           # Tipos e interfaces TypeScript
└── server.ts        # Ponto de entrada
```

## 🔐 Autenticação

A API utiliza JWT (JSON Web Tokens) para autenticação. Tokens são válidos por 7 dias.

## Recursos

### Autenticação
- Login de usuários
- Registro de novos usuários

### Tarefas
- Criar tarefas
- Listar tarefas do usuário
- Atualizar tarefas
- Deletar tarefas

## Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## Licença

Este projeto está sob a licença MIT.

## Autor

**9erikSantos6**
- GitHub: [@9erikSantos6](https://github.com/9erikSantos6)
- Email: 9xerix6@gmail.com
