# Landing Page

| Information | Value |
|-------------|-------|
| Module | Landing Page |
| Version | 1.0 |
| Status | Visual prototype |
| Technology | HTML5 and CSS3 |
| Backend | None |
| Published with | GitHub Pages |

## Purpose

Apresentar a proposta de valor do SaaS de agendamentos e demonstrar sua experiência visual sem expor o código-fonte privado.

## Target Audience

Empreendedores, profissionais autônomos e empresas de serviços que trabalham com horários marcados.

## Main Sections

Header, Hero, destaques, problema e solução, templates, onboarding, recursos, demonstração, planos, ajuda, FAQ, CTA final e footer.

## User Actions

O visitante pode navegar entre seções, abrir as perguntas frequentes e explorar representações visuais do painel e do agendamento. Ações de login, cadastro e contratação são placeholders e não executam operações.

## Authentication States

O estado visual principal é o de visitante anônimo, com as ações “Entrar” e “Começar agora”. Estados autenticados pertencem ao produto real e não são simulados neste protótipo.

## Responsive Behavior

No desktop, o hero apresenta texto e mockups em duas colunas. Em tablets, as seções principais são empilhadas e a navegação migra para um menu nativo com `details`. No mobile, o painel demonstrativo é ocultado e o card de agendamento é preservado em uma coluna.

## Accessibility

A página usa HTML semântico, `lang="pt-BR"`, skip link, landmarks, hierarquia de headings, foco visível, navegação por teclado, `details`/`summary` e preferência por movimento reduzido.

## Prototype Limitations

Esta é a V1 visual estática. O produto real usa Django, mas este repositório não inclui backend, autenticação, banco de dados, pagamentos, integrações ou formulários funcionais. Todos os nomes, valores e dados são fictícios ou demonstrativos.

## Related Diagrams

- [User Flow](./diagrams/user-flow.md)
- [Component Tree](./diagrams/component-tree.md)
- [Navigation Flow](./diagrams/navigation-flow.md)
- [Responsive Layout](./diagrams/responsive-layout.md)

## Next Steps

- Definir as rotas estáticas de login, cadastro, termos e privacidade.
- Registrar screenshots da V1.
- Validar a publicação em GitHub Pages em uma etapa separada.
