App e ligações

# Ligações no Prismabot (Telefonia e Voz)

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Admin · Atendente
* Atualizado em 29/10/2026

O Prismabot funciona como **centralizador** das operações de voz — você atende e realiza chamadas diretamente pelo painel, sem trocar de ferramenta. A plataforma não é um provedor de telefonia: ela se conecta a serviços externos que fornecem a infraestrutura de voz.

Existem duas modalidades de ligação disponíveis:

| Modalidade | Tecnologia |
| --- | --- |
| **API Oficial (WABA)** | WebRTC nativo Meta |
| **Telefonia SIP** | Trunk SIP / PABX corporativo |

Atenção

**Escopo de suporte:** o suporte do Prismabot cobre apenas a integração (configuração do token/credenciais dentro do sistema). Problemas na configuração do **servidor SIP/PABX** ou do **App Meta** são de responsabilidade do assinante ou do profissional de TI responsável pelo serviço.



---

### [1. Ligações via API Oficial (WABA)](/api-oficial-waba/ligacoes-de-voz-na-api-oficial-waba)

[Seção intitulada “1. Ligações via API Oficial (WABA)”](#id-1.-ligacoes-via-api-oficial-waba)

A modalidade mais completa para quem usa o canal WhatsApp Oficial. As chamadas acontecem dentro do próprio WhatsApp do cliente — sem aplicativos externos — e são gerenciadas diretamente pelo painel do Prismabot.

**Quem pode usar:** assinantes com canal WABA ativo. Quem conecta pelo App nativo da Prisma Telecom (OAuth) já tem a permissão de chamadas aprovada automaticamente.

#### Como funciona

[Seção intitulada “Como funciona”](#como-funciona)

* **Receber ligações:** ative as chamadas WebRTC nas configurações do canal. As chamadas recebidas tocam para os atendentes conforme a regra de roteamento configurada.
* **Fazer ligações:** é necessário primeiro solicitar uma **permissão de chamada** ao contato. O contato autoriza pelo WhatsApp, e a permissão vale por **72 horas**. Após o aceite, clique em **Ligar** no painel do atendimento.

#### Roteamento de chamadas

[Seção intitulada “Roteamento de chamadas”](#roteamento-de-chamadas)

| Regra | Comportamento |
| --- | --- |
| **Tocar para todos os atendentes** | Toca para todos; o primeiro que atender assume |
| **Apenas o atendente do ticket** | Toca somente para o atendente do ticket daquele contato |
| **Rodízio na fila** | Distribui conforme as regras da fila do canal |
| **Fallback escalonado** | Toca para um usuário por vez, escalando se não houver atendimento |

#### Configuração

[Seção intitulada “Configuração”](#configuracao)

1. Acesse **Configurações → Integrações → Meta → WhatsApp** e selecione o canal WABA
2. Ative as **chamadas WebRTC** nas especificações do canal
3. Configure o roteamento em **Configurações → Roteamento de chamadas WABA**
4. Para fazer uma ligação: abra o atendimento → **Detalhes do contato → Telefonia → WABA** → envie a solicitação de permissão → aguarde o aceite → **Ligar**

Nota

Para o detalhamento completo, acesse a página [Ligações de voz na API Oficial (WABA).](/api-oficial-waba/ligacoes-de-voz-na-api-oficial-waba)



---

### [Seção intitulada “2. Telefonia SIP (PABX / Trunk VoIP)”](#id-2.-telefonia-sip-pabx-trunk-voip)

Conecta o Prismabot ao sistema de telefonia corporativo da empresa via protocolo SIP, habilitando um **Webphone** integrado para cada atendente fazer e receber chamadas do trunk diretamente pelo painel.

#### Pré-requisitos do servidor SIP

[Seção intitulada “Pré-requisitos do servidor SIP”](#pre-requisitos-do-servidor-sip)

O servidor de telefonia **precisa obrigatoriamente** suportar:

* **WebRTC** — para comunicação em tempo real pelo navegador
* **WSS (WebSocket Secure)** — geralmente na porta **8089**

Cuidado

Instalações padrão do Asterisk já suportam WSS na porta 8089. Verifique com o responsável pelo servidor se os dois recursos estão habilitados antes de prosseguir.

#### Configuração por usuário

[Seção intitulada “Configuração por usuário”](#configuracao-por-usuario)

A telefonia SIP é configurada **individualmente por usuário**. Cada atendente recebe um ramal específico:

1. Acesse **Usuários** no painel Admin e edite o usuário desejado
2. Expanda a seção **Config SIP**
3. Habilite o toggle **Habilitar SIP**
4. Preencha os campos:

| Campo | Descrição |
| --- | --- |
| **Transporte SIP** | Protocolo de conexão — use **WS** (padrão) ou **UDP** se o provedor não suportar WSS |
| **Usuário SIP** | Ramal ou usuário SIP fornecido pelo servidor |
| **Senha SIP** | Senha do ramal SIP |
| **Servidor SIP** | Endereço do servidor SIP (IP ou domínio) |
| **Porta SIP** | Porta WSS do servidor (padrão: **8089**) |

5. Salve — o **SIP Webphone** ficará disponível para aquele usuário no painel do atendimento

![](../.gitbook/assets/img_2519696.png)

#### Como usar no atendimento

[Seção intitulada “Como usar no atendimento”](#como-usar-no-atendimento)

Com o SIP configurado, o atendente verá as opções de telefonia disponíveis no painel do atendimento (**SIP**, **SMS**). Ao abrir o SIP Webphone, o sistema já popula o número do contato para discagem.

Cuidado

**SMS** só aparece como opção se houver um gateway de SMS configurado em **Configurações → Integrações**.



---

### Registro e histórico de chamadas

[Seção intitulada “Registro e histórico de chamadas”](#registro-e-historico-de-chamadas)

Independentemente da modalidade usada, todas as ligações são registradas em **Gestão Comercial → Log Ligações**.

| Filtro disponível | Para que serve |
| --- | --- |
| Data início / Data fim | Delimita o período consultado |
| Status | Filtra por Encerrada, Chamando, Falhou, Perdida |
| Agente | Filtra ligações por atendente específico |
| Número Origem / Destino | Localiza chamadas de um número específico |

Use o botão **Exportar CSV** para baixar o histórico filtrado para análise em planilha.

Nota

Para detalhes, acesse [Log Ligações.](/configuracao-administrador/gestao-comercial/analises-e-registros/log-ligacoes)



---

### Avisos e precauções

[Seção intitulada “Avisos e precauções”](#avisos-e-precaucoes)

Atenção

**Escopo de suporte — Telefonia SIP:** a configuração do servidor SIP/PABX (Asterisk ou similar), criação de ramais e troubleshooting de conexão não fazem parte do escopo de suporte do Prismabot. Consulte o profissional de TI responsável pela infraestrutura de telefonia.



Cuidado

**Prismabot não é um provedor de telefonia.** A plataforma centraliza e exibe as chamadas, mas a infraestrutura de voz (número de telefone, trunk, minutos) é fornecida pelo serviço de terceiro escolhido.

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Notificações Aplicativo (web push)→](/ferramentas-adicionais-e-integracoes/notificacoes-aplicativo-web-push)
* [Como baixar e usar o app do Prismabot no celular (Android e iPhone)→](/ferramentas-adicionais-e-integracoes/como-baixar-e-usar-o-app-do-z-pro)
* [Visão geral→](/ferramentas-adicionais-e-integracoes/visao-geral-ferramentas-adicionais-e-integracoes)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()