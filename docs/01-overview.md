# Project Overview

| Information | Value |
|-------------|-------|
| **Document** | Project Overview |
| **Version** | 1.0 |
| **Reading Time** | ~10 minutes |
| **Difficulty** | 🟢 Beginner |
| **Prerequisites** | None |
| **Next Document** | [02 - System Architecture](02-architecture.md) |

---

# Overview

A **Dono Agenda** é uma plataforma **Software as a Service (SaaS)** desenvolvida para empresas que trabalham com atendimentos agendados.

O objetivo do sistema é centralizar todo o processo de gerenciamento de clientes, colaboradores, serviços, horários e pagamentos em uma única aplicação, oferecendo uma experiência simples para os clientes finais e ferramentas completas de gestão para os proprietários dos negócios.

Desde sua concepção, o projeto foi pensado para atender múltiplas empresas simultaneamente através de uma arquitetura **Multi-Tenant**, permitindo que cada negócio possua seu próprio ambiente, identidade e dados completamente isolados.

Além de automatizar o processo de agendamento, o sistema também integra pagamentos online, autenticação por diferentes perfis de usuário, gerenciamento financeiro e recursos administrativos que auxiliam no crescimento dos negócios.

---

# Why this Project Exists

Grande parte dos pequenos negócios ainda realiza seus agendamentos utilizando ferramentas como WhatsApp, ligações telefônicas ou planilhas.

Embora funcionem em um primeiro momento, essas soluções apresentam diversas limitações:

- dificuldade para controlar horários disponíveis;
- conflitos de agendamento;
- ausência de confirmação automática;
- falta de histórico dos clientes;
- dificuldade para gerenciar colaboradores;
- controle financeiro descentralizado;
- dependência de atendimento manual.

A Dono Agenda foi criada para resolver esses problemas através de uma plataforma moderna, escalável e preparada para atender empresas de diferentes segmentos.

---

# Project Goals

Os principais objetivos do projeto são:

- Automatizar o processo de agendamento.
- Centralizar informações do negócio.
- Reduzir conflitos de horários.
- Melhorar a experiência dos clientes.
- Facilitar a gestão dos colaboradores.
- Integrar pagamentos online.
- Permitir crescimento através de uma arquitetura escalável.
- Fornecer uma base sólida para futuras integrações.

---

# Target Audience

Embora tenha sido inicialmente desenvolvido para barbearias, o sistema foi projetado para atender diversos tipos de empresas baseadas em agendamento.

Exemplos:

- Barbearias
- Salões de beleza
- Clínicas
- Consultórios
- Estúdios
- Pet Shops
- Centros de estética
- Prestadores de serviços
- Personal Trainers
- Profissionais autônomos

A arquitetura foi construída para permitir que novos segmentos sejam atendidos sem alterações significativas na estrutura do sistema.

---

# User Roles

O sistema possui diferentes perfis de usuários, cada um com responsabilidades específicas.

## Owner

É o proprietário da empresa cadastrada na plataforma.

Possui acesso completo ao gerenciamento do negócio, incluindo configurações, colaboradores, serviços, pagamentos, relatórios e permissões.

---

## Manager

Usuário responsável pela administração operacional da empresa.

Possui permissões administrativas definidas pelo proprietário, podendo gerenciar colaboradores, serviços e agenda conforme sua autorização.

---

## Collaborator

Profissional responsável pela execução dos serviços.

Possui acesso apenas às informações necessárias para sua rotina de trabalho, como agenda, atendimentos e informações relacionadas aos seus próprios serviços.

---

## Client

Usuário final que realiza o agendamento.

Pode navegar pelos serviços disponíveis, escolher horários, efetuar pagamentos online quando necessário e acompanhar seus agendamentos.

---

# Core Modules

O sistema é dividido em módulos independentes, seguindo uma arquitetura modular baseada em aplicações Django.

| Module | Responsibility |
|----------|----------------|
| Accounts | Autenticação e gerenciamento de usuários |
| Business | Empresas, configurações e multi-tenancy |
| Collaborators | Gestão de colaboradores |
| Appointments | Agendamentos e disponibilidade |
| Payments | Integração financeira e Mercado Pago |
| Panel | Interface administrativa |
| Public Website | Agendamento público |

Essa divisão facilita a manutenção, escalabilidade e evolução do sistema.

---

# Main User Flow

O fluxo principal do sistema pode ser resumido da seguinte forma:

```text
Client
   │
   ▼
Choose Business
   │
   ▼
Choose Service
   │
   ▼
Choose Collaborator
   │
   ▼
Choose Date & Time
   │
   ▼
Shopping Cart
   │
   ▼
Payment (optional)
   │
   ▼
Appointment Confirmation
```

Esse fluxo será detalhado em documentos específicos ao longo desta documentação.

---

# Main Features

Entre as principais funcionalidades disponíveis atualmente estão:

- Multi-tenancy por subdomínio.
- Agendamento público online.
- Gerenciamento de empresas.
- Gestão de colaboradores.
- Cadastro de clientes.
- Controle de disponibilidade.
- Serviços e variações.
- Carrinho de agendamento.
- Pagamentos online.
- Integração com Mercado Pago.
- OAuth 2.0 + PKCE.
- Webhooks.
- Painel administrativo.
- Controle de permissões.
- Ambiente Docker para desenvolvimento.
- Testes automatizados.

---

# High-Level Architecture

A estrutura geral da aplicação pode ser representada da seguinte forma.

```text
                 Internet
                      │
                      ▼
              Cloudflare DNS
                      │
                      ▼
          Cloudflare Tunnel
                      │
                      ▼
             Django Application
                      │
        ┌─────────────┼─────────────┐
        │             │             │
    Public Site     REST API     Admin Panel
                      │
      ┌───────────────┼────────────────┐
      │               │                │
 Accounts        Business        Payments
 Collaborators   Appointments    Panel
```

Nos próximos documentos essa arquitetura será explorada em detalhes.

---

# Technology Overview

O projeto utiliza tecnologias modernas e consolidadas no mercado.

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
- Cloudflare Tunnel

## External Integrations

- Mercado Pago
- OAuth 2.0
- PKCE
- Webhooks

---

# Documentation Structure

Esta documentação foi organizada para apresentar o projeto de forma progressiva.

Cada documento aprofunda um aspecto específico da aplicação.

| # | Document |
|---|----------|
| 01 | [Overview](01-overview.md) |
| 02 | [System Architecture](02-architecture.md) |
| 03 | [Business Rules](03-business-rules.md) |
| 04 | [Multi-Tenancy & Access Control](04-multi-tenancy.md) |
| 05 | [Payment System](05-payments.md) |
| 06 | [Integrations](06-integrations.md) |
| 07 | [Security](07-security.md) |
| 08 | [Testing & CI](08-testing.md) |
| 09 | [Infrastructure](09-infrastructure.md) |
| 10 | [Roadmap](10-roadmap.md) |

Recomenda-se seguir essa sequência para uma melhor compreensão do sistema.

---

# Summary

A Dono Agenda é mais do que um sistema de agendamentos.

O projeto representa a construção de uma plataforma SaaS moderna, desenvolvida com foco em escalabilidade, organização, segurança e boas práticas de Engenharia de Software.

Ao longo desta documentação serão apresentados não apenas os recursos implementados, mas também as decisões arquiteturais, desafios técnicos e soluções adotadas durante o desenvolvimento de um produto real.

---

# Next Document

➡ **Continue para:** [02 - System Architecture](02-architecture.md)