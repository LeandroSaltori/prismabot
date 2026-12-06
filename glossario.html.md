Primeiros passos

# Glossário

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Superadmin · Admin · Atendente
* Atualizado em 04/12/2026

Os termos abaixo aparecem em toda a central de ajuda e no site do Prismabot. Cada um tem o seu endereço próprio na página (ex.: `ajuda.zdg.com.br/glossario#coexistencia`), para você mandar o link de um termo só.

Nota

**Regras e valores da Meta mudam com frequência.** Os termos de WhatsApp e Meta seguem a documentação oficial da Meta na data desta página. Para preços e categorias de mensagem, vale sempre o artigo [Cobranças da Meta (API Oficial do WhatsApp)](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/cobrancas-da-meta-api-oficial-do-whatsapp) e o site da Meta.

## WhatsApp e Meta

[Seção intitulada “WhatsApp e Meta”](#whatsapp-e-meta)

### API Oficial (WABA)

[Seção intitulada “API Oficial (WABA)”](#api-oficial-waba)

A conexão do WhatsApp autorizada e operada pela própria Meta, também chamada de WhatsApp Business Platform. Para usá-la, o número fica numa **WABA** (WhatsApp Business Account), a conta comercial do WhatsApp, ligada ao Gerenciador de Negócios da empresa. Veja [Como conectar o WhatsApp Oficial](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia).

### Gerenciador de Negócios

[Seção intitulada “Gerenciador de Negócios”](#gerenciador-de-negocios)

A conta da Meta que reúne a empresa, as contas WABA, as páginas do Facebook, os perfis do Instagram e a forma de pagamento (também chamado de Business Manager, BM ou portfólio empresarial). É nele que a Meta cobra as mensagens enviadas pela API Oficial.

### Tech Provider

[Seção intitulada “Tech Provider”](#tech-provider)

Empresa aprovada pela Meta para conectar os números dos seus clientes à API Oficial pelo próprio app. A Prisma Telecom, que desenvolve o Prismabot, é Tech Provider: por isso o Prismabot conecta o WhatsApp, o Instagram e o Messenger pelo app da Prisma Telecom, sem você precisar criar e aprovar um app na Meta.

### BSP

[Seção intitulada “BSP”](#bsp)

Business Solution Provider: parceiro da Meta que fornece acesso à API Oficial do WhatsApp para outras empresas (ex.: 360dialog e Gupshup). O Prismabot também aceita números conectados por um BSP.

### Cadastro incorporado (Embedded Signup)

[Seção intitulada “Cadastro incorporado (Embedded Signup)”](#cadastro-incorporado-embedded-signup)

O fluxo em que você conecta o número à API Oficial fazendo login na sua conta da Meta, dentro do próprio Prismabot, pelo app do Tech Provider. Também chamado de login incorporado ou conexão por OAuth.

### Coexistência

[Seção intitulada “Coexistência”](#coexistencia)

O modo em que o mesmo número funciona ao mesmo tempo no app WhatsApp Business do celular e na API Oficial (no Prismabot), sem desconectar do aparelho.

### Janela de 24 horas

[Seção intitulada “Janela de 24 horas”](#janela-de-24-horas)

O período que abre quando o cliente manda uma mensagem para a sua empresa e reinicia a cada nova mensagem dele. Dentro da janela, você responde com mensagem livre; fora dela, só com template aprovado. Desde 1º de outubro de 2026, a janela define **o que** pode ser enviado, não o que é gratuito: as respostas dentro dela também são cobradas pela Meta, depois da franquia.

### Template

[Seção intitulada “Template”](#template)

Mensagem pré-aprovada pela Meta (também chamada de HSM ou modelo de mensagem), usada para iniciar uma conversa ou falar com o cliente fora da janela de 24 horas. Tem três categorias, cada uma com preço próprio: **marketing**, **utilidade** e **autenticação**. Veja [Templates](/configuracao-administrador/configuracao/integracoes-meta/templates-integracoes-meta).

### Mensagem de serviço

[Seção intitulada “Mensagem de serviço”](#mensagem-de-servico)

Mensagem livre (que não é template) enviada pelo atendente ou pelo bot dentro da janela de 24 horas. Cada número tem uma franquia de 1.000 mensagens de serviço por mês; da 1.001ª em diante, a Meta cobra a tarifa cheia.

### Janela gratuita de anúncios

[Seção intitulada “Janela gratuita de anúncios”](#janela-gratuita-de-anuncios)

Quando o cliente chega por um anúncio de Clique para o WhatsApp, pelo app de celular, e você responde dentro da janela de 24 horas, abre-se uma janela em que as mensagens são gratuitas, inclusive templates (com exceção da IA da própria Meta). A Meta chama essa janela de free entry point; segundo a página de preços dela, ela pode ficar aberta por até 7 dias.

### Opt-in

[Seção intitulada “Opt-in”](#opt-in)

O consentimento do contato para receber mensagens da sua empresa. Na API Oficial, só se envia template para quem deu opt-in.

### Qualidade do número (quality rating)

[Seção intitulada “Qualidade do número (quality rating)”](#qualidade-do-numero-quality-rating)

A classificação que a Meta dá a cada número (verde, amarelo ou vermelho), com base em como os contatos reagem às mensagens, como bloqueios e denúncias. Qualidade baixa pode reduzir o limite de mensagens e levar a restrições no número.

### Limite de mensagens (messaging limits)

[Seção intitulada “Limite de mensagens (messaging limits)”](#limite-de-mensagens-messaging-limits)

Quantos contatos diferentes a empresa pode procurar com template num período de 24 horas. A Meta define o limite em faixas, que sobem conforme o uso e a qualidade do número.

### Score do App Tech Provider

[Seção intitulada “Score do App Tech Provider”](#score-do-app-tech-provider)

A avaliação da saúde e da reputação dos números conectados pelo app da Prisma Telecom, acompanhada no Painel do Licenciado. Veja [Score do App Tech Provider](/configuracao-superadmin/tenants-e-licenca/gerenciar-licenca-z-pro/score-do-app-tech-provider).

## Plataforma e licença

[Seção intitulada “Plataforma e licença”](#plataforma-e-licenca)

### gerenciado em nuvem (on-premise)

[Seção intitulada “gerenciado em nuvem (on-premise)”](#gerenciado em nuvem-on-premise)

O sistema roda no servidor do licenciado, não na nuvem do fornecedor. O Prismabot é gerenciado em nuvem: o sistema, o banco de dados e as conversas ficam na nuvem.

### servidor em nuvem

[Seção intitulada “servidor em nuvem”](#servidor em nuvem)

Servidor virtual contratado num provedor de hospedagem, onde o Prismabot é instalado. Veja os [Pré-requisitos de instalação e utilização](/diretrizes-e-politicas/pre-requisitos-de-instalacao-e-utilizacao).

### Licença

[Seção intitulada “Licença”](#licenca)

O direito de uso do Prismabot numa instalação, com validade anual. Ativa o sistema no domínio liberado para ela e dá acesso às atualizações e ao suporte enquanto estiver ativa.

### Painel do Licenciado

[Seção intitulada “Painel do Licenciado”](#painel-do-licenciado)

O painel em `painel.zdg.com.br` onde o dono da licença acompanha a licença, as instalações, os domínios, os canais e o score, e faz a renovação. Veja [Painel do Licenciado](/configuracao-superadmin/tenants-e-licenca/gerenciar-licenca-z-pro/painel-do-licenciado).

### Tenant

[Seção intitulada “Tenant”](#tenant)

Uma conta isolada dentro da instalação, com contatos, conversas, usuários, filas e canais próprios. Uma empresa não vê os dados da outra. Para quem revende, cada cliente é um tenant. Veja [Gestão de Tenants](/configuracao-superadmin/tenants-e-licenca/gestao-de-tenants-clientes).

### Multi-tenant

[Seção intitulada “Multi-tenant”](#multi-tenant)

Várias contas isoladas (tenants) na mesma instalação. No plano cliente final, você cria quantos tenants precisar; no Uso Próprio, a instalação tem um.

### Superadmin

[Seção intitulada “Superadmin”](#superadmin)

O perfil do dono da instalação. No painel Superadmin ficam a licença, a marca, os tenants, os planos e a manutenção da plataforma. Veja [Perfil de Acesso: Visão Geral](/primeiro-acesso/perfil-de-acesso-visao-geral).

### plataforma de atendimento

[Seção intitulada “plataforma de atendimento”](#plataforma de atendimento)

O sistema com a sua marca (nome, logo, cores e domínio) no lugar da marca Prismabot. Veja [Customizar (plataforma de atendimento)](/configuracao-superadmin/configuracoes/customizar-plataforma de atendimento).

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Dúvidas Frequentes→](/duvidas-frequentes)
* [Principais dúvidas administrativas→](/primeiro-acesso/principais-duvidas-administrativas)
* [Perfil de Acesso: Visão Geral→](/primeiro-acesso/perfil-de-acesso-visao-geral)
* [Primeiro Acesso ao Sistema→](/primeiro-acesso/primeiro-acesso-ao-sistema)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()