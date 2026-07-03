# 📦 API Orders — Delivery API

Uma API RESTful simples para gerenciamento de pedidos de entrega, construída com **Node.js**, **TypeScript** e **Express**.

---

## 🚀 Tecnologias

- [Node.js](https://nodejs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Express](https://expressjs.com/)
- [Jest](https://jestjs.io/) — testes unitários
- [ts-node-dev](https://github.com/wclr/ts-node-dev) — hot reload em desenvolvimento

---

## 📁 Estrutura do Projeto

```
src/
├── app.ts              # Configuração do Express (middlewares e rotas)
├── server.ts           # Ponto de entrada do servidor
├── controllers/
│   └── OrderController.ts
├── models/
│   └── Order.ts
├── routes/
│   └── orderRoutes.ts
└── services/
    └── OrderService.ts
```

---

## ⚙️ Instalação e Execução

```bash
# 1. Clone o repositório
git clone https://github.com/FelipeDevRec/API-Orders.git
cd API-Orders

# 2. Instale as dependências
npm install

# 3. Execute em modo de desenvolvimento (hot reload)
npm run dev

# 4. Build para produção
npm run build
npm start

# 5. Rodar os testes
npm test
```

A API estará disponível em: `http://localhost:3000`

---

## 📋 Modelo de Dados — Order

```typescript
interface Order {
  id: string;
  customerName: string;
  items: string[];
  total: number;
  status: 'PENDING' | 'PREPARING' | 'ON_THE_WAY' | 'DELIVERED';
  createdAt: Date;
}
```

---

## 🛣️ Rotas da API

Base URL: `/api/orders`

| Método | Endpoint            | Descrição                  |
|--------|---------------------|----------------------------|
| GET    | `/api/orders`       | Lista todos os pedidos     |
| GET    | `/api/orders/:id`   | Busca um pedido pelo ID    |
| POST   | `/api/orders`       | Cria um novo pedido        |

---

## 📡 Exemplos de Requisição

### GET `/api/orders` — Listar todos os pedidos

**cURL:**
```bash
curl -X GET http://localhost:3000/api/orders
```

**Resposta (200 OK):**
```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "customerName": "Felipe Alves",
    "items": ["Pizza Margherita", "Coca-Cola 2L"],
    "total": 49.90,
    "status": "PENDING",
    "createdAt": "2024-07-03T14:00:00.000Z"
  },
  {
    "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "customerName": "Marjury Andrade",
    "items": ["Hamburguer Artesanal", "Batata Frita"],
    "total": 35.50,
    "status": "DELIVERED",
    "createdAt": "2024-07-03T12:30:00.000Z"
  }
]
```

---

### GET `/api/orders/:id` — Buscar pedido por ID

**cURL:**
```bash
curl -X GET http://localhost:3000/api/orders/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Resposta (200 OK):**
```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "customerName": "Felipe Alves",
  "items": ["Pizza Margherita", "Coca-Cola 2L"],
  "total": 49.90,
  "status": "PENDING",
  "createdAt": "2024-07-03T14:00:00.000Z"
}
```

**Resposta (404 Not Found):**
```json
{
  "message": "Order not found"
}
```

---

### POST `/api/orders` — Criar novo pedido

**cURL:**
```bash
curl -X POST http://localhost:3000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerName": "Felipe Alves",
    "items": ["Pizza Margherita", "Coca-Cola 2L"],
    "total": 49.90
  }'
```

**Body (JSON):**
```json
{
  "customerName": "Felipe Alves",
  "items": ["Pizza Margherita", "Coca-Cola 2L"],
  "total": 49.90
}
```

| Campo          | Tipo       | Obrigatório | Descrição                        |
|----------------|------------|-------------|----------------------------------|
| `customerName` | `string`   | ✅ Sim      | Nome do cliente                  |
| `items`        | `string[]` | ✅ Sim      | Lista de itens do pedido         |
| `total`        | `number`   | ✅ Sim      | Valor total do pedido            |

**Resposta (201 Created):**
```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "customerName": "Felipe Alves",
  "items": ["Pizza Margherita", "Coca-Cola 2L"],
  "total": 49.90,
  "status": "PENDING",
  "createdAt": "2024-07-03T15:00:00.000Z"
}
```

**Resposta (400 Bad Request) — campos faltando:**
```json
{
  "message": "Missing required fields"
}
```

---

## 🧪 Testes

```bash
npm test
```

Os testes unitários cobrem o `OrderController` com mocks do `OrderService`.

---

## 📄 Licença

Este projeto está sob a licença ISC.
