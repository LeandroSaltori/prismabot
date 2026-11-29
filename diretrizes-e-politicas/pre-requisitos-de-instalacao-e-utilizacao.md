Copiar

Nesta página

1. [Diretrizes e Políticas](/diretrizes-e-politicas)

# Pré-requisitos de instalação e utilização

Especificações mínimas de servidor em nuvem, sistema operacional (Ubuntu), RAM, vCPU, domínio e navegador para instalar e usar o Prismabot.

#### Requisitos do Servidor (servidor em nuvem)

A servidor em nuvem onde o sistema será instalado deve atender às seguintes especificações mínimas:

Recurso

Requisito mínimo

**Memória RAM**

16 GB ou mais

**Processador**

4 vCPUs ou mais (arquitetura AMD ou Intel x86-64)

**Armazenamento**

SSD ou NVMe a partir de 200 GB

**Latência**

50 ms ou menos

**Sistema operacional**

Ubuntu 24.04 LTS (recomendado), 22.04 LTS ou 26.04 LTS, instalação limpa, sem painel

O pleno funcionamento do sistema está condicionado ao atendimento dessas especificações. Ambientes subdimensionados ou fora das especificações não recebem diagnóstico de performance pelo suporte técnico.

**Ubuntu 20.04 não é mais suportado.** Se o seu servidor ainda usa essa versão, reinstale com o Ubuntu 24.04 LTS antes de instalar o Prismabot.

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

Recomendamos datacenter brasileiro para garantir baixa latência e melhor experiência para os usuários.

---

#### Requisitos de domínio

O Prismabot utiliza **dois subdomínios** do seu domínio, um para o front-end (ex.: `app.suaempresa.com.br`) e outro para o back-end (ex.: `api.suaempresa.com.br`).

* Os dois devem ter um registro do **tipo A** apontando para o IP da servidor em nuvem.
* Se você usa Cloudflare, o proxy deve ficar **desativado** (nuvem cinza).
* O domínio raiz deve estar liberado no [Painel do Licenciado](https://painel.zdg.com.br/), aba **Domínios**.

Para registrar um domínio `.com.br`, acesse [registro.br](https://registro.br/). O passo a passo completo de servidor em nuvem e DNS está em Como preparar o ambiente para instalar o Prismabot.

---

#### Escalabilidade e projeção de consumo de recursos

O Prismabot não possui limite de canais ou usuários na licença: a capacidade de escalar depende diretamente dos recursos do servidor.

**Consumo médio de memória RAM**

Tipo de canal / conexão

Consumo médio

Canais WABA

até 100 MB por canal

**Por usuário logado (atendente)**

100 a 150 MB

Esses valores são uma projeção média e podem variar conforme a intensidade de uso. Monitore o consumo do servidor à medida que a operação cresce: alta utilização de RAM/CPU indica que é hora de fazer upgrade no plano de servidor em nuvem.

---

#### Requisitos da máquina do usuário (atendente)

Para acessar o painel do Prismabot, a máquina de cada atendente deve atender aos requisitos abaixo:

* **Memória RAM:** 8 GB ou mais
* **Processador:** Intel i5 ou equivalente
* **Conexão:** internet rápida e estável
* **Navegador e sistema operacional:** mantenha ambos atualizados para garantir segurança e compatibilidade

---

#### Versões suportadas da API WhatsApp

* WhatsApp Business Platform (Cloud API / Graph API) v24.0 ou superior

---

#### Manutenção e segurança do servidor

A gestão, segurança e manutenção do servidor são de responsabilidade do assinante. Veja as ações obrigatórias após a instalação:

[AnteriorDiretrizes e Políticas](/diretrizes-e-politicas)[PróximoPolítica de Suporte Técnico](/diretrizes-e-politicas/politica-de-suporte-tecnico)

Atualizado há 1 dia

Isto foi útil?