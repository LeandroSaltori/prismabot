Antes de instalar

# Pré-requisitos de instalação e utilização

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Superadmin
* Atualizado em 27/11/2026

#### Requisitos do Servidor (servidor em nuvem)

[Seção intitulada “Requisitos do Servidor (servidor em nuvem)”](#requisitos-do-servidor-servidor em nuvem)

A servidor em nuvem onde o sistema será instalado deve atender às seguintes especificações mínimas:

| Recurso | Requisito mínimo |
| --- | --- |
| **Memória RAM** | 16 GB ou mais |
| **Processador** | 4 vCPUs ou mais (arquitetura AMD ou Intel x86-64) |
| **Armazenamento** | SSD ou NVMe a partir de 200 GB |
| **Latência** | 50 ms ou menos |
| **Sistema operacional** | Ubuntu 24.04 LTS (recomendado), 22.04 LTS ou 26.04 LTS, instalação limpa, sem painel |

Cuidado

O pleno funcionamento do sistema está condicionado ao atendimento dessas especificações. Ambientes subdimensionados ou fora das especificações não recebem diagnóstico de performance pelo suporte técnico.



Cuidado

**Ubuntu 20.04 não é mais suportado.** Se o seu servidor ainda usa essa versão, reinstale com o Ubuntu 24.04 LTS antes de instalar o Prismabot.



Nota

Os requisitos desta página valem para a **instalação padrão em PM2 (modo fork)**. Para instalar via Docker (containers), veja o Guia para Instalação com Docker.

**Provedores de servidor em nuvem recomendados**

**Brasil:**

* [Hostinger](https://zdg.dev.br/servidor em nuvem-hostinger): use o cupom **Prisma Telecom** para 10% de desconto
* [HostGator](https://www.hostgator.com.br/servidor-servidor em nuvem)

**Internacional (avalie a latência antes de contratar):**

* [Hetzner](https://www.hetzner.com/)
* [DigitalOcean](https://www.digitalocean.com/)
* [AWS](https://aws.amazon.com/)
* [OVHcloud](https://www.ovhcloud.com/pt/)

Nota

Recomendamos datacenter brasileiro para garantir baixa latência e melhor experiência para os usuários.



---

#### Requisitos de domínio

[Seção intitulada “Requisitos de domínio”](#requisitos-de-dominio)

O Prismabot utiliza **dois subdomínios** do seu domínio, um para o front-end (ex.: `app.suaempresa.com.br`) e outro para o back-end (ex.: `api.suaempresa.com.br`).

* Os dois devem ter um registro do **tipo A** apontando para o IP da servidor em nuvem.
* Se você usa Cloudflare, o proxy deve ficar **desativado** (nuvem cinza).
* O domínio raiz deve estar liberado no [Painel do Licenciado](https://painel.zdg.com.br/), aba **Domínios**.

Para registrar um domínio `.com.br`, acesse [registro.br](https://registro.br/). O passo a passo completo de servidor em nuvem e DNS está em Como preparar o ambiente para instalar o Prismabot.

---

#### Escalabilidade e projeção de consumo de recursos

[Seção intitulada “Escalabilidade e projeção de consumo de recursos”](#escalabilidade-e-projecao-de-consumo-de-recursos)

O Prismabot não possui limite de canais ou usuários na licença: a capacidade de escalar depende diretamente dos recursos do servidor.

**Consumo médio de memória RAM**

| Tipo de canal / conexão | Consumo médio |
| --- | --- |
| Canais WABA | até 100 MB por canal |
| **Por usuário logado (atendente)** | 100 a 150 MB |

Nota

Esses valores são uma projeção média e podem variar conforme a intensidade de uso. Monitore o consumo do servidor à medida que a operação cresce: alta utilização de RAM/CPU indica que é hora de fazer upgrade no plano de servidor em nuvem.



---

#### Requisitos da máquina do usuário (atendente)

[Seção intitulada “Requisitos da máquina do usuário (atendente)”](#requisitos-da-maquina-do-usuario-atendente)

Para acessar o painel do Prismabot, a máquina de cada atendente deve atender aos requisitos abaixo:

* **Memória RAM:** 8 GB ou mais
* **Processador:** Intel i5 ou equivalente
* **Conexão:** internet rápida e estável
* **Navegador e sistema operacional:** mantenha ambos atualizados para garantir segurança e compatibilidade

---

#### Versões suportadas da API WhatsApp

[Seção intitulada “Versões suportadas da API WhatsApp”](#versoes-suportadas-da-api-whatsapp)

* WhatsApp Business Platform (Cloud API / Graph API) v24.0 ou superior

---

#### Manutenção e segurança do servidor

[Seção intitulada “Manutenção e segurança do servidor”](#manutencao-e-seguranca-do-servidor)

A gestão, segurança e manutenção do servidor são de responsabilidade do assinante. Veja as ações obrigatórias após a instalação:

## Próximos passos

* [Como preparar o ambiente para instalar o Prismabot→](/primeiro-acesso/onboarding-novos-assinantes/1.-preparar-ambiente)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Visão geral da instalação→](/primeiro-acesso/onboarding-novos-assinantes)
* [Como preparar o ambiente para instalar o Prismabot→](/primeiro-acesso/onboarding-novos-assinantes/1.-preparar-ambiente)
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