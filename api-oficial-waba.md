WhatsApp Oficial

# API Oficial WABA

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Admin
* Atualizado em 31/10/2026

O Prismabot possui integração nativa com a **API Oficial do WhatsApp (WABA)**, mantida e homologada pela Meta. O Prismabot é um **Tech Provider certificado pela Meta**, o que permite que assinantes conectem números de WhatsApp Business por meio do aplicativo da Prisma Telecom, sem necessidade de criar um App próprio.

Para quem já possui um App aprovado no Facebook Developers, o Prismabot também oferece suporte à integração via App próprio.

Para ver o que o status de Tech Provider muda na prática e a comprovação na Central de Parceiros da Meta, acesse [Prismabot é Tech Provider oficial da Meta](https://zpro.zdg.com.br/tech-provider-meta).

Cuidado

**Custos da API Oficial:** os custos de uso da API Oficial (cobranças por conversas fora da janela de 24 horas) são faturados diretamente pela Meta na **Business Manager (BM) do número conectado**. O pagamento dessas taxas é responsabilidade do assinante. O Prismabot cobra exclusivamente a licença do software. Veja mais em [Cobranças da Meta.](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/cobrancas-da-meta-api-oficial-do-whatsapp)



Nota

**Risco de bloqueio:** a API Oficial é a conexão autorizada pela Meta para empresas. Ainda assim, o número está sujeito às avaliações de qualidade da Meta — bloqueios por envio de spam ou violação das políticas de mensageria são de responsabilidade do operador, independentemente da ferramenta utilizada. Siga sempre as [diretrizes da Meta](https://www.whatsapp.com/legal/business-policy/).



---

### Como o Prismabot conecta na API Oficial

[Seção intitulada “Como o Prismabot conecta na API Oficial”](#como-o-z-pro-conecta-na-api-oficial)

Ao conectar pela API Oficial, o número passa a operar em **modo de coexistência**: funciona simultaneamente no aplicativo WhatsApp Business do celular e no painel do Prismabot. A conexão utiliza a arquitetura de “Dispositivos Conectados” da Meta — o processo inclui leitura de QR Code no celular, de forma semelhante ao WhatsApp Web.

Há duas opções de integração disponíveis:

---

#### Opção 1 — Via App Prismabot (usando o App da Prisma Telecom como Tech Provider)

[Seção intitulada “Opção 1 — Via App Prismabot (usando o App da Prisma Telecom como Tech Provider)”](#opcao-1-via-app-z-pro-usando-o-app-da-zdg-como-tech-provider)

O Prismabot disponibiliza seu próprio App (aprovado como Tech Provider na Meta) para que assinantes façam a conexão OAuth diretamente pelo painel, sem precisar de um App próprio.

**Como funciona:**

1. No painel, acesse **Canais → Adicionar Canal → WhatsApp OAuth**
2. Selecione o aplicativo da Prisma Telecom
3. Faça login com o Facebook, selecione a conta WhatsApp Business e escaneie o QR Code no celular
4. O número fica conectado em modo de coexistência

Nota

Ao conectar pelo App da Prisma Telecom, a permissão de **ligações de voz** (`calls`) já está aprovada automaticamente.



Cuidado

Números com alto índice de denúncias (status Red na Meta) podem ser desconectados do App compartilhado da Prisma Telecom para proteger os demais assinantes. Veja: [Score do App Tech Provider](/configuracao-superadmin/tenants-e-licenca/gerenciar-licenca-z-pro/score-do-app-tech-provider)

**Tutorial completo:** [WhatsApp Oficial OAuth (login)](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia)

---

#### Opção 2 — Via App Próprio (para quem já tem um App aprovado na Meta)

[Seção intitulada “Opção 2 — Via App Próprio (para quem já tem um App aprovado na Meta)”](#opcao-2-via-app-proprio-para-quem-ja-tem-um-app-aprovado-na-meta)

Assinantes que já possuem um App aprovado no Facebook Developers — ou que desejam criar um — podem integrar o Prismabot usando as próprias credenciais. Nesse caso, o login incorporado exibe a marca do assinante (não a Prisma Telecom) para os usuários finais.

**O que é necessário:**

* App criado e aprovado no Facebook Developers com status de Tech Provider
* Configuração do App no painel Super Admin

Cuidado

O processo de App Review da Meta exige envio de documentos e vídeos demonstrativos. O suporte do Prismabot não realiza esse processo, mas pode indicar profissionais especializados.

**Tutorial completo:** [Cadastro Incorporado e Coexistência com App Próprio](/api-oficial-waba/whatsapp-oficial-cadastro-incorporado-e-coexistencia-com-app-proprio)

**Configuração no Super Admin:** [Facebook — Login Incorporado WABA, Instagram e Messenger](/configuracao-superadmin/canais-superadmin/facebook-login-incorporado-waba-insta-messenger)

---

### Vocabulário essencial

[Seção intitulada “Vocabulário essencial”](#vocabulario-essencial)

| Termo | O que significa |
| --- | --- |
| **WABA** | WhatsApp Business API — a API Oficial mantida e homologada pela Meta |
| **Tech Provider** | Empresa certificada pela Meta para fornecer soluções WABA a terceiros. O Prismabot tem esse status |
| **OAuth / Cadastro Incorporado** | Tecnologia de conexão via login do Facebook — vincula o número ao sistema sem configuração manual de webhooks |
| **Coexistência** | O número funciona simultaneamente no app do celular e no painel do Prismabot |
| **Business Manager (BM)** | Painel da Meta onde a empresa gerencia contas, ativos e métodos de pagamento |
| **Template (HSM)** | Mensagem pré-aprovada pela Meta para iniciar conversas fora da janela de 24 horas |

---

### Documentação por área

[Seção intitulada “Documentação por área”](#documentacao-por-area)

#### Conectar e gerenciar o canal

[Seção intitulada “Conectar e gerenciar o canal”](#conectar-e-gerenciar-o-canal)

* [WhatsApp Oficial OAuth (login com coexistência)](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia): passo a passo para conectar um número em modo de coexistência usando o App da Prisma Telecom
* [Integrações Meta — configurações do canal](/configuracao-administrador/configuracao/integracoes-meta): painel de configurações do canal após a conexão: webhook, roteamento de chamadas, número de teste e outras opções
* [Contas WhatsApp na Meta](/configuracao-administrador/configuracao/integracoes-meta/whatsapp-contas-meta) — visualização e gestão dos números WABA vinculados à Business Manager

#### Templates e disparos

[Seção intitulada “Templates e disparos”](#templates-e-disparos)

* [Gerenciar Templates HSM](/configuracao-administrador/configuracao/integracoes-meta/templates-integracoes-meta) — criação, edição e aprovação de templates de mensagem na Meta diretamente pelo painel
* [Envio em Massa — Template API Oficial](https://painel.zdg.com.br/tutoriais/ferramentas-do-atendimento/comunicacao-e-marketing/envio-em-massa/envio-em-massa-template-api-oficial.html) — disparo em massa usando um template fixo para uma lista de contatos
* [Envio em Massa — Template com Variáveis](https://painel.zdg.com.br/tutoriais/ferramentas-do-atendimento/comunicacao-e-marketing/envio-em-massa/envio-em-massa-template-variavel-api-oficial.html) — disparo em massa com preenchimento dinâmico de variáveis do template por contato

#### Atendimento com canal WABA

[Seção intitulada “Atendimento com canal WABA”](#atendimento-com-canal-waba)

* [Painel de atendimento — recursos exclusivos WABA](/ferramentas-do-atendimento/atendimento/tela-de-atendimento/atendimento-waba-api-oficial) — funcionalidades disponíveis na tela de atendimento para canais API Oficial: reações, edição de mensagens, templates e ligações

#### Ligações de voz

[Seção intitulada “Ligações de voz”](#ligacoes-de-voz)

* [Ligações de voz na API Oficial (WABA)](/api-oficial-waba/ligacoes-de-voz-na-api-oficial-waba) — como ativar o recebimento de chamadas WebRTC, solicitar permissão de chamada para ligar, e configurar o roteamento entre atendentes

#### Rastreamento e integrações avançadas

[Seção intitulada “Rastreamento e integrações avançadas”](#rastreamento-e-integracoes-avancadas)

* [Rastreamento de Conversões (Meta Pixel)](/configuracao-administrador/configuracoes-painel-admin/integracoes/rastreamento-de-conversoes) — integração com o Meta Pixel para rastrear eventos de conversão originados em atendimentos via WABA
* [Exemplo de fluxo N8N + API Prismabot + WABA](/api-oficial-waba/exemplo-de-fluxo-no-n8n-+-api-z-pro-+-waba) — exemplo prático de automação integrando N8N com a API do Prismabot em canais WABA

#### Cobrança da Meta

[Seção intitulada “Cobrança da Meta”](#cobranca-da-meta)

* [Como funciona a cobrança de mensagens na Meta](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/cobrancas-da-meta-api-oficial-do-whatsapp) — modelo de precificação por categorias de conversa, janela de 24 horas e como gerenciar o faturamento na Business Manager

---

### Perguntas frequentes

[Seção intitulada “Perguntas frequentes”](#perguntas-frequentes)

**O Prismabot cobra taxa por mensagem na API Oficial?** Não. O Prismabot cobra a licença do software. Os custos de uso do WhatsApp são faturados pela Meta diretamente na Business Manager do número conectado.

**A API Oficial elimina completamente o risco de bloqueio?** Mesmo usando conexões oficiais e homologadas, o número permanece sujeito às avaliações de qualidade da Meta: spam, violação de políticas e acúmulo de denúncias podem resultar em penalidades.

Cuidado

O Prismabot não recomenda conexões alternativas não homologadas. Para garantir mais segurança à sua operação e aos seus números, damos suporte técnico apenas para conexões oficialmente homologadas, como a WABA

**Posso manter o celular ativo e usar o Prismabot ao mesmo tempo?** Sim. O modo de coexistência permite que o número opere simultaneamente no app WhatsApp Business e no painel do Prismabot.

**Como oferecer a conexão WABA para os clientes da minha cliente final com a minha marca?** É necessário criar e aprovar um App próprio no Facebook Developers. Veja a Opção 2 acima.

## Próximos passos

* [Conectar o WhatsApp Oficial→](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Conectar o WhatsApp Oficial→](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/whatsapp-oficial-oauth-app-zpro-com-coexistencia)
* [Integrações Meta→](/configuracao-administrador/configuracao/integracoes-meta)
* [Login / OAuth — Contas Meta (Configurações)→](/configuracao-administrador/configuracao/integracoes-meta/login-oauth-contas-meta-configuracoes)
* [WhatsApp — Contas Meta→](/configuracao-administrador/configuracao/integracoes-meta/whatsapp-contas-meta)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()