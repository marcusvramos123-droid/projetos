# MD Transportes

Sistema de uma transportadora de Manaus. São quatro partes no mesmo banco de dados, em tempo real: o site, o aplicativo do cliente, o do dono e o da equipe.

[Abrir o site](https://bright-klepon-70c3d3.netlify.app)

<p>
<img src="img/md-gestao.webp" width="31%" alt="Aplicativo do dono, com os pedidos que precisam de atenção">
<img src="img/md-equipe.webp" width="31%" alt="Aplicativo da equipe, com a tarefa do motorista">
<img src="img/md-rastreio.webp" width="31%" alt="Página de acompanhamento que o cliente recebe">
</p>

## O problema

A empresa precisava receber pedidos, responder com preço, mandar a tarefa para o motorista e guardar o comprovante da entrega sem depender de papel e de conversa espalhada.

## O caminho de um pedido

```mermaid
flowchart LR
  A[Cliente pede a cotação] --> B[Sistema sugere o preço]
  B --> C[Dono confirma]
  C --> D[Equipe recebe a tarefa]
  D --> E[Leitura da nota e foto do canhoto]
  E --> F[Cliente acompanha pelo link]
```

- **Cotação** em três etapas, com preço sugerido e aprovação do dono antes de chegar ao cliente.
- **Aviso no celular** do dono quando entra um pedido, mesmo com o aplicativo fechado.
- **Entrega** com leitura do código de barras da nota e foto do canhoto assinado.
- **Ponto da equipe** com selfie, horário e localização.

## Por dentro

- Aplicativos instaláveis (PWA) em JavaScript, sem passar por loja.
- Firebase para login e banco, com regras de acesso que decidem o que cada perfil lê e grava.
- Funções na Netlify para o que não pode rodar no celular, como cadastrar a equipe e enviar os avisos.
- Testes de permissão, de integração e de tela em ambiente local com dados fictícios.
- 35 ataques simulados contra o sistema, 35 bloqueados.

## Meu papel

Trabalho autônomo: conversei com o dono, defini o que entrava, desenvolvi com apoio de IA, testei e publiquei.

[Voltar para os projetos](README.md)
