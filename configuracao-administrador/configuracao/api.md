Começar com a API

# API - Configurações

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Admin · Desenvolvedor
* Atualizado em 20/08/2026

Cuidado

**Disponível para o perfil:** Administrador

A página de **API** do sistema Prismabot é o ambiente destinado à integração técnica entre a plataforma e sistemas externos (como CRMs, sites, ERPs ou automações de marketing). Através desta tela, o administrador gera chaves de acesso, consulta a documentação técnica e testa as rotas de comunicação em tempo real.

Cuidado

**Uma API por canal:** cada integração criada em **+ Nova API** é vinculada a uma única Sessão (canal de WhatsApp). Se você precisa disparar por mais de um canal, crie uma API separada para cada um — não é possível usar a mesma chave/token para múltiplos canais.

#### Principais funções

[Seção intitulada “Principais funções”](#principais-funcoes)

* **Gestão de Tokens:** Criação e revogação de chaves de autenticação.
* **Documentação Interativa:** Acesso direto à lista de endpoints e parâmetros.
* **Sandbox:** Ambiente de teste para validar requisições sem sair do painel.
* **Webhooks:** Configuração de disparos automáticos de eventos do sistema para URLs externas.

#### Caso de uso

[Seção intitulada “Caso de uso”](#caso-de-uso)

Uma empresa utiliza um CRM externo para gerenciar suas vendas. Através da **API**, o desenvolvedor integra os sistemas para que, toda vez que um negócio for movido para “Fechado” no CRM, o Prismabot envie automaticamente uma mensagem de boas-vindas ao Contato utilizando uma Sessão WhatsApp específica.

Cuidado

**Criação de usuários via API:** os endpoints de criação de usuário não criam mais contas de nível **Plataforma** (Superadmin) — essa camada só pode ser criada diretamente pelo painel Superadmin. Contas de **Administrador**, **Supervisor**, **Atendente** e **Perfil Personalizado** continuam sendo criadas normalmente pela API.

#### Como acessar a página

[Seção intitulada “Como acessar a página”](#como-acessar-a-pagina)

No menu lateral, clique no Menu **Configuração** e na aba **API**.

![](../../.gitbook/assets/img_8792733.png)

#### Você verá a seguinte tela:

[Seção intitulada “Você verá a seguinte tela:”](#voce-vera-a-seguinte-tela)

![](../../.gitbook/assets/img_3946253.png)

**Explicação dos campos e ícones**

* **Botão Postman:** Atalho para baixar a coleção de requisições pré-configuradas para uso no software Postman.
  + <https://www.postman.com/comunidade-zdg/z-pro/collection/s16subg/postman-v3-x-x-x?action=share&creator=25151510&sideView=agentMode>
* **Botão + Nova API:** Abre o formulário para gerar uma nova integração vinculada a um canal.
* **URL de Integração:** O endereço base que deve ser utilizado nas chamadas externas.
* **Bearer Token:** A chave secreta de autenticação.
* **Ícones de Ação:**
  + **Atualizar (Seta circular):** Gera um novo token para a API selecionada (o anterior é invalidado imediatamente).
  + **Editar (Lápis):** Permite alterar o nome da integração.
  + **Excluir (Lixeira):** Remove a integração e invalida o acesso externo permanentemente.
  + **Olho / Copiar:** Permite visualizar o token oculto e copiá-lo para a área de transferência.

---

#### Criando uma API

[Seção intitulada “Criando uma API”](#criando-uma-api)

1. Clique no botão **+ Nova API** no canto superior direito.
2. No modal que aparecerá, dê um **Nome** identificador para a integração (ex: CRM Vendas).
3. Selecione a **Sessão** (canal de WhatsApp) que será utilizada para os disparos desta API.
4. Clique em **Salvar**.
5. **Importante:** Copie o token gerado imediatamente. Por questões de segurança, recomenda-se o armazenamento em local seguro, pois ele é a chave de acesso ao seu sistema.

![](../../.gitbook/assets/img_1829602.png)

#### Usando a API e Documentação

[Seção intitulada “Usando a API e Documentação”](#usando-a-api-e-documentacao)

Para facilitar o desenvolvimento, o Prismabot disponibiliza uma documentação completa e testável dentro da própria interface:

1. Consulte a seção **Documentação de rotas** para visualizar todos os [Endpoints disponíveis](/central-do-assinante/referencia-da-api).
2. Utilize o **Sandbox** selecionando uma API ativa no menu suspenso. Isso permite que você preencha os parâmetros e teste a requisição diretamente na página para ver a resposta do servidor.
3. A autenticação de todas as chamadas deve ser feita via Header: `Authorization: Bearer {seu_token}`.

![](../../.gitbook/assets/img_9462896.png)

#### Webhooks e Eventos

[Seção intitulada “Webhooks e Eventos”](#webhooks-e-eventos)

Os **Webhooks** permitem que o Prismabot “fale” com o seu sistema externo em tempo real quando algo acontece:

* **Configuração:** Informe a URL de callback no campo de destino.
* **Eventos Disponíveis:** O sistema pode notificar sobre novas mensagens recebidas, tickets abertos, alterações de status e confirmações de entrega.
* **Otimização:** Filtre apenas os eventos que são estritamente necessários para sua integração, reduzindo o tráfego de dados desnecessário.

## Próximos passos

* [Referência da API→](/central-do-assinante/referencia-da-api)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Conectar uma IA (MCP)→](/avancado-recursos-tecnicos/como-conectar-a-central-de-ajuda-ao-seu-agente-de-ia-mcp)
* [Tenant API - Superadmin→](/configuracao-superadmin/canais-superadmin/tenant-api-superadmin)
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