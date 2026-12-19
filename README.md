# Capta

O Capta é um CRM para equipes de captação de alunos. Construí o sistema para reunir contatos, inscrições, tarefas e histórico de atendimento em um painel em português, com usuários e registros separados por organização.

Este repositório é só a vitrine do projeto. O código fonte fica em repositório privado.

## Como funciona

Uma pessoa preenche um formulário de interesse e entra no funil de uma campanha. A partir daí, um consultor acompanha a negociação, registra cada contato e agenda as próximas tarefas. A equipe enxerga as mudanças de etapa e o histórico completo do atendimento.

## O que o sistema faz

- Contatos e negociações em lista ou quadro, com funil configurável.
- Tarefas atribuídas a consultores, com registro do resultado de cada contato.
- Campanhas, formulários públicos, campos personalizados e segmentos.
- Automações com condições, prazos e ações.
- Perfis de administrador, marketing e consultor, com permissões por papel.
- Exportações e trilha de auditoria das alterações.

## Integrações

- Google Analytics 4, com relatórios e sincronização por OAuth. Cada usuário conecta a própria conta.
- Meta Lead Ads, com captura de leads por webhook e reconciliação.
- Telefonia 3CX, com registro de chamadas conforme a configuração da central.
- WhatsApp via Convert, com importação de salas existentes.
- API de entrada para sistemas externos, com autenticação por token.
- Envio de e-mail via Postal, desativado por padrão até a configuração do remetente.

## Stack

Laravel 13, PHP 8.4, Filament 5, Livewire 4, MySQL 8.4 e Redis com Horizon para filas. A aplicação, o worker e o agendador rodam em serviços separados no Docker Compose. Testes com Pest, formatação com Pint e análise estática com PHPStan.

## Prints

Os prints ficam na pasta screenshots. Eles usam dados fictícios de demonstração.

- Painel inicial: screenshots/painel.png
- Quadro de negociações: screenshots/quadro.png
- Detalhe da negociação: screenshots/negociacao.png
- Formulário público: screenshots/formulario.png
- Automações: screenshots/automacoes.png
- Relatórios do Google Analytics: screenshots/analytics.png

## Licença

Todos os direitos reservados. Veja o arquivo LICENSE.

## English

Capta is a CRM for student recruitment teams. It brings contacts, applications, tasks and service history into one panel, with users and records separated by organization. This repository is a showcase only. The source code is private.

Built with Laravel 13, PHP 8.4, Filament 5, Livewire 4, MySQL 8.4 and Redis with Horizon. Integrations include Google Analytics 4 through OAuth, Meta Lead Ads, 3CX telephony, WhatsApp through Convert and an inbound API for external systems.
