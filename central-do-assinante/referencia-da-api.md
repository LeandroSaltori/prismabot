Referência da API

# Referência da API

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Desenvolvedor
* Atualizado em 03/07/2026

Com a API externa do Prismabot, o seu sistema envia mensagens, cria contatos, abre e atualiza tickets, consulta relatórios e muito mais, direto na sua instalação.

## Como funciona

[Seção intitulada “Como funciona”](#como-funciona)

* **Endereço:** cada instalação tem o próprio backend. Use o domínio dele, por exemplo `https://api.seudominio.com.br`.
* **Autenticação:** envie o token da API do tenant no cabeçalho `Authorization: Bearer <token>`. As rotas de Tenant API usam o token de super admin.
* **apiId:** quase todas as rotas levam no caminho o ID da API externa cadastrada no Prismabot. Veja como cadastrar em [API](/configuracao-administrador/configuracao/api).
* **Testar:** cada endpoint tem o botão **Experimentar**. A chamada vai direto do seu navegador para o seu servidor, e o token não passa pela central.

## Endpoints por assunto

[Seção intitulada “Endpoints por assunto”](#endpoints-por-assunto)

* [Agendamentos e Lembretes10 endpoints](/central-do-assinante/referencia-da-api/agendamentos-e-lembretes)
* [Campanhas15 endpoints](/central-do-assinante/referencia-da-api/campanhas)
* [Canais e Sessões7 endpoints](/central-do-assinante/referencia-da-api/canais-e-sessoes)
* [Contatos12 endpoints](/central-do-assinante/referencia-da-api/contatos)
* [CRM - Pipeline10 endpoints](/central-do-assinante/referencia-da-api/crm-pipeline)
* [Dashboard10 endpoints](/central-do-assinante/referencia-da-api/dashboard)
* [Envio em Lote8 endpoints](/central-do-assinante/referencia-da-api/envio-em-lote)
* [Envio por Ticket1 endpoint](/central-do-assinante/referencia-da-api/envio-por-ticket)
* [Galeria3 endpoints](/central-do-assinante/referencia-da-api/galeria)
* [Grupos WhatsApp16 endpoints](/central-do-assinante/referencia-da-api/grupos-whats-app)
* [Interativo Instagram5 endpoints](/central-do-assinante/referencia-da-api/interativo-instagram)
* [Interativo Messenger9 endpoints](/central-do-assinante/referencia-da-api/interativo-messenger)
* [Interativo Waba2 endpoints](/central-do-assinante/referencia-da-api/interativo-waba)
* [Kanban / Tags / Motivos / Filas14 endpoints](/central-do-assinante/referencia-da-api/kanban-tags-motivos-filas)
* [Listagens8 endpoints](/central-do-assinante/referencia-da-api/listagens)
* [Listagens Utilitárias3 endpoints](/central-do-assinante/referencia-da-api/listagens-utilitarias)
* [Logs de Chamadas4 endpoints](/central-do-assinante/referencia-da-api/logs-de-chamadas)
* [Mensagens6 endpoints](/central-do-assinante/referencia-da-api/mensagens)
* [Mensagens Avançadas3 endpoints](/central-do-assinante/referencia-da-api/mensagens-avancadas)
* [Mensagens em Grupo2 endpoints](/central-do-assinante/referencia-da-api/mensagens-em-grupo)
* [Oportunidades3 endpoints](/central-do-assinante/referencia-da-api/oportunidades)
* [Templates WABA3 endpoints](/central-do-assinante/referencia-da-api/templates-waba)
* [Tenant API7 endpoints](/central-do-assinante/referencia-da-api/tenant-api)
* [Tickets17 endpoints](/central-do-assinante/referencia-da-api/tickets)
* [Tickets - Extras8 endpoints](/central-do-assinante/referencia-da-api/tickets-extras)
* [To-Do List5 endpoints](/central-do-assinante/referencia-da-api/to-do-list)
* [Usuários4 endpoints](/central-do-assinante/referencia-da-api/usuarios)

Esquemas de autenticação e parâmetros comuns ficam em [Modelos](/central-do-assinante/referencia-da-api/models).

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

## Experimentar

✕

A chamada vai direto do seu navegador para o seu servidor. O token não passa pela central.

Domínio do backendToken da APICorpo (JSON)

A chamada é real: criar, alterar ou enviar mensagem acontece de verdade na sua instalação.

EnviarCopiar cURL

![]()