# Infrastructure

| Information | Value |
|-------------|-------|
| **Document** | Infrastructure |
| **Version** | 1.0 |
| **Reading Time** | ~4 minutes |
| **Previous Document** | [08 - Testing & CI](08-testing.md) |
| **Next Document** | [10 - Roadmap](10-roadmap.md) |

---

> Nomes de servidores, endereços, credenciais e topologia detalhada não são publicados.

# Stack

| Camada | Tecnologia |
|--------|------------|
| Borda | Cloudflare DNS + Cloudflare Tunnel |
| Proxy | Nginx |
| Aplicação | Django + Gunicorn |
| Banco de dados | PostgreSQL 17 |
| Workers | Processo separado para a sincronização com o Google Agenda |
| Containers | Docker e Docker Compose (desenvolvimento e staging) |
| Sistema | Linux |

# Environments

| Ambiente | Uso |
|----------|-----|
| Desenvolvimento | Docker Compose com PostgreSQL local, mesmo motor de produção |
| CI local | PostgreSQL efêmero por shard |
| Staging | Stack em containers com Nginx, Gunicorn e PostgreSQL |
| Produção | `donoon.com.br` e `<empresa>.donoon.com.br` |

# Operations

- **Backups:** dump diário do PostgreSQL, criptografado, com checksum conferido e cópia fora do servidor.
- **Recuperação:** exercitada em um incidente real (nov/2026), quando o provedor do banco gerenciado recusou conexões por limite de cota: o serviço voltou em cerca de 1h16 a partir do backup mais recente, com a integridade conferida antes da restauração e a perda de dados levantada e documentada.
- **Rotinas periódicas:** expiração de reservas Pix e reconciliação de pagamentos.
- **Runbooks:** procedimentos documentados para pagamentos em produção, Google Agenda e credenciais do túnel.
- **Migrations:** verificadas na CI (`makemigrations --check`) e aplicadas a partir de um banco vazio no smoke test.

---

# Next Document

➡ **Continue para:** [10 - Roadmap](10-roadmap.md)
