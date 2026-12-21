# Nova Farma — Gestão Financeira + App de Catálogo para Farmácia

> **Nota:** este repositório é uma **vitrine** do projeto. O código de produção é privado porque atende a um cliente real e faz parte de um produto comercial. Aqui estão o problema, a solução, a arquitetura e as decisões técnicas — sem código, credenciais ou dados do cliente.

Sistema desenvolvido para uma farmácia real, composto por dois produtos integrados:

1. **Sistema web de gestão financeira multi-tenant** — controle de contas a pagar e receber, conciliação, fluxo de caixa e relatórios gerenciais.
2. **Aplicativo mobile de catálogo/e-commerce** — o cliente consulta produtos, monta o pedido no app e fecha a venda pelo **WhatsApp** (sem pagamento dentro do app), do jeito que o comércio local já trabalha.

## Telas do sistema financeiro

> **Dados fictícios:** todas as telas abaixo foram capturadas em ambiente de demonstração, com dados de seed criados apenas para ilustrar o sistema (lançamentos marcados como `[SEED]`). Nenhum valor, nome ou informação real da farmácia ou de clientes aparece nas imagens.

### Dashboard financeiro

Visão do período com contas a pagar, vencidos, próximos vencimentos, fluxo de caixa do dia, evolução, gastos por categoria e calendário de vencimentos.

![Dashboard do sistema financeiro com dados fictícios de demonstração](docs/screenshots/dashboard-financeiro.svg)

### Novo lançamento com leitura de código de barras

O lançamento de contas começa pela leitura ou colagem do código de barras do boleto, que preenche valor e vencimento automaticamente, sem digitação manual.

![Tela de novo lançamento com leitura de código de barras e dados fictícios de demonstração](docs/screenshots/novo-lancamento-codigo-barras.svg)

### Lançamentos recorrentes

Contratos e despesas fixas mensais viram regras de recorrência: cada uma gera o lançamento pendente automaticamente no início do mês, com alerta de contrato próximo do vencimento e de reajuste.

![Tela de lançamentos recorrentes com dados fictícios de demonstração](docs/screenshots/lancamentos-recorrentes.svg)

### Registros de boletos

Histórico de lançamentos com busca, filtros por status e categoria, indicadores de ticket médio e média diária, e exportação em PDF.

![Tela de registros de boletos com dados fictícios de demonstração](docs/screenshots/registros-boletos.svg)

### Salários e funcionários

Módulo de folha por funcionário e filial: salário líquido, consolidado mensal, saldo a pagar e status de pagamento por competência, com total consolidado da rede — mostrando que o sistema cobre a operação completa, não só contas a pagar.

![Tela de salários por funcionário e filial com dados fictícios de demonstração](docs/screenshots/salarios-funcionarios.svg)

> As telas do aplicativo mobile serão adicionadas depois, após uma rodada de melhorias no app.


## O problema

Pequenas farmácias costumam controlar o financeiro em planilhas e fechar vendas pelo WhatsApp de forma manual: o cliente manda mensagem, o atendente confere preço e estoque um a um, e o lançamento financeiro é feito depois, na mão. Isso gera retrabalho, erro de preço, conta vencida esquecida e nenhuma visão clara do fluxo de caixa.

## A solução

- **Financeiro centralizado e automatizado:** lançamentos recorrentes gerados por rotinas agendadas (cron jobs), alertas de contas vencidas e leitura de **código de barras** e **Pix Copia e Cola** para lançar contas a pagar/receber sem digitação manual.
- **Catálogo que alimenta o WhatsApp:** o app sincroniza estoque, preços e pedidos com o sistema central via **APIs REST**; o cliente monta o pedido com preço atualizado e a conversa no WhatsApp já começa com o pedido pronto.
- **Multi-tenant desde o início:** a arquitetura foi desenhada para atender mais de uma loja no mesmo sistema, com isolamento de dados por tenant — pensando em virar produto, não só um sistema sob encomenda.


## Funcionalidades

### Sistema de gestão financeira (web, SPA)
- Contas a pagar e a receber, com categorias e fornecedores
- Lançamentos recorrentes automáticos (cron) e controle de vencidos
- Conciliação financeira e auditoria de caixa
- Fluxo de caixa, DRE gerencial e dashboard
- Leitura de código de barras e Pix Copia e Cola para lançamento de contas
- Módulos de apoio: salários/RH, assinaturas, orçamentos e exportação de dados (incl. integração com Power BI)
- Notificações push (FCM) e rotinas de conformidade com a LGPD (exclusão de dados)
- Autenticação e controle de acesso por usuário/tenant

