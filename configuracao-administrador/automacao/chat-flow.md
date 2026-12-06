Automatizar (chatbot e IA)

# ChatFlow (chatbot)

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Admin
* Atualizado em 23/11/2026

Cuidado

**Disponível para o perfil:** Administrador e Supervisor

O Chat Flow é o construtor nativo de chatbots do Prismabot que permite criar jornadas de atendimento automático de forma visual. Você pode montar a jornada completa — enviar mensagens, coletar dados, aplicar etiquetas, integrar com sistemas externos e direcionar clientes para filas ou atendentes — sem precisar de ferramentas externas.

#### Como acessar

[Seção intitulada “Como acessar”](#como-acessar)

Acesse **Automação → Chat Flow**.

![](../../.gitbook/assets/img_2862538.png)

---

### Tela de gerenciamento de fluxos

[Seção intitulada “Tela de gerenciamento de fluxos”](#tela-de-gerenciamento-de-fluxos)

Cada cartão exibe: nome, quantidade de nós, status (Ativo/Inativo) e data de atualização.

![](../../.gitbook/assets/img_7408462.png)

---

### Conceitos fundamentais

[Seção intitulada “Conceitos fundamentais”](#conceitos-fundamentais)

| Elemento | Definição | Exemplo |
| --- | --- | --- |
| **Fluxo** | O chatbot completo com todas as etapas, mensagens e regras | “Atendimento Inicial”, “Pós-venda” |
| **Bloco (Etapa / Nó)** | Um elemento no canvas que representa um momento da conversa. Blocos são arrastados do painel lateral esquerdo para o canvas | “Boas-vindas”, “Menu principal” |
| **Interação** | Ação executada pelo bot dentro de um bloco | Enviar mensagem, aplicar etiqueta, chamar webhook |
| **Conexão** | Linha que liga dois blocos, definindo para onde o fluxo segue após a resposta do cliente | “Se responder 1 → vai para Vendas” |

Nota

**Interação ≠ Conexão:** a interação define **o que o bot faz**; a conexão define **para onde o cliente vai** depois de responder. Um bloco de menu precisa de conexões configuradas para cada opção — sem elas, o fluxo não avança.



---

### Como criar conexões entre blocos

[Seção intitulada “Como criar conexões entre blocos”](#como-criar-conexoes-entre-blocos)

Com o novo editor visual estilo N8N, as conexões são criadas diretamente no canvas, arrastando de um bloco para outro.

#### Passo a passo

[Seção intitulada “Passo a passo”](#passo-a-passo)

1. Passe o mouse sobre o bloco de origem — um ponto de saída aparece na borda direita
2. Arraste esse ponto até o bloco de destino
3. O modal **Nova conexão** será exibido — escolha o tipo de conexão:

| Tipo | Comportamento | Quando usar |
| --- | --- | --- |
| **Padrão (qualquer resposta)** | O fluxo avança assim que o cliente envia qualquer mensagem | Após mensagens informativas onde não há escolha a fazer |
| **⚡ Automático (sem aguardar resposta)** | O fluxo avança imediatamente, sem esperar o cliente responder | Encadeamento automático de etapas, ações internas sem interação do cliente |
| **Por palavras-chave** | O fluxo avança somente se a resposta do cliente contiver uma das palavras configuradas (separe por vírgula) | Menus de opções — ex: “1, comercial, vendas” |

Nota

Cada bloco pode ter **várias saídas** apontando para destinos diferentes. As conexões aparecem como pontos rotulados na borda direita do bloco. A conexão **Automático** é representada pelo ícone ⚡.



Cuidado

**Ordem de avaliação das conexões:** o sistema avalia as conexões na ordem em que foram criadas e segue a primeira que bater com a resposta. Como a conexão **Padrão** aceita qualquer mensagem, ela precisa ser a **última** criada: se vier antes, as conexões por palavras-chave abaixo dela nunca são alcançadas.

Em menus de opções, prefira não usar a conexão Padrão e configurar a **Opção inválida** no nó Configurações. Com uma conexão Padrão na etapa, nenhuma resposta é considerada inválida e o aviso de opção inválida não é enviado.



---

### O canvas — editor visual

[Seção intitulada “O canvas — editor visual”](#o-canvas-editor-visual)

O canvas é a área onde você monta visualmente o fluxo.

![](../../.gitbook/assets/img_7366455.png)

#### Painel lateral de blocos

[Seção intitulada “Painel lateral de blocos”](#painel-lateral-de-blocos)

No lado esquerdo do canvas, os blocos estão organizados por categoria. Arraste qualquer bloco para o canvas para adicioná-lo ao fluxo:

* **MENSAGENS** — Mensagem, Mídia, Botões, Lista, Template (HSM), Sticker, Contato, Localização, Vídeo Conferência, Botão PIX
* **ROTEAMENTO** — Transferir, Sub-fluxo, Atraso, Bloquear Chatbot
* **INTEGRAÇÕES** — Webhook, Webhook Avançado, ChatGPT, Typebot, n8n, VAPI, SMS
* **CRM E AÇÕES** — Etiqueta, Kanban, Oportunidade, Notas, Agendamento, Consulta Agenda, Google Agenda

#### Barra de ferramentas

[Seção intitulada “Barra de ferramentas”](#barra-de-ferramentas)

| Botão | Função |
| --- | --- |
| **+ Passo** | Adiciona um novo bloco vazio ao canvas |
| **Tabela de horários** | Define horários de funcionamento do fluxo |
| **Blocos** | Abre/fecha o painel lateral de blocos |
| **Auto Layout** | Organiza automaticamente os blocos no canvas |
| **Desfazer** | Desfaz a última ação |
| **JSON** | Exporta ou importa o fluxo em formato JSON |
| **Avisos** | Lista conexões faltando e problemas de configuração no fluxo |
| **Salvar** | Salva todas as alterações |

#### Blocos fixos (sempre presentes)

[Seção intitulada “Blocos fixos (sempre presentes)”](#blocos-fixos-sempre-presentes)

Todo fluxo começa com três blocos que não podem ser removidos:

* **Início** — ponto de entrada do fluxo
* **Configurações** — painel de controle global do fluxo (fallback, timeout, palavra-gatilho etc.)
* **Boas-vindas** — primeira etapa da conversa com o cliente

---

### Editando um bloco

[Seção intitulada “Editando um bloco”](#editando-um-bloco)

Clique em qualquer bloco para abrir o painel de edição lateral. Cada bloco tem três seções:

**Interações** — ações executadas em sequência (de cima para baixo) quando o cliente chega nesta etapa. Use o botão “Adicionar interação” para incluir novos itens.

**Variáveis** *(opcional)* — captura a resposta do cliente nesta etapa e armazena em uma variável nomeada para usar em etapas seguintes com `{{nome_variavel}}`.

As **conexões** (condições de saída) são configuradas diretamente no canvas, arrastando do bloco para o destino — não mais dentro do painel de edição.

---

### Variáveis disponíveis

[Seção intitulada “Variáveis disponíveis”](#variaveis-disponiveis)

Use `{{variável}}` em qualquer mensagem de texto para personalizar a conversa:

| Variável | O que retorna |
| --- | --- |
| `{{name}}` | Nome completo do contato |
| `{{firstName}}` | Primeiro nome do contato |
| `{{protocol}}` | Número do protocolo de atendimento |
| `{{greeting}}` | Saudação automática (Bom dia / Boa tarde / Boa noite) |
| `{{user}}` | Nome do atendente responsável |
| `{{email}}` | E-mail do contato |
| `{{phoneNumber}}` | Telefone do contato |
| `{{kanban}}` | Coluna do kanban do contato |

Além dessas, qualquer variável capturada em uma etapa fica disponível com `{{nome_que_você_definiu}}`.

---

### Criando um novo fluxo

[Seção intitulada “Criando um novo fluxo”](#criando-um-novo-fluxo)

Na tela de gerenciamento, clique em **+ Novo Fluxo** e configure:

* **Nome do fluxo** — identificação interna
* **Número para teste** — número isolado para testar o bot sem afetar contatos reais
* **Status** — Ativo ou Inativo
* **Filtros de audiência** — controle quem entra no fluxo: tipo de contato (todos, novos, recorrentes), tags obrigatórias, tags excluídas, colunas do kanban, canais de origem e nível de prioridade

![](../../.gitbook/assets/img_9281077.png)

---

### Vinculando o fluxo a um canal

[Seção intitulada “Vinculando o fluxo a um canal”](#vinculando-o-fluxo-a-um-canal)

Um fluxo criado não funciona até ser conectado a um canal:

1. Acesse o menu **Canais**
2. Localize o canal desejado
3. Clique no ícone **Chatbot**
4. Selecione o fluxo na lista
5. Salve

A partir daí, toda nova conversa iniciada naquele canal será gerenciada pelo fluxo.

![](../../.gitbook/assets/img_4719678.png)

---

### Páginas relacionadas

[Seção intitulada “Páginas relacionadas”](#paginas-relacionadas)

* [Boas práticas e solução de problemas](/configuracao-administrador/automacao/chat-flow/chat-flow-boas-praticas-e-solucao-de-problemas)
* [Interações disponíveis](/configuracao-administrador/automacao/chat-flow/chat-flow-interacoes-disponiveis)
* [Configurações do Fluxo](/configuracao-administrador/automacao/chat-flow/chat-flow-configuracoes-do-fluxo)
* [Exemplo: Menu de departamentos](/configuracao-administrador/automacao/chat-flow/chat-flow-exemplo-menu-departamentos)
* [Exemplo: Qualificação de lead com captura de dados](/configuracao-administrador/automacao/chat-flow/chat-flow-exemplo-qualificacao-de-lead-com-captura-de-dados)
* [Exemplo: Fluxo com horário de atendimento](/configuracao-administrador/automacao/chat-flow/chat-flow-exemplo-fluxo-com-horario-de-atendimento)

## Próximos passos

* [Chat Flow - Configurações do Fluxo→](/configuracao-administrador/automacao/chat-flow/chat-flow-configuracoes-do-fluxo)
* [Chat Flow - Interações disponíveis→](/configuracao-administrador/automacao/chat-flow/chat-flow-interacoes-disponiveis)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Chat Flow - Configurações do Fluxo→](/configuracao-administrador/automacao/chat-flow/chat-flow-configuracoes-do-fluxo)
* [Chat Flow - Interações disponíveis→](/configuracao-administrador/automacao/chat-flow/chat-flow-interacoes-disponiveis)
* [Chat Flow - Exemplo: Menu Departamentos→](/configuracao-administrador/automacao/chat-flow/chat-flow-exemplo-menu-departamentos)
* [Chat Flow - Exemplo: Qualificação de lead com captura de dados→](/configuracao-administrador/automacao/chat-flow/chat-flow-exemplo-qualificacao-de-lead-com-captura-de-dados)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()