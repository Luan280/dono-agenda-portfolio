# Multi-Tenancy & Access Control

| Information | Value |
|-------------|-------|
| **Document** | Multi-Tenancy & Access Control |
| **Version** | 1.0 |
| **Reading Time** | ~7 minutes |
| **Previous Document** | [03 - Business Rules](03-business-rules.md) |
| **Next Document** | [05 - Payment System](05-payments.md) |

---

# Strategy

Todas as empresas compartilham **o mesmo banco e o mesmo schema**. O isolamento é lógico: cada registro pertence a um `Business` (tenant), e toda consulta é filtrada por ele.

| Contexto | Como o tenant é identificado |
|----------|------------------------------|
| Página pública | Subdomínio: `<empresa>.donoon.com.br` |
| API pública | Host da requisição |
| Painel da empresa | Empresa ativa na sessão, validada contra o vínculo do usuário |

Nomes de subdomínio estruturais (`app`, `api`, `admin`, `www`, etc.) são reservados no código, para que nenhuma empresa ocupe um endereço da plataforma.

# Isolation Rules

```mermaid
flowchart TD
    R[Requisição ao painel] --> M{Middleware de staff}
    M -->|empresa ativa + vínculo ativo do usuário| OK[request.staff definido]
    M -->|ID inexistente, vínculo inativo ou de outro usuário| X[Sessão limpa e requisição negada]
    OK --> Q[Consultas filtradas por request.staff.business]
```

- **IDs vindos de URL, formulário ou JSON nunca definem o tenant.**
- Consultas privadas do painel sempre filtram pela empresa do vínculo validado.
- Na troca de empresa, o backend resolve o ID dentro dos vínculos acessíveis; tentativa com outra empresa retorna 404 e não altera a sessão.
- A sessão autenticada nunca substitui a empresa resolvida pela requisição pública.

# Roles

| Ação | Owner | Manager | Collaborator |
|------|:-----:|:-------:|:------------:|
| Alterar perfil e endereço da empresa | ✅ | ✅ | — |
| Gerenciar serviços e operação | ✅ | ✅ | Só recursos próprios |
| Criar colaboradores | ✅ | ✅ (dentro do limite do plano) | — |
| Atribuir papel de manager | ✅ | — | — |
| Alterar plano e assinatura | ✅ | — | — |
| Financeiro próprio | ✅ | ✅ | ✅ |

Um owner pode ter várias empresas independentes e escolhe qual administrar antes de entrar no painel. Todas as verificações são feitas no backend.

# Client Identity

O cliente de uma empresa (`Client`) pertence àquela empresa. A identidade autenticável do cliente final (`ClientAccount`) é global, o que permite ao cliente acompanhar seus agendamentos sem misturar os cadastros de empresas diferentes.

# Platform Administration

A administração interna da plataforma fica em uma área própria, restrita a superusuários. Ações sensíveis exigem POST com CSRF, passam por serviços transacionais e geram registro de auditoria.

---

# Next Document

➡ **Continue para:** [05 - Payment System](05-payments.md)
