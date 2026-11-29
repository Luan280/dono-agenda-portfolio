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
| GitHub Actions | Pipeline de CI a cada pull request |

# What Is Tested

- **Contratos obrigatórios:** permissões por papel, CSRF e isolamento entre empresas.
- **Pagamentos:** idempotência, webhooks (assinatura válida, inválida e fora da janela de tempo), expiração e reconciliação.
- **Assinatura do SaaS:** checkout, webhooks de Pix e cartão, entrega de eventos.
- **Concorrência:** conexões PostgreSQL independentes simulam dois workers disputando a mesma tarefa, enfileiramento simultâneo e recuperação de lease vencido.
- **Disponibilidade:** o motor de agenda é comparado com uma referência gravada (30 cenários).
- **Google Agenda:** OAuth, retries e falhas de transporte simuladas.

# CI Pipeline

```mermaid
flowchart LR
    PR[Pull request] --> QC[quick-checks<br/>build, manage.py check,<br/>migrations, testes do diff]
    PR --> DA[dependency-audit<br/>pip-audit]
    PR --> SM[postgres smoke<br/>migrate do zero]
    PR --> SH[suíte completa<br/>4 shards paralelos]
    SH --> TC[tests-complete<br/>gate de merge]
```

- A suíte completa é dividida em **4 jobs paralelos**, cada um com seu próprio PostgreSQL.
- O job `tests-complete` só aprova o merge se todos os shards passarem **e** a união dos testes executados for exatamente igual à coleta completa do pytest. Isso impede que um teste "suma" da execução sem ninguém perceber.
- Um push novo no PR cancela a execução anterior.
- Uma CI local equivalente, com varredura de segredos e verificação de integridade, é usada como gate antes da integração.

# Development Practice

- Cada mudança entra por **pull request**, com descrição e evidência de testes.
- Durante o desenvolvimento, roda-se o menor conjunto de testes relacionado à tarefa; a suíte completa roda na CI.
- Mudanças de comportamento atualizam a documentação técnica correspondente no mesmo PR.

---

# Next Document

➡ **Continue para:** [09 - Infrastructure](09-infrastructure.md)
