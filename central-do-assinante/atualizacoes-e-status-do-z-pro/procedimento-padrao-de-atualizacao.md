Atualizações

# Procedimento Padrão de Atualização

Copiar página

**Copiar como Markdown**Para colar no seu assistente de IA**Ver como Markdown**A versão em texto que as IAs leem**Abrir no ChatGPT**Fazer perguntas sobre esta página**Abrir no Claude**Fazer perguntas sobre esta página

* Para Superadmin
* Atualizado em 03/07/2026

Manter o Prismabot atualizado garante segurança, estabilidade e acesso às novas funcionalidades. Este guia cobre os dois métodos disponíveis: atualização automática (recomendada para a maioria) e atualização manual (para ambientes com customizações).

Antes de iniciar, leia as notas da nova versão no Changelog para verificar se há **Breaking Changes** ou ações manuais necessárias.

[Changelog (4.0.x última versão)](/central-do-assinante/atualizacoes-e-status-do-z-pro/changelog-4.0.x-ultima-versao)

---

### Versões disponíveis para download

[Seção intitulada “Versões disponíveis para download”](#versoes-disponiveis-para-download)

O Prismabot é distribuído em duas versões:

| Versão | Para quem | Quando usar |
| --- | --- | --- |
| **Homolog** | Operação padrão | Versão estável, recomendada para a maioria das instalações. Passou pela homologação antes do lançamento |
| **Hotfix** | Quem precisa de correções recentes | Contém correções e melhorias lançadas nos últimos dias. Mais recente que a Homolog, mas com ciclo de testes mais curto |

Os pacotes de download estão disponíveis na área de membros:

[Cuidado

O pacote de instalação/atualização (`zpro_passaporte_shell`) é de uso exclusivo do assinante. É proibido compartilhá-lo em grupos ou com terceiros.

---

### Passo 1 — Backup (obrigatório antes de qualquer atualização)

[Seção intitulada “Passo 1 — Backup (obrigatório antes de qualquer atualização)”](#passo-1-backup-obrigatorio-antes-de-qualquer-atualizacao)

Atenção

**Faça um snapshot do servidor antes de continuar.**

Acesse o painel do seu provedor de servidor em nuvem e crie um snapshot completo do servidor. Essa é a única garantia de reverter o sistema ao estado anterior em caso de falha durante a atualização. Não prossiga sem um backup recente.



---

### Método 1 — Atualização automática via terminal

[Seção intitulada “Método 1 — Atualização automática via terminal”](#metodo-1-atualizacao-automatica-via-terminal)

Recomendado para a maioria das instalações. Um script cuida de todo o processo automaticamente.

Nota

O vídeo completo desta aula está disponível no [#### Pré-requisitos

[Seção intitulada “Pré-requisitos”](#pre-requisitos)](https://prismatelecomservicos.com/ do assinante</a>.</p></div></aside>
<div class=)

1. Faça o download do pacote da versão desejada (Homolog ou Hotfix) na área de membros
2. Descompacte o arquivo `.zip` no seu computador

#### Passo 2 — Upload e substituição dos arquivos

[Seção intitulada “Passo 2 — Upload e substituição dos arquivos”](#passo-2-upload-e-substituicao-dos-arquivos)

1. Conecte-se ao servidor via **SFTP** (usando Bitvise ou outro cliente)
2. Envie a pasta `zpro_passaporte_shell` descompactada para o diretório `/root` do servidor
3. **Substitua completamente** a pasta antiga e todos os seus arquivos

#### Passo 3 — Execute o atualizador via SSH

[Seção intitulada “Passo 3 — Execute o atualizador via SSH”](#passo-3-execute-o-atualizador-via-ssh)

Conecte-se ao servidor via SSH e execute os comandos em ordem:

Janela do terminal

```
sudo chmod +x ./zpro_passaporte_shell/zpro



cd ./zpro_passaporte_shell



sudo ./zpro
```

No menu interativo que aparecer, pressione `2` + `Enter` para selecionar **“Atualizar instância primária”**.

O script executará o processo completo de atualização. Ao final, o terminal confirmará a conclusão e o sistema estará na versão mais recente.

---

### Método 2 — Atualização manual via terminal

[Seção intitulada “Método 2 — Atualização manual via terminal”](#metodo-2-atualizacao-manual-via-terminal)

Para usuários com instalações customizadas ou que realizaram a instalação com parâmetros diferentes do auto-instalador padrão.

Atenção

**Faça o snapshot antes de iniciar** (ver Passo 1). A atualização manual envolve substituição de arquivos e alterações no banco de dados — sem backup, não há como reverter em caso de erro.



Nota

O vídeo completo desta aula está disponível no [#### Passo 2 — Acesso e preparação do ambiente

[Seção intitulada “Passo 2 — Acesso e preparação do ambiente”](#passo-2-acesso-e-preparacao-do-ambiente)](https://prismatelecomservicos.com/ do assinante</a>.</p></div></aside>
<div class=)

Acesse o servidor via SSH com o usuário da aplicação (geralmente `deployzdg`) e navegue até o diretório raiz da instalação do Prismabot.

#### Passo 3 — Upload e substituição do frontend

[Seção intitulada “Passo 3 — Upload e substituição do frontend”](#passo-3-upload-e-substituicao-do-frontend)

1. Faça upload do pacote de atualização (`update.zip`) para a raiz da instalação
2. Renomeie a pasta do frontend atual para preservar o backup local:

Janela do terminal

```
mv frontend frontend_old
```

3. Extraia o novo pacote:

Janela do terminal

```
unzip update.zip
```

#### Passo 4 — Configuração do novo frontend (Next.js)

[Seção intitulada “Passo 4 — Configuração do novo frontend (Next.js)”](#passo-4-configuracao-do-novo-frontend-next.js)

1. Acesse o novo diretório do frontend
2. Identifique a porta de execução no arquivo `server.js`
3. Crie o arquivo de variáveis de ambiente:

Janela do terminal

```
cp .env.example .env.local
```

4. Edite `.env.local` e configure a URL da API, a porta identificada e demais variáveis necessárias

#### Passo 5 — Build do frontend

[Seção intitulada “Passo 5 — Build do frontend”](#passo-5-build-do-frontend)

Janela do terminal

```
npm install



npm run build
```

Cuidado

O `npm run build` exige processamento intenso. Verifique se a servidor em nuvem tem RAM e swap adequados — memória insuficiente pode interromper o build por travamento.

#### Passo 6 — Atualização dos serviços no PM2

[Seção intitulada “Passo 6 — Atualização dos serviços no PM2”](#passo-6-atualizacao-dos-servicos-no-pm2)

Janela do terminal

```
pm2 list
```

1. Identifique e remova o processo do frontend antigo (Vue):

Janela do terminal

```
pm2 delete [nome_ou_id_do_processo_antigo]
```

2. Inicie o novo frontend conforme as diretrizes da nova versão
3. Salve as configurações:

Janela do terminal

```
pm2 save
```

#### Passo 7 — Atualização do backend e banco de dados

[Seção intitulada “Passo 7 — Atualização do backend e banco de dados”](#passo-7-atualizacao-do-backend-e-banco-de-dados)

1. Acesse o diretório do backend
2. Instale as dependências:

Janela do terminal

```
npm install
```

3. Execute as migrações e seeders do banco de dados:

Janela do terminal

```
npx sequelize db:migrate



npx sequelize db:seed:all
```

4. Reinicie o backend:

Janela do terminal

```
pm2 restart [nome_ou_id_do_backend]
```

#### Passo 8 — Validação e limpeza

[Seção intitulada “Passo 8 — Validação e limpeza”](#passo-8-validacao-e-limpeza)

1. Acesse o painel pelo navegador e verifique:
   * A nova interface carregou corretamente
   * Os canais estão respondendo
2. Após confirmar o pleno funcionamento, remova os arquivos temporários:

Janela do terminal

```
rm update.zip



rm -rf frontend_old
```](https://prismatelecomservicos.com/ do assinante → Módulo de Instalação</strong></a></p>
<aside aria-label=)

Esta página ajudou?

SimNão

O que faltou nesta página? (opcional)

Não envie senhas nem dados de acesso. Para um problema no seu sistema, abra um chamado em suporte.zdg.com.br.

Enviar

Obrigado pelo retorno.

Não resolveu? [Abra um chamado no suporte](https://prismatelecomservicos.com/ rel=) e conte o que você tentou.

## Documentação complementar

* [Validade das versões→](/central-do-assinante/atualizacoes-e-status-do-z-pro/changelog-4.0.x-ultima-versao/validade-das-versoes)
* [Changelog (4.0.x última versão)→](/central-do-assinante/atualizacoes-e-status-do-z-pro/changelog-4.0.x-ultima-versao)
* [Atualizações e Status do Prismabot→](/central-do-assinante/atualizacoes-e-status-do-z-pro)
Perguntar à IA

## Perguntar à IA

Nova conversa

Pergunte sobre instalação, configuração ou uso do Prismabot. A resposta vem dos artigos desta central, com o link de cada um.

* Como atualizo o Prismabot para a versão nova?
* Como conectar o WhatsApp pela API Oficial?
* Como criar um chatbot com menu de departamentos?

Respostas geradas por IA a partir dos artigos da central. Confira no artigo citado. Não envie senhas nem dados de acesso.

![]()