WhatsApp Oficial

# Como conectar o WhatsApp Oficial

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Admin
* Atualizado em 03/12/2026

Este artigo mostra como conectar um número à API Oficial do WhatsApp no Prismabot. Há três formas de fazer isso. Escolha a sua na tabela abaixo e siga o passo a passo da aba correspondente. Pagamento na Meta, reputação do número e erros comuns valem para as três e estão no fim da página.

Nota

**Disponível para o perfil:** Administrador. A liberação do recurso na empresa é feita pelo Superadmin.



---

## Qual forma escolher

[Seção intitulada “Qual forma escolher”](#qual-forma-escolher)

|  | **OAuth (app Prismabot)** | **API Cloud com app próprio** | **BSP (Dialog360 ou Gupshup)** |
| --- | --- | --- | --- |
| **Para quem** | A maioria das empresas. É a forma mais rápida. | Quem quer o próprio app na Meta, um número só da API ou fazer ligações pela API Oficial. | Quem já contrata a 360dialog ou a Gupshup. |
| **O número continua no celular?** | Sim, no WhatsApp Business (coexistência). | Não. O número fica só na API. | Consulte o seu BSP. |
| **Reputação do número** | Compartilhada no app da Prisma Telecom (veja o Score). | Só sua, no seu app. | Na conta do BSP. |
| **Situação** | Disponível. | Disponível. | Em beta. |

Nota

Tem um app próprio aprovado como Tech Provider e quer o cadastro incorporado com coexistência? Veja [WhatsApp Oficial: cadastro incorporado e coexistência com app próprio](/api-oficial-waba/whatsapp-oficial-cadastro-incorporado-e-coexistencia-com-app-proprio).



---

## Passo a passo

[Seção intitulada “Passo a passo”](#passo-a-passo)

OAuth (app Prismabot)API Cloud com app próprioBSP (Dialog360 e Gupshup)

Com o OAuth, você conecta o número à API Oficial sem tirar ele do celular. O WhatsApp passa a funcionar ao mesmo tempo no aplicativo WhatsApp Business e no Prismabot. Esse é o **modo de coexistência**.

Nota

**Pré-requisitos:**

* O número ativo no aplicativo **WhatsApp Business** do celular, com o aparelho em mãos.
* Uma conta no Facebook com acesso ao Gerenciador de Negócios da empresa.
* O recurso OAuth liberado para a sua empresa (etapa 0).

**Etapa 0. Liberar o OAuth na empresa**

Nota

🔒 **Só para o licenciado (Superadmin).** Se você é cliente de um licenciado ou está usando a demonstração, peça essa liberação ao suporte e vá para a etapa 1.

1. Entre no sistema com o usuário **Superadmin**.
2. No menu lateral, acesse **Tenants** e clique em **Editar** na empresa.
3. Role a página até **OAuth (Login Incorporado)** e ative a chave.
4. Na seção de liberação de canais, confira se **WhatsApp**, **Facebook** e **Instagram** estão habilitados.
5. Clique em **Salvar**.

Endereço do OAuth: <https://oauth.techprovider.com.br>

O Superadmin também pode conectar o canal direto pela tela de canais de qualquer empresa, respeitando o plano e os limites dela.

![Tela Tenants do Superadmin com o botão Editar da empresa](../../../.gitbook/assets/img_9293177.png)

![Chave OAuth (Login Incorporado) na edição da empresa](../../../.gitbook/assets/img_8919334.png)

**Etapa 1. Criar o canal no Prismabot**

1. No painel Admin, acesse **Administração > Canais**.
2. Clique em **Adicionar Canal**.
3. Em **Tipo de Canal**, selecione **WhatsApp OAuth**.
4. Escolha o aplicativo Meta. Use o app da Prisma Telecom; se a sua empresa for Tech Provider aprovada pela Meta, o seu app próprio também aparece na lista.
5. Clique em **Conectar via WhatsApp OAuth**.

![Tela Adicionar Canal com o tipo WhatsApp OAuth](../../../.gitbook/assets/img_1578050.png)

**Etapa 2. Autorizar na Meta e confirmar no celular**

Uma janela da Meta abre. Deixe o celular com o WhatsApp Business por perto.

1. Clique em **Continuar** e entre com o seu Facebook.
2. Selecione ou crie a conta do WhatsApp Business e o Gerenciador de Negócios.
3. Digite o número exatamente como está no WhatsApp Business.
4. No celular, abra o WhatsApp Business e aceite a notificação da Meta. Ele pede para ler um QR Code na tela do computador ou para aprovar o compartilhamento das conversas.
5. A janela da Meta fecha e o canal aparece como **Conectado** no Prismabot.

![Janela da Meta para conectar o WhatsApp Business](../../../.gitbook/assets/img_7948042.png)

Pronto. As mensagens passam a chegar no celular e na tela de atendimento do Prismabot.

Cuidado

**Ligações:** no modo coexistência não é possível fazer ligações pela API Oficial. Para ligar, conecte o número pela aba **API Cloud com app próprio**. Veja [Ligações de voz na API Oficial](/api-oficial-waba/ligacoes-de-voz-na-api-oficial-waba).



Atenção

**Reputação no app compartilhado da Prisma Telecom**

Ao conectar pelo app da Prisma Telecom, o seu número passa a fazer parte do mesmo app que os números dos outros licenciados. Por isso a qualidade de cada número é acompanhada de perto ([Score do App Tech Provider](/configuracao-superadmin/tenants-e-licenca/gerenciar-licenca-z-pro/score-do-app-tech-provider)):

* **Status Red:** número com muitas denúncias ou bloqueios por spam na Meta.
* **Desconexão:** se o número continuar em Red, ele é desconectado do app da Prisma Telecom sem possibilidade de voltar.
* **Bloqueio da licença:** acumular números em Red bloqueia a licença para conectar novos números pelo app da Prisma Telecom.

Se a sua operação gera denúncias com frequência, não use o app compartilhado. Conecte pela aba **API Cloud com app próprio**, para que a reputação fique só na sua conta da Meta.

Nesta forma, você cria o seu próprio app na Meta e conecta o número ao Prismabot com um token permanente. A reputação fica só na sua conta e as ligações pela API Oficial ficam disponíveis.

Nota

**Pré-requisitos:**

* Uma conta no Facebook com acesso ao Gerenciador de Negócios (BM) da empresa.
* Um número de telefone para a API (chip físico ou número virtual).



Atenção

**O número não pode estar em uso no WhatsApp.** O mesmo número não funciona ao mesmo tempo no aplicativo do WhatsApp e na API Cloud. Se ele já tem uma conta de WhatsApp, exclua a conta pelo próprio aplicativo antes de começar (apagar o aplicativo não basta). Para testes, use um número virtual.

**Vídeos do passo a passo**

*Vídeo 1: criar o número de telefone*

*Vídeo 2: configurar o número na Meta*

*Vídeo 3: configurar a WABA no Prismabot*

*Vídeo 4: configurar o webhook de callback*

*Vídeo 5: registrar o número e criar templates*

Live completa sobre criação do app na Meta, API Oficial, Instagram e Facebook: [youtu.be/MpMQsRT6ba4](https://youtu.be/MpMQsRT6ba4). Aula na área de membros: [developers.facebook.com](https://prismatelecomservicos.com/ API Oficial</a>.</p>
<p><strong>Etapa 1. Criar o app na Meta</strong></p>
<ol>
<li>Entre em <a href=) com a sua conta do Facebook.- Clique em **Criar aplicativo**, selecione **Outros** e depois o tipo **Business**.
- Dê um nome ao app (por exemplo, “Waba Cloud API”) e associe ao seu Gerenciador de Negócios.
- No painel do app, adicione o produto **WhatsApp**.
- Em **Configurações do app > Básico**, preencha **URL da Política de Privacidade** e **URL dos Termos de Serviço**.
- No topo da página, mude o app de **Em desenvolvimento** para **Ao vivo**.

![Botão Criar aplicativo no Facebook for Developers](../../../.gitbook/assets/img_4294085.png)

![Seleção do tipo de app Business](../../../.gitbook/assets/img_1991551.png)

![Chave do modo Ao vivo do app](../../../.gitbook/assets/img_6191110.png)

**Etapa 2. Cadastrar e verificar o número**

1. No menu do app, acesse **WhatsApp > Configuração da API**.
2. Clique para adicionar um número de telefone.
3. Preencha os dados da empresa e o número.
4. Receba o código por SMS ou ligação e digite o código.
5. Cadastre a forma de pagamento.
6. Registre o número com um **PIN de 6 dígitos**. Esse passo é obrigatório e é feito pela API, com o token provisório da tela, usando a requisição **Register Phone** da [coleção da Meta no Postman](https://www.postman.com/meta/whatsapp-business-platform/request/kkn2spv/register-phone). O passo a passo no Postman está [neste vídeo](https://www.youtube.com/watch?v=sLp5P9Qb50w).

![Botão para adicionar número de telefone na Configuração da API](../../../.gitbook/assets/img_3897303.png)

![Registro do número com PIN](../../../.gitbook/assets/img_1399390.png)

**Etapa 3. Gerar o token permanente**

O token da tela de configuração expira em 24 horas. Para o Prismabot, gere um token que não expira:

1. No **Gerenciador de Negócios**, acesse **Usuários > Usuários do sistema**.
2. Crie um usuário do sistema com a função **Admin**.
3. Clique em **Atribuir ativos**, selecione **Aplicativos**, escolha o app da etapa 1 e dê a permissão **Gerenciar app**.
4. Clique em **Gerar novo token**, selecione o app e defina a expiração como **Nunca**.
5. Marque pelo menos as permissões `whatsapp_business_management` e `whatsapp_business_messaging`.
6. Clique em **Gerar token** e guarde o código em local seguro. Ele não aparece de novo.

![Menu Usuários do sistema no Gerenciador de Negócios](../../../.gitbook/assets/img_4777218.png)

**Etapa 4. Criar o canal no Prismabot**

1. No painel Admin, acesse **Canais** e adicione um canal do tipo **WABA**.
2. Preencha com os dados da tela **WhatsApp > Configuração da API** da Meta:
   * **ID do número de telefone**
   * **ID da conta do WhatsApp Business**
   * O **token permanente** da etapa 3
3. Clique em **Salvar**. A partir daqui o canal já envia mensagens.

![Formulário do canal WABA no Prismabot](../../../.gitbook/assets/img_6346128.png)

**Etapa 5. Ativar o webhook para receber mensagens**

1. No painel Admin do Prismabot, acesse **Configurações > Integração Meta** e copie a **URL do Webhook** e o **Token de Verificação**.
2. No app da Meta, volte em **WhatsApp > Configuração da API** e clique em **Editar** na seção Webhooks.
3. Cole a URL e o token e clique em **Verificar e salvar**.
4. Clique em **Gerenciar** e assine todos os eventos disponíveis, principalmente `messages`.

![Seção Webhooks na Configuração da API da Meta](../../../.gitbook/assets/img_922555.png)

![Assinatura dos eventos do webhook](../../../.gitbook/assets/img_7265653.png)

Com o webhook ativo, o canal envia e recebe mensagens pela API Oficial.

Um BSP (Business Solution Provider) é um parceiro certificado pela Meta que entrega a API Oficial do WhatsApp. Se a sua empresa já contrata a **360dialog** ou a **Gupshup**, você conecta os números dela ao Prismabot por aqui.

Cuidado

**Integração em beta:** os canais Dialog360 e Gupshup ainda estão em testes e ajustes. Alguns comportamentos podem não funcionar em todos os cenários. Se encontrar um problema, abra um chamado no suporte.

Cada BSP tem dois modos de conexão:

| Modo | Para quem | O que você informa |
| --- | --- | --- |
| **Manual** (conta comum, Customer Account) | A maioria das empresas que contrata o BSP | Dialog360: a **D360-API-KEY**. Gupshup: o **App ID** e o **App Token**. |
| **Onboarding** (Dialog360) ou **Embedded Signup** (Gupshup), conta de parceiro (Partner Account) | Quem é parceiro aprovado do BSP | As credenciais de parceiro, cadastradas antes em **Configurações > Integrações > BSP** |

Na dúvida, use o modo **Manual**.

**Conectar um canal Dialog360**

*Modo Manual*

1. No painel Admin, acesse **Canais > Adicionar Canal** e selecione **Dialog360**.
2. Clique em **+ Novo Canal** e abra a aba **Manual**. Uma janela segura em `oauth.techprovider.com.br` se abre.
3. Cole a **D360-API-KEY** do canal. O Phone Number ID e o WABA ID são preenchidos sozinhos.
4. Aguarde a validação da licença e clique em **Salvar**.

A D360-API-KEY é emitida no painel da 360dialog, na seção **WABA Manager** (não no Hub de parceiros).

![Modo Manual do canal Dialog360](../../../.gitbook/assets/img_4934773.png)

*Modo Onboarding (parceiro)*

1. Clique em **+ Novo Canal** e abra a aba **Onboarding**.
2. Clique em **Conectar via Dialog360** e autorize no fluxo oficial da 360dialog.
3. As credenciais chegam sozinhas; não há campo para preencher.

![Modo Onboarding do canal Dialog360](../../../.gitbook/assets/img_7361628.png)

**Conectar um canal Gupshup**

*Modo Manual*

1. No painel Admin, acesse **Canais > Adicionar Canal** e selecione **Gupshup**.
2. Clique em **+ Novo Canal** e abra a aba **Manual**. Uma janela segura em `oauth.techprovider.com.br` se abre.
3. Cole o **App ID** e o **App Token**, que ficam na área de gerenciamento do app no painel da Gupshup. API Key, Phone Number ID e WABA ID são preenchidos sozinhos.
4. Aguarde a validação da licença e clique em **Criar canal**.

Na conta comum da Gupshup, o webhook é configurado à mão no painel do app da Gupshup.

![Modo Manual do canal Gupshup](../../../.gitbook/assets/img_2576470.png)

*Modo Embedded Signup (parceiro)*

1. Clique em **+ Novo Canal** e abra a aba **Embedded Signup**.
2. Preencha o **Nome do canal** (se ficar vazio, usa o nome do app na Gupshup) e o **App ID** criado em `partner.gupshup.io` pelo Solution ID.
3. Clique em **Iniciar Embedded Signup** e conclua no fluxo oficial da Gupshup.

![Modo Embedded Signup do canal Gupshup](../../../.gitbook/assets/img_1077158.png)

**Depois de conectar**

O canal aparece na lista com o ID no BSP, o telefone, o status (`running` quando está ativo) e a qualidade do número segundo a Meta.

**Credenciais de parceiro e templates**

Em **Configurações > Integrações > BSP** ficam, para cada BSP, a lista de canais, os templates e as credenciais de parceiro.

* **Credenciais (só para parceiros):** Dialog360 pede **Partner ID** (identificador do tipo `p_xyz123`, no Perfil de Partner da 360dialog; não é o e-mail), **Partner API Key** e **Platform Secret**. Gupshup pede **Partner Email**, **Partner Password**, **Solution ID** e, opcionalmente, **App ID**. Quem usa o modo Manual deixa esses campos em branco. O salvamento é automático.
* **Templates:** clique em **+ Novo Template** (Dialog360) ou **+ Criar Template** (Gupshup) e preencha nome (só minúsculas, números e sublinhado), idioma, categoria (Marketing, Utilidade ou Autenticação), cabeçalho opcional (texto, imagem, vídeo ou documento), corpo (até 1024 caracteres, com variáveis `{{1}}`, `{{2}}`…), rodapé opcional (até 60 caracteres, sem variáveis) e até 3 botões de resposta rápida (até 20 caracteres cada). O template só pode ser usado depois de aprovado pela Meta. Na Gupshup, o botão **Gerar com IA** escreve o corpo a partir de um pedido seu.

![Tela Configurações, Integrações, BSP](../../../.gitbook/assets/img_9324298.png)

---

## Depois de conectar

[Seção intitulada “Depois de conectar”](#depois-de-conectar)

**Cadastre a forma de pagamento na Meta.** Dentro da janela de 24 horas o canal já recebe e responde mensagens. Para iniciar conversas fora dessa janela (templates e campanhas), a Meta exige um cartão de crédito na conta do WhatsApp Business:

1. Acesse o [Gerenciador de Negócios da Meta, em Faturamento](https://business.facebook.com/billing_hub/accounts).
2. Encontre a conta do WhatsApp Business conectada.
3. Adicione um **cartão de crédito**.

Os valores cobrados pela Meta estão em [Cobranças da Meta (API Oficial do WhatsApp)](/configuracao-administrador/administracao-painel-admin/canais-de-comunicacao/cobrancas-da-meta-api-oficial-do-whatsapp).

**Teste a conexão.** Mande uma mensagem de outro número para o número conectado. Ela deve aparecer na aba **Pendentes** da tela de atendimento do Prismabot (e no celular, se o número estiver em coexistência).

**Crie seus templates.** Para os canais OAuth e API Cloud, veja [Templates: Integrações Meta](/configuracao-administrador/configuracao/integracoes-meta/templates-integracoes-meta). Para os BSP, os templates ficam na aba **BSP** acima.

---

## Resumo

[Seção intitulada “Resumo”](#resumo)

| O que fazer | Onde |
| --- | --- |
| Liberar o OAuth na empresa | Superadmin: **Tenants > Editar > OAuth (Login Incorporado)** |
| Conectar por OAuth | Admin: **Administração > Canais > Adicionar Canal > WhatsApp OAuth** |
| Conectar pela API Cloud | Admin: **Canais > Adicionar Canal > WABA** |
| Copiar a URL e o token do webhook | Admin: **Configurações > Integração Meta** |
| Conectar por BSP | Admin: **Canais > Adicionar Canal > Dialog360** ou **Gupshup** |
| Credenciais de parceiro e templates do BSP | Admin: **Configurações > Integrações > BSP** |
| Cadastrar o cartão | Meta: **Gerenciador de Negócios > Faturamento** |

---

## Possíveis erros e soluções

[Seção intitulada “Possíveis erros e soluções”](#possiveis-erros-e-solucoes)

### Erro ETIMEDOUT no log do webhook da Meta

[Seção intitulada “Erro ETIMEDOUT no log do webhook da Meta”](#erro-etimedout-no-log-do-webhook-da-meta)

**Causa:** a comunicação entre a nuvem e `graph.facebook.com` está lenta (ping acima de 40 ms), e as requisições do webhook expiram (`AxiosError ETIMEDOUT`).

**Solução:** defina um DNS fixo na servidor em nuvem para ter uma rota mais estável até a Meta. Na Hostinger, acesse **Configurações > Rede > DNS** e use `1.1.1.1` (Cloudflare) ou `8.8.8.8` (Google).

![Configuração de DNS da servidor em nuvem na Hostinger](../../../.gitbook/assets/img_102127.png)

### O template não chega ao destinatário

[Seção intitulada “O template não chega ao destinatário”](#o-template-nao-chega-ao-destinatario)

Veja [Template WABA não chega ao destinatário](/avancado-recursos-tecnicos/erros-e-avisos-comuns/template-waba-nao-chega-ao-destinatario).

### O número foi desconectado do app da Prisma Telecom

[Seção intitulada “O número foi desconectado do app da Prisma Telecom”](#o-numero-foi-desconectado-do-app-da-zdg)

O número ficou em status Red no Score. Veja o aviso de reputação na aba **OAuth (app Prismabot)** e [Score do App Tech Provider](/configuracao-superadmin/tenants-e-licenca/gerenciar-licenca-z-pro/score-do-app-tech-provider).

---

## Links de apoio

[Seção intitulada “Links de apoio”](#links-de-apoio)

* [Como aprovar seu app da Meta](/api-oficial-waba/whatsapp-oficial-cadastro-incorporado-e-coexistencia-com-app-proprio/como-aprovar-seu-app-da-meta)
* [Guia da Meta: login do Facebook para empresas](https://developers.facebook.com/docs/facebook-login/facebook-login-for-business/)
* [Guia da Meta: coexistência com o WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
* [Suporte para desenvolvedores da Meta](https://developers.facebook.com/support/)

## Próximos passos

* [Templates — Integrações Meta→](/configuracao-administrador/configuracao/integracoes-meta/templates-integracoes-meta)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Integrações Meta→](/configuracao-administrador/configuracao/integracoes-meta)
* [Login / OAuth — Contas Meta (Configurações)→](/configuracao-administrador/configuracao/integracoes-meta/login-oauth-contas-meta-configuracoes)
* [WhatsApp — Contas Meta→](/configuracao-administrador/configuracao/integracoes-meta/whatsapp-contas-meta)
* [Instagram — Contas Meta→](/configuracao-administrador/configuracao/integracoes-meta/instagram-contas-meta)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()