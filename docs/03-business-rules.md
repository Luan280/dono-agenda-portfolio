# Business Rules

| Information | Value |
|-------------|-------|
| **Document** | Business Rules |
| **Version** | 1.0 |
| **Reading Time** | ~6 minutes |
| **Previous Document** | [02 - System Architecture](02-architecture.md) |
| **Next Document** | [04 - Multi-Tenancy & Access Control](04-multi-tenancy.md) |

---

# Scheduling Model

```mermaid
flowchart LR
    Cart[AppointmentCart<br/>temporário] --> Appt[Appointment]
    Appt --> Item1[AppointmentItem]
    Appt --> Item2[AppointmentItem]
```

- O carrinho é temporário; o agendamento confirmado pode conter vários serviços.
- Os serviços de um agendamento são executados em sequência, por um único profissional.
- Duração total e preço total são a soma dos itens.
- **Ao confirmar, preço e duração são congelados.** Alterar o catálogo depois não muda atendimentos já marcados.
- Por padrão, não são permitidos conflitos de horário.

# Availability

A disponibilidade de cada profissional é calculada por um **motor único**, usado pela página pública, pelo checkout, pelo painel e pela revalidação de pagamento. Isso evita que duas telas calculem horários diferentes para a mesma data.

A base é a **disponibilidade semanal**, com exceções por data. Ordem de precedência, da mais forte para a mais fraca:

1. bloqueios (dia inteiro, período ou semana) fecham a data;
2. horários específicos da data, quando substituem a rotina semanal;
3. rotina semanal do profissional.

A consolidação do motor foi validada contra uma referência gravada com o motor anterior (30 cenários), garantindo que a refatoração não mudou o resultado esperado.

# Services

- Serviços têm variações, preço e duração próprios.
- Combos agrupam serviços.
- Cada serviço indica quais profissionais podem atendê-lo.

# Financial Rules

- O financeiro usa o **valor efetivamente pago**, não o preço de tabela.
- O agendamento pode exigir sinal ou pagamento integral, conforme a política da empresa.
- Detalhes em [05 - Payment System](05-payments.md).

# Plans

O produto tem planos (Gratuito, Básico e Completo) com limites modelados no código, como quantidade de profissionais. A cobrança da assinatura é feita pelo app `billing`, separado do pagamento do agendamento.

---

# Next Document

➡ **Continue para:** [04 - Multi-Tenancy & Access Control](04-multi-tenancy.md)
