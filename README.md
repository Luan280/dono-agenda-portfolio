[![Live Prototype](https://img.shields.io/badge/Live%20Prototype-GitHub%20Pages-128FEB?style=for-the-badge&logo=github)](https://luan280.github.io/dono-agenda-portfolio/)
<!-- ========================================================= -->
<!-- Dono Agenda Portfolio                                     -->
<!-- README v1.0                                                -->
<!-- ========================================================= -->

<div align="center">

# Dono Agenda — Portfolio

### Multi-tenant Scheduling Platform built with Django

> **A technical portfolio documenting the architecture, engineering decisions and evolution of a real-world SaaS project.**

<br>

<!-- TODO: Add custom banner -->

![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-enabled-2496ED?style=for-the-badge&logo=docker)

</div>

---

> 📄 **Estudo de caso em uma página (para recrutadores):** [docs/case-study.md](docs/case-study.md)

# About the Project

Este repositório é o estudo de caso técnico da **Dono Agenda** ([donoon.com.br](https://donoon.com.br)), uma plataforma SaaS de agendamentos desenvolvida para empresas que trabalham com horários marcados, como barbearias, salões de beleza, clínicas, estúdios e diversos prestadores de serviços.

Desde sua concepção, o sistema foi planejado para ser **multi-tenant**, permitindo que múltiplas empresas utilizem a mesma aplicação com isolamento lógico de dados através de subdomínios.

O projeto possui uma arquitetura modular baseada em Django, integração com serviços externos, pagamentos online, autenticação por perfis, testes automatizados, ambiente Docker e uma documentação técnica completa.

> **Este repositório NÃO contém o código-fonte do sistema.**

Seu objetivo é documentar toda a arquitetura do projeto, decisões técnicas, funcionalidades, infraestrutura, desafios enfrentados e a evolução do desenvolvimento, funcionando como documentação oficial e portfólio técnico.

---

# Project Goals

Este projeto foi criado com os seguintes objetivos:

- Desenvolver um SaaS moderno utilizando boas práticas de Engenharia de Software.
- Construir uma arquitetura escalável baseada em Multi-tenancy.
- Aplicar conceitos de arquitetura limpa e separação de responsabilidades.
- Integrar serviços reais de pagamento utilizando Mercado Pago.
- Demonstrar conhecimentos técnicos através de uma documentação profissional.
- Servir como estudo de caso para recrutadores, desenvolvedores e estudantes.

---

# Demonstration

Acesse a primeira versão visual do produto:

[View Live Prototype](https://luan280.github.io/dono-agenda-portfolio/) · Produto em produção: [donoon.com.br](https://donoon.com.br)

> O protótipo é estático e não executa autenticação, pagamentos ou operações reais.

---

# Key Features

| Feature | Status |
|----------|:------:|
| Multi-tenancy (Subdomains) | ✅ |
| Public Booking System | ✅ |
| Business Management | ✅ |
| Staff Management | ✅ |
| Collaborator Panel | ✅ |
| Appointment Scheduling | ✅ |
| Shopping Cart | ✅ |
| Online Payments (Pix validated end-to-end; card behind flag, pending sandbox homologation; payments currently switched off in production) | 🟡 |
| Mercado Pago OAuth | ✅ |
| Payment Policies | ✅ |
| Payment Webhooks | ✅ |
| Role-based Permissions | ✅ |
| REST API | ✅ |
| Google Calendar Sync | ✅ |
| SaaS Subscription Billing | ✅ |
| Docker Environment | ✅ |
| Automated Tests | ✅ |

---

# System Architecture

A arquitetura foi desenvolvida para ser modular, escalável e de fácil manutenção.

```text
                Internet
                     │
             Cloudflare DNS
                     │
          Cloudflare Tunnel
                     │
              Django Application
                     │
    ┌────────────────┼────────────────┐
    │                │                │
 REST API       Public Website      Panel
    │
    ├── Accounts
    ├── Business
    ├── Appointments
    ├── Collaborators
    ├── Payments
    └── Panel
```

📖 Arquitetura detalhada: [docs/02-architecture.md](docs/02-architecture.md)

---

# Technology Stack

## Backend

- Python
- Django
- Django REST Framework

## Frontend

- HTML
- CSS
- JavaScript

## Database

- PostgreSQL 17

## Infrastructure

- Docker
- Docker Compose
- Nginx
- Gunicorn
- Cloudflare Tunnel
- CI local como gate de merge (GitHub Actions versionado, execução suspensa)

## Integrations

- Mercado Pago (Pix, OAuth 2.0 + PKCE, webhooks)
- Google Calendar (OAuth 2.0)

## Testing

- pytest e pytest-django
- Testes unitários e de integração
- Testes E2E em Chromium, Firefox e WebKit

---

# Documentation

A documentação foi organizada para leitura progressiva.

| # | Document | Description |
|---|----------|-------------|
| 00 | [Product Blueprint](docs/00-product-blueprint.md) | Jornada do produto |
| 01 | [Overview](docs/01-overview.md) | Visão geral, perfis e módulos |
| 02 | [System Architecture](docs/02-architecture.md) | Monólito modular, apps e decisões |
| 03 | [Business Rules](docs/03-business-rules.md) | Agenda, disponibilidade e regras financeiras |
| 04 | [Multi-Tenancy & Access Control](docs/04-multi-tenancy.md) | Isolamento entre empresas e papéis |
| 05 | [Payment System](docs/05-payments.md) | Pix, idempotência, webhooks e OAuth + PKCE |
| 06 | [Integrations](docs/06-integrations.md) | Google Agenda com outbox transacional |
| 07 | [Security](docs/07-security.md) | Controles de segurança |
| 08 | [Testing & CI](docs/08-testing.md) | pytest, E2E e CI local com shards |
| 09 | [Infrastructure](docs/09-infrastructure.md) | Docker, Nginx, Gunicorn e Cloudflare |
| 10 | [Roadmap](docs/10-roadmap.md) | Estado atual e próximos passos |

---

# Development Highlights

Durante o desenvolvimento deste SaaS foram aplicados diversos conceitos de Engenharia de Software, incluindo:

- Arquitetura modular
- Multi-tenancy por subdomínio
- Controle de permissões por perfil
- Integração com APIs externas
- OAuth 2.0 + PKCE
- Webhooks
- Docker
- REST APIs
- Testes automatizados
- Documentação técnica
- Boas práticas de Git

---

# Project Roadmap

## Current

- ✅ Multi-tenancy
- ✅ Public Scheduling
- ✅ Payment Integration
- ✅ Docker Environment
- ✅ Cloudflare Integration
- ✅ Google Calendar Sync
- ✅ SaaS Subscription Billing

## Next Steps

- WhatsApp via API
- Lista de espera
- Relatórios financeiros
- Unidades (empresa com mais de um endereço)

---

# Why this Repository Exists

Este repositório representa minha principal jornada de aprendizado e evolução como desenvolvedor Back-end.

Mais do que apresentar funcionalidades implementadas, seu objetivo é documentar as decisões de arquitetura, os desafios encontrados e as soluções adotadas durante o desenvolvimento de um SaaS real.

Acredito que um bom software não é definido apenas pelo seu código, mas também pela qualidade da documentação, pela clareza das decisões técnicas e pela capacidade de comunicar sua arquitetura.

---

# About the Developer

## Luan Ferreira Lima

Software Engineering Student

Backend Developer focused on Python & Django

GitHub:
> https://github.com/Luan280

LinkedIn:
> https://linkedin.com/in/luan-lima280

---

<div align="center">

### ⭐ If you enjoyed this project, consider giving it a star.

**Thank you for visiting this portfolio!**

</div>
