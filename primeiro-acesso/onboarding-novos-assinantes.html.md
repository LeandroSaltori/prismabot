Antes de instalar

# Onboarding - novos assinantes

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Superadmin
* Atualizado em 27/11/2026

Bem-vindo ao Prismabot. Este guia mostra o que você recebe após a compra, para que serve cada lugar que você vai usar e qual é o caminho, em 5 passos, até o sistema no ar.

![](../.gitbook/assets/img_4207049.png)

Nota

Você também acompanha esses passos no [Painel do Licenciado](https://painel.zdg.com.br/), na aba **Onboarding**, que reúne os links de todos os portais citados aqui e onde você marca cada passo como concluído. Veja Painel do Licenciado.



---

#### Os e-mails que você recebe

[Seção intitulada “Os e-mails que você recebe”](#os-e-mails-que-voce-recebe)

Após a confirmação do pagamento, chegam três e-mails automáticos:

1. **Acesso às aulas** ([painel.zdg.com.br](https://prismatelecomservicos.com/): a trilha em vídeo, o instalador e os arquivos de atualização.</li>
   <li><strong>Acesso ao Painel do Licenciado</strong> (<a href=)): onde você gerencia a licença. Entre sempre com o e-mail da compra.
2. **Chave de licença:** o código que ativa o Prismabot depois de instalado. Sem ela não é possível usar o sistema, então localize esse e-mail e salve a chave para aplicar após a instalação.

Cuidado

**Cuidados com a chave de licença:**

* Guarde em local seguro. A chave fica **só no e-mail**, não no portal.
* **Não compartilhe:** toda instalação feita com a sua chave aparece na sua conta, no Painel do Licenciado.



Nota

Não recebeu algum dos e-mails? Verifique a caixa de spam. Se não estiver lá, abra um chamado administrativo em [#### Onde fica cada coisa

[Seção intitulada “Onde fica cada coisa”](#onde-fica-cada-coisa)](https://prismatelecomservicos.com/ pedindo o reenvio.</p></div></aside>
<hr/>
<div class=)

| Onde | Para quê |
| --- | --- |
| **Portal** — [ajuda.zdg.com.br](https://prismatelecomservicos.com/ <td>Aprender em ordem e baixar o instalador e os pacotes de atualização</td> </tr> <tr> <td><strong>Central de ajuda</strong> — <a href=) | Pesquisar a documentação de cada funcionalidade e integração (muitos artigos têm vídeo), erros e o changelog |
| **Painel do Licenciado** — [painel.zdg.com.br](https://painel.zdg.com.br/) | Gerenciar a licença: visão geral, renovação, números, canais, domínios, atividades e o onboarding |
| **Suporte** — [Avisos de novas versões, hotfixes e informações relevantes aos assinantes](https://prismatelecomservicos.com/ <td>Abrir chamado técnico ou administrativo e acompanhar as respostas</td> </tr> <tr> <td><a href=) |
| **Roadmap** — [Os 5 passos até o sistema no ar[Seção intitulada “Os 5 passos até o sistema no ar”](#os-5-passos-ate-o-sistema-no-ar)](https://prismatelecomservicos.com/ <td>Sugerir e votar em funcionalidades</td> </tr> </tbody> </table> <p>Regra prática: aprenda o básico nas aulas do portal e, quando precisar de algo específico, pesquise aqui na central. O Painel do Licenciado funciona por fora da instalação, então você consegue gerenciar a licença mesmo com o servidor fora do ar.</p> <hr/> <div class=) |

**Passo 1 — Comece por aqui**

É este guia (e a aula 0.1 do portal). Siga as aulas do portal na ordem: elas foram montadas como uma trilha.

---

**Passo 2 — Prepare o ambiente**

Você vai precisar de:

* Uma servidor em nuvem com no mínimo **4 vCPUs, 16 GB de RAM e 200 GB de SSD**, com **Ubuntu 24.04 LTS sem painel** e arquitetura AMD, de preferência no Brasil.
* Dois subdomínios do **tipo A** apontados para o IP da servidor em nuvem: um para o sistema (ex.: `app.`) e outro para a API (ex.: `api.`). Se usa Cloudflare, deixe a nuvem **cinza** (sem proxy).

O passo a passo completo está em:

---

**Passo 3 — Instale o Prismabot**

Há dois caminhos:

* **Agendar com a nossa equipe:** abra um chamado em [Nota

  Se você nunca acessou um servidor por SSH, o agendamento é o caminho mais tranquilo. Nos dois casos a instalação segue o modelo padrão suportado pela Prisma Telecom. Instalação em Docker não faz parte do suporte.

  ---

  **Passo 4 — Ative a licença**

  Após a instalação, o sistema funciona, mas ainda sem licença ativa. Para ativar:

  1. Acesse o painel com o usuário **Super Admin**.
  2. No menu lateral, vá em **Tenants e Licenciamento → Assinatura**.
  3. Insira a **chave de licença** recebida por e-mail.
  4. Informe o **domínio principal** da instalação (o mesmo subdomínio do sistema configurado no Passo 2).
  5. Salve para concluir a ativação.

  Cuidado

  O domínio informado na ativação deve ser **exatamente o mesmo** da instalação. Domínio diferente impede a ativação da licença.



  Atenção

  Logo após a instalação, **troque as senhas padrão**. O passo a passo está em Manutenção e Segurança.



  ---

  **Passo 5 — Leia as diretrizes da plataforma**

  Antes de colocar clientes no sistema, leia três páginas:

  + [Manutenção e Segurança: ações obrigatórias de segurança pós-instalação, firewall e backups](/diretrizes-e-politicas/manutencao-e-seguranca)
  + [Política de Suporte Técnico: canais, horários, prazos e o que está incluso no suporte](/diretrizes-e-politicas/politica-de-suporte-tecnico)
  + [Termos e Condições de Uso e Licenciamento](/diretrizes-e-politicas/termos-e-condicoes-gerais-de-uso-e-licenciamento)

  ---

  #### Importante: duas datas diferentes

  [Seção intitulada “Importante: duas datas diferentes”](#importante-duas-datas-diferentes)

  | Data | O que é | Quando vence |
  | --- | --- | --- |
  | **Validade da licença** | Sua assinatura anual | Você renova a assinatura |
  | **Validade da versão** | O prazo de vida da versão instalada | O sistema **para**, mesmo com a licença em dia. É preciso atualizar |

  Na prática: **atualize o Prismabot pelo menos duas vezes por ano**. O aviso de cada versão nova sai no canal do Telegram. Veja mais em Gerenciar Licença Prismabot.

  ---](https://prismatelecomservicos.com/ com o assunto <strong>“Agendar instalação”</strong> e envie os dados da servidor em nuvem e do domínio. O prazo é de <strong>2 a 5 dias úteis</strong> depois que os dados estiverem completos e corretos.</li>
  <li><strong>Instalar você mesmo:</strong> com o instalador automático, disponível no portal. Leva poucos minutos se o ambiente estiver certo.</li>
  </ul>
  <aside aria-label=)

## Próximos passos

* [Pré-requisitos de instalação e utilização→](/diretrizes-e-politicas/pre-requisitos-de-instalacao-e-utilizacao)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Como preparar o ambiente para instalar o Prismabot→](/primeiro-acesso/onboarding-novos-assinantes/1.-preparar-ambiente)
* [Pré-requisitos de instalação e utilização→](/diretrizes-e-politicas/pre-requisitos-de-instalacao-e-utilizacao)
* [Testar o Prismabot na demonstração→](/como-funciona-o-z-pro/como-testar-o-z-pro-na-demonstracao-gratuita)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()