### Aplicativo mobile (catálogo/e-commerce)
- Consulta de produtos em tempo real, com busca e categorias
- Montagem do pedido no app, com preços sincronizados
- Fechamento da venda pelo WhatsApp, sem pagamento dentro do app
- Integração via APIs REST para sincronizar estoque, precificação e pedidos
- Build Android/iOS a partir da mesma base de código (Capacitor)

## Arquitetura

```mermaid
flowchart LR
    subgraph Cliente
        APP[App mobile<br/>React + Capacitor]
        WEB[Painel web<br/>SPA]
    end
    subgraph Servidor
        API[APIs REST em PHP]
        CRON[Cron jobs<br/>recorrências, vencidos, notificações]
        DB[(Banco relacional<br/>MySQL/PostgreSQL)]
    end
    WA[WhatsApp da loja]
    APP -->|estoque, preços, pedidos| API
    WEB --> API
    API --> DB
    CRON --> DB
    APP -.->|pedido montado| WA
```

- **Back-end:** PHP com APIs REST organizadas por módulo de domínio (financeiro, catálogo, pedidos, autenticação, notificações…), banco de dados relacional e rotinas agendadas para o trabalho repetitivo (gerar recorrências, marcar vencidos, enviar notificações).
- **Front-end web:** SPA consumindo as mesmas APIs.
- **Mobile:** React + Vite empacotado com Capacitor para Android/iOS, reaproveitando a base web.
- **Qualidade:** testes automatizados, incluindo testes de ponta a ponta (E2E com Playwright), e CI no GitHub Actions.

## Stack

| Camada | Tecnologias |
|---|---|
| Back-end | PHP, APIs REST, cron jobs |
| Front-end | JavaScript/TypeScript, React, Vite (SPA) |
| Mobile | Capacitor (Android/iOS), Firebase (notificações) |
| Banco de dados | MySQL / PostgreSQL, SQL |
| Ferramentas | Git/GitHub, GitHub Actions (CI), Docker, Playwright (E2E), Power BI |

## Decisões técnicas

- **Venda fechada no WhatsApp, sem pagamento no app.** Em vez de competir com o hábito do cliente e do lojista, o app resolve a parte chata (catálogo, preço e estoque atualizados, pedido organizado) e deixa o fechamento onde ele já acontece — sem taxa de gateway para a loja.
- **Multi-tenant desde o primeiro dia.** Mesmo nascendo para uma farmácia, o sistema separa os dados por tenant para poder atender outras lojas sem reescrever a base.
- **Automação do financeiro repetitivo.** Recorrências, vencimentos e notificações rodam por cron jobs; o humano só confere e decide.
- **Leitura em vez de digitação.** Código de barras e Pix Copia e Cola viram lançamento financeiro, reduzindo erro manual.
- **Uma base, três telas.** Painel web e app mobile consomem as mesmas APIs REST, então regra de negócio mora num lugar só.

## O que aprendi

- Projetar para um cliente real é diferente de projeto de faculdade: o sistema precisa aguentar a rotina da loja, com dado errado, conta vencida e usuário com pressa.
- Modelagem relacional e SQL bem feitos (integridade, transações, rotinas agendadas) valem mais que framework da moda em sistema financeiro.
- Produto bom para pequeno comércio é o que se encaixa no fluxo que já existe (WhatsApp), não o que exige mudar o comportamento de todo mundo.
- Segurança e privacidade precisam entrar cedo: credenciais fora do código, controle de acesso por tenant e rotinas de LGPD.

## Sobre o autor

**João Ricardo Machado Filho** — estudante de Ciência da Computação na UFCAT (6º semestre concluído, conclusão prevista para 2028), com foco em back-end/full-stack, arquitetura de sistemas e bancos de dados relacionais. Busco estágio remoto ou híbrido em Catalão (GO).

- GitHub: https://github.com/JoaoRicMF
- LinkedIn: https://www.linkedin.com/in/jo%C3%A3o-ricardo-machado-filho-ba8a97347/
