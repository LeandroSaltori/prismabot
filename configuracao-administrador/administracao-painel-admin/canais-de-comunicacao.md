Outros canais

# Canais de comunicação

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Admin
* Atualizado em 03/12/2026

Cuidado

**Disponível para o perfil: Administrador e supervisor**

A capacidade de centralizar múltiplos canais de comunicação em uma única plataforma é uma das principais funcionalidades do Prismabot. Esta documentação oferece uma visão geral sobre os tipos de canais que você pode conectar, ajudando você a decidir quais são os mais adequados para a sua operação.

#### Como acessar a página

[Seção intitulada “Como acessar a página”](#como-acessar-a-pagina)

Para acessar, clique no Menu **Administração** e selecione a aba **Canais**.

![](../../.gitbook/assets/img_264854.png)

#### Você verá a seguinte tela:

[Seção intitulada “Você verá a seguinte tela:”](#voce-vera-a-seguinte-tela)

![](../../.gitbook/assets/img_7043657.png)

---

### Opções de Conexão- Tipo de Canal

[Seção intitulada “Opções de Conexão- Tipo de Canal”](#opcoes-de-conexao-tipo-de-canal)

O Prismabot oferece suporte a múltiplos canais simultâneos. Abaixo, listamos as tecnologias disponíveis para conexão:

#### 1. Meta Oficial

[Seção intitulada “1. Meta Oficial”](#id-1.-meta-oficial)

![](../../.gitbook/assets/img_9312086.png)

[**WhatsApp Oficial (OAuth):**](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia) Conexão na API oficial via QR-CODE, com coexistência entre Whatsapp business e o zpro, usando o app de integração nativo do Prismabot. É uma forma de conexão prática e segura, homologada pela Meta. Necessário ter um número WhatsApp business e prfil válido no gerenciador de negócios (meta business suite).

[**Instagram Direct** e **Facebook Messenger**](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/instagram-e-facebook-messenger-via-oauth-login) via API Oficial (Login do Facebook), sem necessidade de hubs externos (BETA)

[**Waba: WhatsApp Oficial - Cloud API**](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia)**:** Conexão via app próprio, que deve ser configurado no facebook developers. Não depende de celular ligado e funciona através de conexão direta com a API oficial homologada pela Meta via App próprio. Ideal para médias e grandes operações.

#### 2. Outros

[Seção intitulada “2. Outros”](#id-2.-outros)

![](../../.gitbook/assets/img_4687369.png)

* **Telegram:** Conexão via Bot Token oficial. Extremamente estável e funciona 100% na nuvem.
* **WebMail:** Conexão via protocolo IMAP/SMTP para transformar e-mails recebidos em tickets de atendimento.
* **WebChat:** Widget de chat ao vivo para instalar no seu site institucional.

Cuidado

**Conexões não homologadas**

O Prismabot não recomenda nem endossa conexões alternativas não homologadas. Para garantir mais segurança à sua operação e aos seus números, damos suporte apenas para conexões oficiais e homologadas, como as apresentadas nesta página.



---

### Ações Gerais da Tela

[Seção intitulada “Ações Gerais da Tela”](#acoes-gerais-da-tela)

No topo da página, você encontra dois botões principais para a organização do seu painel:

1. **Alterar Ordem de Visualização:** Permite reorganizar a disposição dos cards na tela podendo organizar por: Padrão, A–Z, por tipo, Agrupado, por provedor ou por status

![](../../.gitbook/assets/img_89555.png)

2. **Adicionar Canal:** Botão para iniciar uma nova conexão.

* [👉 **Clique aqui para ver o passo a passo de como conectar um novo canal**](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/como-conectar-um-canal-sessao-numero)

---

### Gerenciando um Canal Conectado

[Seção intitulada “Gerenciando um Canal Conectado”](#gerenciando-um-canal-conectado)

Após a ativação de uma conexão, o sistema disponibiliza um menu de ações rápidas para a gestão técnica e operacional do canal. Estas opções permitem o controle de fluxo de mensagens e a manutenção da integridade da comunicação.

![](../../.gitbook/assets/img_3274436.png)

**Opções Gerais (Disponíveis para todos os canais)**

* **Editar:** Permite alterar o nome de identificação da conexão e ajustar parâmetros técnicos internos.
* **Definir como padrão:** Estabelece o canal como a conexão prioritária para o envio de mensagens automáticas e notificações do sistema.
* **Transferir Canal:** Possibilita a migração da gestão do canal entre diferentes estruturas do painel.
* **Fechar tickets abertos:** Executa o encerramento em lote de todos os atendimentos ativos (status “Aberto”) vinculados exclusivamente a este canal.
* **Fechar tickets pendentes:** Executa o encerramento em lote de todos os atendimentos que aguardam aceite (status “Pendente”) nesta conexão.
* **Excluir:** Remove permanentemente a conexão do sistema.

**Funções Específicas e Exclusividades**

O sistema exibe ícones e funções adicionais de acordo com a tecnologia do canal conectado:

* **Revalidar Webhook:** Esta função é essencial para restabelecer a sincronia de dados entre a plataforma de origem e o Prismabot.
  + **Canais compatíveis:** Disponível para **Instagram** e **Messenger**.
  + **Canais WABA (Meta):** Para conexões oficiais, o menu exibe as opções específicas **Revalidar Webhook Waba** e **Revalidar Webhook Secundário Waba**, garantindo a redundância e estabilidade do recebimento de mensagens oficiais.

Nota

**Qual a diferença do webhook do aplicativo para o do telefone?**

O webhook principal é o do aplicativo, e o secundário é o do telefone.

Funciona assim: imagine que você tem um único aplicativo na Meta e dentro dele conecta 3 números diferentes.

Na Meta, o aplicativo permite apenas 1 webhook principal cadastrado — esse é o chamado webhook de aplicativo.

Porém, cada número pode precisar ser utilizado em um tenant diferente dentro da plataforma.

Como o webhook principal é único, não seria possível direcionar cada número diretamente para tenants diferentes usando apenas ele.

Por isso utilizamos o webhook secundário: ele mantém a assinatura e a validação do webhook principal do aplicativo, mas faz o redirecionamento das mensagens de cada telefone para o tenant correto.

Assim, conseguimos usar vários números do mesmo aplicativo em tenants diferentes sem conflito.

* **Gerar Widget:** Botão exclusivo para conexões do tipo **Site**. Permite gerar o código de integração para embutir o chat em páginas web externas.

Cuidado

**Atenção:** As ações de “Fechar tickets” são irreversíveis e afetam o histórico imediato do dashboard. Utilize estas funções apenas para limpezas de fila ou manutenções operacionais.



---

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Como conectar um canal (sessão/número)→](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/como-conectar-um-canal-sessao-numero)
* [Distribuição Automática de Atendimentos→](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/como-conectar-um-canal-sessao-numero/distribuicao-automatica-de-atendimentos)
* [Instagram e Facebook Messenger via OAuth (login)→](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/instagram-e-facebook-messenger-via-oauth-login)
* [Telegram→](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/telegram)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()