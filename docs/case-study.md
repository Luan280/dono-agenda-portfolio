# Case Study — Dono Agenda

> Estudo de caso técnico em uma página. Detalhes em cada documento de [docs/](.). Sem código-fonte, credenciais, dados de clientes ou detalhes sensíveis de infraestrutura. Informações validadas contra o repositório privado em nov/2026.

![Página pública da Dono Agenda](images/landing-donoon.jpg)

## Contexto
A Dono Agenda ([donoon.com.br](https://donoon.com.br)) é a plataforma SaaS de agendamentos da Donoon, que desenvolvo desde agosto de 2025. Atende profissionais autônomos e empresas que trabalham com horário marcado (barbearias, salões, estúdios, clínicas).

## Problema
Pequenos negócios agendam por WhatsApp e planilha: conflito de horário, falta de histórico, cliente que não aparece e pagamento antecipado difícil de controlar.

## Solução
Cada empresa ganha uma página pública de agendamento em subdomínio próprio e um painel para gerenciar equipe, serviços, agenda, clientes e recebimentos.

## Tecnologias
Python · Django 5.2 · Django REST Framework · PostgreSQL 17 · Docker / Compose · Nginx · Gunicorn · Cloudflare Tunnel · pytest · Mercado Pago · Google Calendar API

## Arquitetura
Monólito modular em Django ([02](02-architecture.md)), com multi-tenancy em banco compartilhado ([04](04-multi-tenancy.md)):
- **Isolamento de dados:** o tenant é resolvido no servidor (subdomínio nas páginas públicas; empresa ativa validada contra o vínculo do usuário no painel). IDs vindos do cliente nunca definem a empresa.
- **Autenticação e autorização:** papéis owner, manager e collaborator verificados no backend; troca de empresa por POST, com 404 para empresa sem vínculo.
- **Motor de agendamentos:** um único motor de disponibilidade usado por página pública, checkout e painel ([03](03-business-rules.md)).
- **Pagamentos:** Mercado Pago com OAuth + PKCE por profissional, Pix, webhooks assinados, idempotência e reconciliação ([05](05-payments.md)).
- **Google Agenda:** projeção unidirecional por outbox transacional com retries ([06](06-integrations.md)).

## Decisões técnicas
| Decisão | Motivo |
|---|---|
| Banco compartilhado com filtro obrigatório por tenant | Um schema para manter, custo baixo por cliente; o risco foi mitigado com regras centralizadas e testes de contrato |
| Valor do pagamento sempre recalculado no servidor | O navegador não é fonte de verdade para dinheiro |
| Reserva local `pending` persistida **antes** de chamar o provedor | Resposta desconhecida (timeout) não pode gerar cobrança órfã |
| Pix vencido continua ocupando o horário até a conferência com o provedor | Falha do agendador nunca libera um horário que pode ter sido pago |
| Outbox para o Google Agenda | Nenhuma chamada HTTP dentro da transação do agendamento |

## Desafios encontrados
- **Respostas ambíguas de provedores externos** (timeout depois da cobrança): resolvidas com reserva prévia, marcação para revisão e reconciliação idempotente.
- **Concorrência**: dois workers disputando a mesma tarefa de sincronização; tratado com `select_for_update(skip_locked=True)` e lease.
- **Webhooks não validáveis** (formato antigo de notificação do provedor): recusados e documentados, em vez de aceitos sem assinatura.
- **Indisponibilidade do banco gerenciado** (nov/2026): o provedor bloqueou conexões por limite de cota; o serviço foi restabelecido a partir do backup mais recente, com integridade conferida por checksum, em cerca de 1h16.

## Estratégias de segurança
CSRF em toda mutação, escape contra XSS, rate limit persistente em login e endpoints públicos, HMAC + janela de tempo nos webhooks, tokens OAuth criptografados em repouso, auditoria de ações administrativas e auditorias defensivas internas ([07](07-security.md)). Nenhuma dessas medidas é garantia absoluta; os achados das auditorias são tratados como tarefas com teste de regressão.

## Estratégias de testes
pytest + pytest-django com PostgreSQL real; contratos obrigatórios de isolamento, permissões e CSRF; testes de concorrência; E2E em Chromium, Firefox e WebKit. Gate de merge: CI local com 4 shards e verificação de que nenhum teste ficou fora da execução ([08](08-testing.md)).

## Resultados comprováveis
| Resultado | Evidência |
|---|---|
| 187 arquivos de teste automatizado | Branch `staging`, nov/2026 |
| Fluxo Pix validado de ponta a ponta com pagamento real aprovado | Registro de validação em produção (pagamentos hoje desligados por chave) |
| Integração com Google Agenda validada contra a API real (OAuth, criação, atualização, cancelamento, replay recusado) | Relatório de validação real |
| Motor de disponibilidade consolidado sem regressão | 30 cenários comparados com referência gravada |
| Recuperação de banco a partir de backup em incidente real | Runbook e registro do incidente |

## Status honesto
Implementado no código ≠ ativo em produção. Pagamentos estão **desligados** em produção; cartão aguarda homologação; recebimento por conta de cada profissional e Agenda V2 aguardam homologação ([10](10-roadmap.md)).

## Aprendizados
- Em multi-tenancy, "lembrar de filtrar" não é estratégia: a regra precisa estar num lugar só e ser testada.
- Integrações de pagamento são, antes de tudo, tratamento de falhas.
- Separar "implementado", "validado" e "ativo" evita prometer o que ainda não está pronto.
- Backup só vale se a restauração for exercitada.

## Imagens públicas
- Landing: [donoon.com.br](https://donoon.com.br) (captura acima)
- Protótipo estático: [luan280.github.io/dono-agenda-portfolio](https://luan280.github.io/dono-agenda-portfolio/)
