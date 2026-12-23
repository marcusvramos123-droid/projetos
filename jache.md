# Jaché

Controle de encomendas para a portaria de um condomínio de casas. O porteiro registra o pacote, o morador recebe o aviso no celular e retira com um código de uso único. O síndico acompanha tudo.

Desenhado para o Condomínio Parque Morumbi, em Parnamirim. A versão de demonstração está pronta.

<p>
<img src="img/ja-painel.webp" width="230" alt="Painel da portaria, com as encomendas aguardando retirada">
<img src="img/ja-morador.webp" width="230" alt="Tela do morador, com o código da encomenda">
<img src="img/ja-portaria.webp" width="230" alt="Portaria conferindo o código de retirada">
</p>

## Como funciona

```mermaid
sequenceDiagram
  participant P as Portaria
  participant S as Jaché
  participant M as Morador
  P->>S: Registra o pacote e a prateleira
  S->>M: Avisa no celular
  M->>S: Gera o código de retirada
  M->>P: Mostra o código
  P->>S: Confere e dá baixa
```

- **Código de seis dígitos**, de uso único e com validade de 15 minutos.
- **Várias encomendas** retiradas de uma vez.
- **Rastreio** cadastrado pelo morador: o sistema reconhece o pacote quando ele chega.
- **Entrada** com Face ID ou conta Google.

## Por dentro

- Servidor em Node.js com Fastify e banco PostgreSQL.
- WebAuthn para o login com a biometria do aparelho.
- Web Push para os avisos.
- Docker para subir o ambiente.
- 284 testes automatizados, todos passando.

[Voltar para os projetos](README.md)
