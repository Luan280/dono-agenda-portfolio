# Testing & CI

| Information | Value |
|-------------|-------|
| **Document** | Testing & CI |
| **Version** | 1.0 |
| **Reading Time** | ~6 minutes |
| **Previous Document** | [07 - Security](07-security.md) |
| **Next Document** | [09 - Infrastructure](09-infrastructure.md) |

---

# Testing Stack

| Ferramenta | Uso |
|------------|-----|
| pytest + pytest-django | Testes unitários, de integração e de contrato da API |
| PostgreSQL real | Testes de concorrência e de transação rodam no mesmo banco de produção, não em SQLite |
| Testes E2E | Fluxos de interface validados em Chromium, Firefox e WebKit |
| CI local (`scripts/local_ci.sh`) | Gate oficial de merge desde nov/2026: build, checks, auditoria de dependências, varredura de segredos, smoke em PostgreSQL e suíte completa em 4 shards |
| GitHub Actions | Workflow equivalente versionado no repositório; **execução suspensa** desde nov/2026 por bloqueio de cobrança da conta |

# What Is Tested

- **Contratos obrigatórios:** permissões por papel, CSRF e isolamento entre empresas.
- **Pagamentos:** idempotência, webhooks (assinatura válida, inválida e fora da janela de tempo), expiração e reconciliação.
- **Assinatura do SaaS:** checkout, webhooks de Pix e cartão, entrega de eventos.
- **Concorrência:** conexões PostgreSQL independentes simulam dois workers disputando a mesma tarefa, enfileiramento simultâneo e recuperação de lease vencido.
- **Disponibilidade:** o motor de agenda é comparado com uma referência gravada (30 cenários).
- **Google Agenda:** OAuth, retries e falhas de transporte simuladas.

# CI Pipeline

> **Situação atual (nov/2026):** o GitHub Actions da conta está com a execução bloqueada por cobrança — os jobs não chegam a iniciar. Desde então, o **gate oficial de merge é uma CI local** que reproduz os mesmos estágios, executada antes de cada integração. O workflow do GitHub continua versionado para voltar a ser o gate quando a conta for regularizada.

```mermaid
flowchart LR
    PR[Pull request] --> Q[quick<br/>build, manage.py check,<br/>makemigrations --check]
    PR --> I[integrity<br/>diff, sintaxe, lint crítico]
    PR --> A[audit<br/>pip-audit]
    PR --> S[secrets<br/>gitleaks]
    PR --> SM[smoke<br/>migrate do zero em PostgreSQL]
    PR --> SH[suíte completa<br/>4 shards com PostgreSQL próprio]
    SH --> TC[verify<br/>união dos shards = coleta completa]
```

- A suíte completa é dividida em **4 shards**, cada um com seu próprio PostgreSQL.
- A etapa final só aprova se todos os estágios passarem **e** a união dos testes executados for exatamente igual à coleta completa do pytest — nenhum teste pode "sumir" da execução.
- Verificação que depende de rede indisponível fica **BLOCKED**, nunca PASS; um gate obrigatório bloqueado reprova o merge.

# Development Practice

- Cada mudança entra por **pull request**, com descrição e evidência de testes.
- Durante o desenvolvimento, roda-se o menor conjunto de testes relacionado à tarefa; a suíte completa roda na CI local antes do merge.
- Mudanças de comportamento atualizam a documentação técnica correspondente no mesmo PR.

---

# Next Document

➡ **Continue para:** [09 - Infrastructure](09-infrastructure.md)
