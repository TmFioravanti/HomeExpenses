# HomeExpenses

Aplicação full stack para controlar os gastos de uma residência: cadastra pessoas, registra receitas e despesas e calcula o saldo de cada morador e o total da casa.

Projeto criado a partir de um desafio técnico.

**Stack:** C# · ASP.NET Core 8 · Entity Framework Core · SQLite · React · TypeScript · Vite

## Funcionalidades

- Cadastro, listagem e exclusão de pessoas
- Registro e listagem de receitas e despesas
- Resumo com receitas, despesas e saldo por pessoa e no total
- Documentação da API com Swagger

## Regras de negócio

- Menores de 18 anos só podem registrar despesas.
- Uma transação só é aceita para uma pessoa que existe.
- Excluir uma pessoa também exclui as transações dela.
- O valor da transação deve ser maior que zero.

## Como executar

Pré-requisitos: [.NET SDK 8](https://dotnet.microsoft.com/download) e [Node.js](https://nodejs.org/) 22.12 ou superior.

```bash
git clone https://github.com/TmFioravanti/HomeExpenses.git
cd HomeExpenses
```

**API** (primeiro terminal)

```bash
cd HomeExpenses.Api
dotnet run --launch-profile http
```

A API abre em `http://localhost:5184` e o Swagger em `http://localhost:5184/swagger`. O banco SQLite é criado na primeira execução.

**Interface** (segundo terminal)

```bash
cd home-expenses-web
npm install
npm run dev
```

Acesse `http://localhost:5173`. Para usar outro endereço de API, defina a variável `VITE_API_URL`.

## Endpoints

| Método | Rota | O que faz |
|---|---|---|
| GET | `/api/people` | Lista as pessoas |
| POST | `/api/people` | Cadastra uma pessoa |
| DELETE | `/api/people/{id}` | Exclui a pessoa e suas transações |
| GET | `/api/transactions` | Lista as transações |
| POST | `/api/transactions` | Registra uma transação |
| GET | `/api/summary` | Retorna os totais por pessoa e gerais |

Exemplo de `POST /api/transactions`:

```json
{
  "description": "Conta de luz",
  "amount": 180.50,
  "type": "Expense",
  "personId": 1
}
```

## Decisões técnicas

- **Regras nos serviços:** os controllers só recebem a requisição e devolvem a resposta.
- **DTOs separados das entidades:** o formato da API não depende do modelo do banco.
- **`decimal` para dinheiro:** evita os erros de arredondamento de `double` e `float`.
- **Exclusão em cascata no banco:** nenhuma transação fica sem dono.
- **SQLite:** o projeto roda sem instalar um servidor de banco.

## Próximos passos

- [ ] Testes automatizados das regras de negócio
- [ ] Migrations do EF Core no lugar de `EnsureCreated`
- [ ] Integração contínua com GitHub Actions
- [ ] Publicação de uma demonstração online

## Autor

Thiago Maia · [LinkedIn](https://www.linkedin.com/in/tmfioravanti/) · [GitHub](https://github.com/TmFioravanti)
