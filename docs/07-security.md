# Security

| Information | Value |
|-------------|-------|
| **Document** | Security |
| **Version** | 1.0 |
| **Reading Time** | ~5 minutes |
| **Previous Document** | [06 - Integrations](06-integrations.md) |
| **Next Document** | [08 - Testing & CI](08-testing.md) |

---

> Este documento descreve práticas e controles. Detalhes de infraestrutura, configurações e resultados de auditoria não são publicados.

# Controls

| Área | Controle |
|------|----------|
| Isolamento entre empresas | Tenant resolvido no servidor; IDs do cliente nunca definem a empresa ([04](04-multi-tenancy.md)) |
| Autorização | Permissões verificadas no backend por papel (owner, manager, collaborator) |
| CSRF | Ações que alteram estado exigem POST com token CSRF, inclusive logout |
| XSS | Conteúdo gerado por usuário é escapado no servidor e no DOM |
| Abuso de endpoints | Rate limit persistente (vale entre workers) por IP, empresa e identidade em login, códigos de acesso e consultas públicas |
| Pagamentos | Webhooks com HMAC e janela de tempo; idempotência; valor sempre calculado no backend ([05](05-payments.md)) |
| Credenciais de terceiros | Tokens OAuth criptografados em repouso; segredos apenas em variáveis de ambiente |
| Ambientes | Separação entre credenciais de teste e de produção do Mercado Pago |
| Auditoria | Ações administrativas sensíveis geram eventos de auditoria com dados sanitizados |
| Dados pessoais | Logs sem tokens, assinaturas ou dados sensíveis |

# Secure Development

- **Dependências:** `pip-audit` é etapa obrigatória da CI local antes de cada merge.
- **Segredos:** varredura com gitleaks na árvore e nos commits, como etapa obrigatória da CI local antes do merge.
- **Revisões de segurança:** o projeto passa por auditorias defensivas internas; os achados são tratados como tarefas com evidência no código e testes de regressão.
- **Arquivos `.env` e credenciais nunca são versionados.**

---

# Next Document

➡ **Continue para:** [08 - Testing & CI](08-testing.md)
