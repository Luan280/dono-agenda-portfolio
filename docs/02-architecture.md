# System Architecture

| Information | Value |
|-------------|-------|
| **Document** | System Architecture |
| **Version** | 1.0 |
| **Reading Time** | ~8 minutes |
| **Previous Document** | [01 - Overview](01-overview.md) |
| **Next Document** | [03 - Business Rules](03-business-rules.md) |

---

# Architectural Style

A Dono Agenda é um **monólito modular em Django**. Cada área do produto é uma app Django com responsabilidade própria, e todas compartilham o mesmo banco PostgreSQL e o mesmo processo de deploy.

A decisão de não começar com microsserviços foi consciente: para um produto em fase de crescimento, um monólito bem dividido entrega mais rápido, é mais simples de testar e de operar, e mantém a possibilidade de extrair serviços no futuro, se houver necessidade técnica real.

# Principles

1. Simplicidade antes de complexidade.
2. Clareza antes de abstrações excessivas.
3. **Backend como fonte de verdade**: regras críticas (preço, disponibilidade, permissões, pagamento) são decididas no servidor.
4. Frontend sem regras críticas; esconder um botão é apresentação, não segurança.
5. Não duplicar regras de negócio, componentes ou CSS.
6. Refatorações pequenas, seguras e justificadas.

# Modules

| App | Responsabilidade |
|-----|------------------|
| `accounts` | Usuários, autenticação e conta do cliente final |
| `business` | Empresas (tenants), perfil, endereço e configurações |
| `collaborators` | Equipe, papéis e vínculo do profissional com a empresa |
| `services` | Serviços, variações, preços, durações e combos |
| `appointments` | Disponibilidade, carrinho e agendamentos |
| `payments` | Pagamento do agendamento pelo cliente final (Mercado Pago) |
| `billing` | Assinatura do SaaS cobrada da empresa (planos, faturas) |
| `calendar_sync` | Sincronização unidirecional com o Google Agenda |
| `communications` / `notifications` | E-mails transacionais e mensagens |
| `api` | Endpoints REST (Django REST Framework) por público: staff, cliente e público |
| `panel` | Painel administrativo da empresa |
| `frontend` | Site institucional e página pública de cada empresa |
| `root_console` | Administração interna da plataforma |
| `core` | Utilitários compartilhados |

# Request Flow

```mermaid
flowchart TD
    U[Usuário] --> CF[Cloudflare DNS + Tunnel]
    CF --> NG[Nginx]
    NG --> GU[Gunicorn]
    GU --> DJ[Django]
    DJ --> MW[Middleware de tenant e de staff]
    MW --> PUB[Site público da empresa]
    MW --> API[API REST - DRF]
    MW --> PANEL[Painel da empresa]
    DJ --> DB[(PostgreSQL 17)]
    DJ --> MP[Mercado Pago]
    W[Worker calendar_sync] --> DB
    W --> GC[Google Agenda]
```

# API Organization

A API REST é separada por público, cada grupo com suas próprias permissões:

| Grupo | Quem usa | Exemplos |
|-------|----------|----------|
| Público | Visitante da página da empresa | serviços, horários disponíveis, carrinho, checkout |
| Cliente | Cliente final autenticado | histórico, cancelamento e remarcação |
| Staff | Owner, manager e colaborador | agenda, clientes, serviços, equipe, financeiro, integrações |

As permissões da API usam o contexto já resolvido pelo middleware (empresa ativa e vínculo do usuário), sem uma segunda resolução independente que possa divergir.

# Key Design Decisions

| Decisão | Motivo |
|---------|--------|
| Monólito modular | Velocidade de entrega e operação simples em um time pequeno |
| Multi-tenancy em banco compartilhado | Custo baixo por cliente e manutenção de um único schema; isolamento garantido por filtros obrigatórios ([04](04-multi-tenancy.md)) |
| Outbox para integrações externas | Nenhuma chamada HTTP dentro da transação do agendamento ([06](06-integrations.md)) |
| Preço e duração congelados no agendamento | Mudanças futuras no catálogo não alteram atendimentos já confirmados ([03](03-business-rules.md)) |
| PostgreSQL também nos testes | Concorrência e locks testados no mesmo banco de produção ([08](08-testing.md)) |

---

# Next Document

➡ **Continue para:** [03 - Business Rules](03-business-rules.md)
