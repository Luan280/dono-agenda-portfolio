# Integrations

| Information | Value |
|-------------|-------|
| **Document** | Integrations |
| **Version** | 1.0 |
| **Reading Time** | ~6 minutes |
| **Previous Document** | [05 - Payment System](05-payments.md) |
| **Next Document** | [07 - Security](07-security.md) |

---

# Overview

| Integração | Finalidade | Situação |
|------------|------------|----------|
| Mercado Pago | Pagamento do agendamento e assinatura do SaaS | Implementada, com ativação controlada por feature flag ([05](05-payments.md)) |
| Google Agenda | Projeção dos agendamentos na agenda do profissional | Implementada e validada contra a API real do Google |
| E-mail transacional | Verificação de e-mail, recuperação de senha por código (OTP) e notificações | Implementada |
| WhatsApp (manual) | Link de mensagem preparado após a confirmação | Implementada (V1) |
| WhatsApp (API) | Envio automático | Planejada |

# Google Agenda

A sincronização é **unidirecional**: a Dono Agenda é a fonte de verdade e alterações feitas no Google não mudam agendamentos.

```mermaid
flowchart LR
    A[Appointment] --> L[CalendarEventLink]
    L --> O[CalendarSyncOutbox]
    O --> P[CalendarSyncProcessor<br/>worker]
    P --> G[Google Calendar API]
```

## Transactional Outbox

- A intenção de sincronizar é gravada **na mesma transação** que cria ou altera o agendamento.
- **Nenhuma chamada HTTP acontece dentro dessa transação.** Se o Google estiver fora do ar, o agendamento é salvo normalmente.
- Um worker separado processa a fila com `select_for_update(skip_locked=True)`, lease de cinco minutos e exclusão mútua por evento.
- Cada intenção tem uma revisão; revisões atrasadas viram no-op.
- Retry com backoff exponencial e jitter, até seis tentativas.

## Error Handling

| Situação | Tratamento |
|----------|------------|
| Falha de rede, 429 e 5xx | Retry com backoff |
| Resposta incompleta após criar o evento | Reconciliação pelo ID determinístico do evento |
| Primeiro 401 | Renova o access token e tenta uma vez |
| Token revogado (`invalid_grant`) | Marca a conexão para reconectar e apaga a credencial inválida |
| Evento apagado no Google | Recriado com o mesmo ID na próxima alteração |

## Real Validation

Antes da ativação, o fluxo foi validado contra a API real do Google: primeira conexão e refresh offline, callback repetido (replay recusado), reconexão reaproveitando o calendário, criação, atualização e cancelamento de eventos, horários limite no fuso `America/Sao_Paulo` e falhas de transporte simuladas.

## Privacy

O OAuth pede apenas escopos de agenda e a integração cria um calendário dedicado, em vez de escrever no calendário pessoal do profissional. O refresh token é armazenado criptografado. Dados do cliente no evento seguem uma política de privacidade definida no código.

---

# Next Document

➡ **Continue para:** [07 - Security](07-security.md)
