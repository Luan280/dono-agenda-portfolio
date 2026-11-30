# Payment System

| Information | Value |
|-------------|-------|
| **Document** | Payment System |
| **Version** | 1.0 |
| **Reading Time** | ~8 minutes |
| **Previous Document** | [04 - Multi-Tenancy & Access Control](04-multi-tenancy.md) |
| **Next Document** | [06 - Integrations](06-integrations.md) |

---

# Two Financial Contexts

O sistema cobra em dois sentidos diferentes, e eles não se misturam:

| | Cliente → Empresa | Empresa → Plataforma |
|---|---|---|
| O que é | Pagamento do agendamento (sinal ou valor integral) | Mensalidade do plano SaaS |
| App | `payments` | `billing` |
| Conta Mercado Pago | Do profissional, conectada por OAuth | Da plataforma |
| Meios | Pix (validado ponta a ponta com pagamento real) · cartão (implementado atrás de chave, aguardando homologação no sandbox) | Pix e cartão |
| Webhook | Próprio, com segredo próprio | Próprio, com segredo próprio |

O único código compartilhado é o cliente HTTP do Mercado Pago e a validação de assinatura dos webhooks.

Os pagamentos ficam atrás de feature flags: com elas desligadas, o agendamento é confirmado sem cobrança e nenhuma chamada ao Mercado Pago é feita.

> **Status real (nov/2026):** o fluxo Pix foi exercitado de ponta a ponta em produção, em aparelho real, com pagamento aprovado. Hoje a operação em produção roda com **pagamentos desligados** por chave de configuração; a reativação exige revisão operacional e os testes E2E documentados. O **cartão** usa o mesmo motor do Pix e está implementado atrás de chave própria, **sem homologação no sandbox** ainda.

# Checkout Flow (Pix)

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as Backend
    participant DB as PostgreSQL
    participant MP as Mercado Pago
    C->>API: Confirma carrinho e escolhe Pix
    API->>API: Revalida horário e calcula valor (backend é a fonte do valor)
    API->>DB: Cria Payment "pending" (reserva o horário)
    API->>MP: Cria pagamento com chave de idempotência
    MP-->>API: QR Code Pix
    API-->>C: Exibe QR Code
    MP-->>API: Webhook assinado (pagamento aprovado)
    API->>API: Valida HMAC e janela de tempo
    API->>DB: Atualiza Payment e confirma agendamento
```

# Reliability Decisions

**Reserva persistida antes da chamada ao provedor.** O pagamento local nasce como `pending` antes de chamar o Mercado Pago. Se o provedor recusa (4xx), a reserva é descartada. Se a resposta é desconhecida (timeout, 5xx), a reserva fica marcada para revisão, porque o pagamento pode ter sido criado do outro lado.

**Idempotência.** A chave enviada pelo cliente é única dentro de cada agendamento. Repetir a mesma chave com os mesmos dados devolve a transação existente; reutilizá-la com valor, método ou provedor diferentes é rejeitado. A chave enviada ao gateway combina agendamento e chave do cliente, evitando colisão entre empresas.

**Webhooks assinados.** Cada notificação tem a assinatura HMAC validada e precisa estar dentro de uma janela de tempo, o que impede o reenvio de notificações antigas (replay). Recusas são registradas com o motivo, sem gravar assinatura, identificadores ou segredos no log.

**Expiração segura do Pix.** Um Pix vencido e ainda pendente **continua ocupando o horário** até a rotina de expiração consultar o provedor e confirmar o cancelamento. Falha ou atraso da rotina nunca libera um horário que pode ter sido pago.

**Reconciliação.** Uma rotina periódica revisa pagamentos pendentes, parciais e recentes, com lease por pagamento e HTTP fora da transação do banco. Execuções repetidas são idempotentes. Divergências de identidade financeira (valor, moeda, conta, referência) são marcadas para revisão manual, sem retry infinito.

# Mercado Pago OAuth (PKCE)

Cada profissional conecta a própria conta Mercado Pago:

1. O backend deriva empresa, profissional e recebedor da sessão; IDs enviados pelo navegador não escolhem nada.
2. O fluxo usa `state` e PKCE (`code_challenge` S256).
3. O callback é consumido uma única vez e revalida usuário, empresa, ambiente e prazo.
4. A identidade da conta é confirmada pelo `user_id` retornado pelo Mercado Pago, nunca por nome ou e-mail.
5. Access e refresh tokens são **criptografados antes de persistir**.
6. Uma conta nova fica como candidata; só o owner promove a conta que efetivamente recebe.

# SaaS Billing

O app `billing` implementa a assinatura mensal dos planos, com checkout por cartão e Pix, faturas e cancelamento. Ele não gera registros no financeiro da empresa.

---

# Next Document

➡ **Continue para:** [06 - Integrations](06-integrations.md)
