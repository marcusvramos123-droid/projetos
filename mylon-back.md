# mylon-back

Servidor de um assistente pessoal, feito para várias contas usarem o mesmo sistema sem uma enxergar os dados da outra. É meu projeto de estudo em backend.

<img src="img/mylon.webp" width="720" alt="Painel do projeto, com 48 testes aprovados e 27 endpoints">

## A decisão principal

O isolamento não depende de lembrar um filtro em cada consulta. Ele fica no próprio PostgreSQL, com segurança por linha (RLS): o banco só devolve o que pertence à conta que está pedindo.

```mermaid
flowchart LR
  A[Aplicativo] -->|token| B[Fastify]
  B -->|identifica a conta| C[(PostgreSQL com RLS)]
  C -->|só as linhas da conta| B
```

## Segurança

- **Sessão:** se um token já usado reaparece, todas as sessões daquela família são encerradas.
- **Rastro:** toda ação negada fica registrada em um histórico que não pode ser alterado.

## Por dentro

- Fastify, Drizzle, PostgreSQL 16 e WebSocket.
- 27 endpoints.
- 48 testes aprovados contra um PostgreSQL de verdade, sem banco simulado.

[Voltar para os projetos](README.md)
