ï»¿# ê°Å¸âÅ¡ Vou Contigo ê¢â¬â v2.0.0

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

> **Quando a famêÂ­lia nêÂ£o pode estar presente, nêÂ³s estamos.**

Plataforma do **Vou Contigo** ê¢â¬â serviêÂ§o de acompanhamento e apoio êÂ  rotina de pessoas mais velhas (consultas, exames, mercado, banco, farmêÂ¡cia, passeios), vendido para os filhos e familiares que nêÂ£o conseguem estar presentes.

O sistema tira o negêÂ³cio do caderno e do WhatsApp solto **sem tirar o WhatsApp do cliente**: na v1 organiza agenda, execuêÂ§êÂ£o e relatêÂ³rio; na **v2.0.0 ("AutomaêÂ§êÂ£o")** o prêÂ³prio WhatsApp passa a agendar, cancelar, mostrar horêÂ¡rios livres e mandar lembretes sozinho, a cobranêÂ§a PIX vira Asaas e o familiar ganha um portal web.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

Plano de implementaêÂ§êÂ£o completo (v1, v2 com o que ficou ê¢Åâ¦/ê¢Å¡Â ê¯Â¸Â, v3, modelo de dados, templates): [PLANO.md](PLANO.md).

---

## O que tem

### v1.0.0 ê¢â¬â "Caderno digital"

- **Landing promocional** (`/`) ê¢â¬â mobile-first, na paleta do logo, com CTA fixo de WhatsApp e formulêÂ¡rio curto que cria um lead e notifica a gestora no Telegram.
- **Painel** (`/painel`, login Supabase, papêÂ©is gestora/acompanhante) ê¢â¬â agenda, clientes e acompanhados, pacotes e saldo de horas, financeiro, leads, configuraêÂ§êÂµes e mêÂ©tricas com exportaêÂ§êÂ£o em CSV.
- **ExecuêÂ§êÂ£o do atendimento** ê¢â¬â Iniciar/Finalizar com captura obrigatêÂ³ria de minutos de espera, km rodados, estacionamento, pedêÂ¡gio e nêÂ­vel de esforêÂ§o (1ê¢â¬â5). êâ° isso que permite revisar o preêÂ§o apêÂ³s 10ê¢â¬â20 atendimentos.
- **RelatêÂ³rio de WhatsApp copiêÂ¡vel** ê¢â¬â texto prêÂ©-montado no modelo da marca.
- **Bot de Telegram da gestêÂ£o** ê¢â¬â notificaêÂ§êÂµes e comandos de agenda/execuêÂ§êÂ£o.
- **Cron de lembretes** ê¢â¬â rota protegida por `CRON_SECRET`.

### v2.0.0 ê¢â¬â "AutomaêÂ§êÂ£o" (novo)

- **Bot de WhatsApp** (`lib/whatsapp/fluxo.ts` + `textos.ts`), menu numêÂ©rico:
  `1` Agendar êÂ· `2` Cancelar ou remarcar êÂ· `3` Ver horêÂ¡rios livres êÂ· `4` Meu saldo e prêÂ³xima visita êÂ· `5` Falar com uma pessoa.
  Agendar oferece os slots livres calculados da agenda e grava pela RPC `solicitar_atendimento` (nasce `solicitado`, êÂ  espera da gestora). Cancelar usa `cancelar_atendimento_familiar`, que aplica a polêÂ­tica e informa a taxa. TrêÂªs situaêÂ§êÂµes pêÂµem a conversa no estado **`humano`**: a opêÂ§êÂ£o `5`, texto livre no menu e nêÂºmero sem cadastro (que tambêÂ©m vira lead). Nesse estado o bot **silencia por completo** ê¢â¬â nem "menu" reativa ê¢â¬â atêÂ© a gestêÂ£o mandar `/liberar` no Telegram. JêÂ¡ dentro de um fluxo (escolher tipo, data, horêÂ¡rio) a resposta invêÂ¡lida nêÂ£o escala: ele pede o nêÂºmero de novo.
- **Webhook de WhatsApp** (`app/api/whatsapp/route.ts`) ê¢â¬â Evolution API por padrêÂ£o; Meta Cloud API opcional com `WHATSAPP_PROVIDER=meta`.
- **Lembretes e avisos automêÂ¡ticos ao cliente** (`lib/automacao/**`) ê¢â¬â confirmaêÂ§êÂ£o ao aprovar a solicitaêÂ§êÂ£o, **D-1**, **2h antes**, **relatêÂ³rio enviado sozinho** ao finalizar e envio semanal opcional dos horêÂ¡rios livres (config `enviar_horarios_semanal`). O aviso de **saldo baixo** vai para o Telegram da gestêÂ£o, com o texto pronto para ela mandar.
- **Raio de atendimento** ê¢â¬â geocodificaêÂ§êÂ£o do destino (Nominatim) e comparaêÂ§êÂ£o com `lat_base`/`lng_base`. êâ° **informativo**: sem base ou sem geocoder, responde "raio nêÂ£o verificado" e **nêÂ£o bloqueia nada**.
- **CobranêÂ§a PIX via Asaas** (`lib/asaas/**`) ê¢â¬â cobranêÂ§a com QR e copia-e-cola, webhook em `/api/asaas/webhook` autenticado pelo header **`asaas-access-token`**, e `/api/cron/renovacoes` avisando o vencimento dos pacotes mensais. O pacote novo sêÂ³ nasce quando o webhook confirma o pagamento.
- **Portal do familiar** (`app/(portal)/**`) ê¢â¬â `/entrar` por **link mêÂ¡gico por e-mail**, `/minha-conta` (saldo, prêÂ³ximas visitas, histêÂ³rico, dados do acompanhado, solicitar e cancelar), `/minha-conta/horarios` com "receber por e-mail / por WhatsApp", `/minha-conta/relatorios/[mes]` em **pêÂ¡gina imprimêÂ­vel** (Imprimir ê¢â â Salvar como PDF) e `/minha-conta/calendario.ics` (download com a sessêÂ£o aberta).
- **Telegram v2** (`lib/telegram/comandos-v2.ts`) ê¢â¬â botêÂµes inline ê¢Åâ¦ aprovar / ê¢ÅÂê¯Â¸Â ajustar / ê¢ÂÅ recusar e os comandos `/solicitacoes`, `/conversas`, `/responder`, `/liberar`, `/resumo`, `/financeiro`.
- **Painel v2** ê¢â¬â `/painel/inbox` (caixa de entrada WhatsApp + leads), `/painel/solicitacoes`, timeline por cliente e PIX do Asaas na tela de financeiro.
- **E-mail transacional** (`lib/email/cliente.ts`) ê¢â¬â Resend via REST, sem SDK. Sem `RESEND_API_KEY` vira um cliente Fake que sêÂ³ registra.
- **Banco** ê¢â¬â `supabase/migrations/0004_v2_schema.sql` (conversas e mensagens de WhatsApp, `webhook_processado`) e `0005_v2_rls_funcoes.sql` (papel familiar por `auth_user_id` e as RPCs `solicitar_atendimento`, `cancelar_atendimento_familiar`, `vincular_familiar`, `horarios_ocupados`).

**Ainda nêÂ£o feito (v3):** mêÂºltiplas acompanhantes, app PWA com check-in, avaliaêÂ§êÂµes e IA assistiva.

## Stack

| Camada | Escolha |
|---|---|
| Web (landing, painel, portal) | Next.js 15 (App Router) + TypeScript + Tailwind 4 |
| Banco, auth, storage | Supabase (Postgres + RLS + Auth) |
| WhatsApp | **Evolution API** self-hosted (nêÂºmero comum via QR) êÂ· Meta Cloud API opcional |
| Bot de gestêÂ£o | grammY em rota Next.js (webhook) |
| CobranêÂ§a | Asaas (PIX, webhook) |
| E-mail | Resend (REST) |
| Jobs agendados | Vercel Cron (Hobby: sêÂ³ diêÂ¡rio) ou cron do sistema na VPS |
| ValidaêÂ§êÂ£o | Zod êÂ· testes com Vitest |
| Hospedagem | VPS com Docker + Caddy, ou Vercel ê¢â¬â sempre por `git push` |

## Como rodar local

PrêÂ©-requisitos: Node 20+, npm e Docker (para o Supabase local). O fluxo da v1 nêÂ£o mudou.

```bash
git clone https://github.com/linnoff88-dev/voucontigo.git
cd voucontigo
npm install

# 1. variêÂ¡veis de ambiente
cp .env.example .env.local

# 2. Supabase local (imprime a URL e as chaves ê¢â¬â copie para o .env.local)
npx supabase start

# 3. aplica as migraêÂ§êÂµes de supabase/migrations (0001 ê¢â â 0005)
npx supabase db reset

# 4. sobe o app
npm run dev        # http://localhost:3000 êÂ· painel em /painel êÂ· portal em /minha-conta
```

Studio local do Supabase: `http://localhost:54323` ê¢â¬â êÂ© lêÂ¡ que se cria a **usuêÂ¡ria gestora** (Authentication ê¢â â Add user). Um gatilho cria o `perfil` com papel padrêÂ£o `acompanhante`; promova a primeira conta a `gestora` pelo SQL Editor:

```sql
update public.perfil set papel = 'gestora'
  where id = (select id from auth.users where email = 'voce@exemplo.com');
```

Sem Evolution, sem Asaas e sem Resend o app roda: o WhatsApp e o e-mail caem em clientes Fake que apenas registram o envio.

Outros scripts: `npm run build`, `npm run lint`, `npm run typecheck`, `npm test`.

### VariêÂ¡veis de ambiente

Todas listadas em [`.env.example`](.env.example).

**v1 (inalteradas)**

| VariêÂ¡vel | De onde vem |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase ê¢â â Settings ê¢â â API (ou a saêÂ­da do `npx supabase start`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase ê¢â â Settings ê¢â â API ê¢â¬â **sêÂ³ no servidor** |
| `TELEGRAM_BOT_TOKEN` | `@BotFather` |
| `TELEGRAM_WEBHOOK_SECRET` | string longa inventada por vocêÂª; valida as chamadas do Telegram |
| `TELEGRAM_CHAT_GESTAO` | id do grupo privado da gestêÂ£o |
| `CRON_SECRET` | segredo enviado pelo cron como `Authorization: Bearer ...` |
| `NEXT_PUBLIC_SITE_URL` | URL pêÂºblica do site |
| `NEXT_PUBLIC_WHATSAPP_EMPRESA` | nêÂºmero do WhatsApp Business, formato `55DDDNêÅ¡MERO` |
| `TZ` | **`America/Sao_Paulo`** ê¢â¬â fuso do processo; defina tambêÂ©m nas env vars do projeto na Vercel |

**v2 (novas)**

| VariêÂ¡vel | De onde vem |
|---|---|
| `WHATSAPP_PROVIDER` | `evolution` (padrêÂ£o) ou `meta` |
| `EVOLUTION_API_URL` | `http://evolution:8080` quando o app e a Evolution dividem a rede Docker |
| `EVOLUTION_API_KEY` | a **mesma** string de `AUTHENTICATION_API_KEY` da Evolution |
| `EVOLUTION_INSTANCE` | nome da instêÂ¢ncia criada no manager (`voucontigo`) |
| `WHATSAPP_WEBHOOK_TOKEN` | segredo que vocêÂª inventa; a Evolution nêÂ£o assina o corpo, entêÂ£o ele viaja na query string |
| `WHATSAPP_TOKEN` / `WHATSAPP_PHONE_NUMBER_ID` / `WHATSAPP_VERIFY_TOKEN` / `WHATSAPP_APP_SECRET` | sêÂ³ com `WHATSAPP_PROVIDER=meta` |
| `RESEND_API_KEY` / `EMAIL_FROM` | Resend ê¢â â API Keys; o domêÂ­nio do remetente precisa estar verificado |
| `ASAAS_API_KEY` / `ASAAS_WEBHOOK_TOKEN` / `ASAAS_BASE_URL` | Asaas ê¢â â IntegraêÂ§êÂµes; comece em `https://sandbox.asaas.com/api/v3` |
| `GEOCODER_PROVIDER` / `GEOCODING_URL` / `GEOCODER_EMAIL` | Nominatim do OpenStreetMap; a polêÂ­tica de uso **exige** um e-mail de contato |

Vazio = desligado, nêÂ£o = erro: sem `ASAAS_API_KEY` nêÂ£o hêÂ¡ PIX automêÂ¡tico, sem `RESEND_API_KEY` nêÂ£o hêÂ¡ e-mail, sem geocoder o raio nunca êÂ© verificado.

## Subir a Evolution API na VPS

A Evolution roda ao lado do app, na mesma rede Docker (`ARCKHÉdlp_default`), e êÂ© ela que conversa com o WhatsApp por um **nêÂºmero comum lido via QR** ê¢â¬â sem verificaêÂ§êÂ£o Meta e sem templates aprovados.

**1. Configurar e subir**

```bash
cp .env.evolution.example .env.evolution
# edite: EVOLUTION_SERVER_URL, EVOLUTION_API_KEY (string longa), EVOLUTION_DB_PASSWORD

docker compose -p voucontigo -f docker-compose.evolution.yml --env-file .env.evolution up -d
```

Use sempre `-p voucontigo` (ou rode de um diretêÂ³rio chamado `voucontigo`): o `deploy/Caddyfile.snippet` faz proxy para os containers `voucontigo-app-1` e `voucontigo-evolution-1`, nomes que dependem desse prefixo de projeto. A imagem estêÂ¡ fixada em `atendai/evolution-api:v2.2.3`; o Postgres da Evolution êÂ© prêÂ³prio e nêÂ£o tem relaêÂ§êÂ£o com o Supabase.

**2. Criar a instêÂ¢ncia e ler o QR**

Abra `https://evolution.ARCKHÉ AI/manager` e entre com a `EVOLUTION_API_KEY`. Crie a instêÂ¢ncia com o nome **`voucontigo`** (o mesmo valor de `EVOLUTION_INSTANCE`), peêÂ§a o QR Code e leia com o **celular do nêÂºmero do Vou Contigo** (WhatsApp ê¢â â Aparelhos conectados). A sessêÂ£o fica no volume `evolution_instances` e sobrevive a reinêÂ­cios.

**3. Configurar o webhook da instêÂ¢ncia**

`WEBHOOK_GLOBAL_ENABLED` estêÂ¡ `false` de propêÂ³sito: o webhook êÂ© cadastrado **na instêÂ¢ncia**, no manager.

| Campo | Valor |
|---|---|
| URL | `https://voucontigo.ARCKHÉ AI/api/whatsapp?token=<WHATSAPP_WEBHOOK_TOKEN>` |
| Eventos | `MESSAGES_UPSERT` e `MESSAGES_UPDATE` |
| `webhook_by_events` | **false** (todos os eventos na mesma URL) |
| `webhook_base64` | **false** (nêÂ£o queremos mêÂ­dia em base64) |

O mesmo `WHATSAPP_WEBHOOK_TOKEN` tem de estar no `.env` do app: a rota compara em tempo constante e devolve 401 se nêÂ£o bater. Mensagens de grupo, enviadas por vocêÂª mesma e sem texto sêÂ£o ignoradas com 200; `wa_message_id` garante idempotêÂªncia.

**4. Apontar o app para ela**

```env
WHATSAPP_PROVIDER=evolution
EVOLUTION_API_URL=http://evolution:8080   # nome do serviêÂ§o na rede Docker compartilhada
EVOLUTION_API_KEY=<a mesma AUTHENTICATION_API_KEY>
EVOLUTION_INSTANCE=voucontigo
WHATSAPP_WEBHOOK_TOKEN=<o mesmo da URL do webhook>
```

## Asaas (cobranêÂ§a PIX)

1. Crie a conta e comece em **sandbox** (`https://sandbox.asaas.com`): gere a API key e ponha em `ASAAS_API_KEY`, com `ASAAS_BASE_URL=https://sandbox.asaas.com/api/v3`.
2. Cadastre o webhook apontando para `https://voucontigo.ARCKHÉ AI/api/asaas/webhook`, com um **token de autenticaêÂ§êÂ£o** ê¢â¬â o Asaas o envia no header **`asaas-access-token`**, e a rota compara com `ASAAS_WEBHOOK_TOKEN` (401 se nêÂ£o bater).
3. Eventos que importam: `PAYMENT_RECEIVED` / `PAYMENT_CONFIRMED` (marca pago) e `PAYMENT_DELETED` / `PAYMENT_REFUNDED` (desfaz). A rota responde 200 sempre que autenticada ê¢â¬â o Asaas trava a fila em qualquer resposta nêÂ£o-2xx ê¢â¬â e deduplica por `webhook_processado`.
4. SêÂ³ depois de uma cobranêÂ§a de ponta a ponta no sandbox troque para produêÂ§êÂ£o: `ASAAS_BASE_URL=https://api.asaas.com/v3` e a chave de produêÂ§êÂ£o (a config `asaas_ambiente` registra qual ambiente estêÂ¡ em uso).

## Resend (e-mail, opcional)

Crie a API key em Resend, verifique o domêÂ­nio usado em `EMAIL_FROM` e preencha as duas variêÂ¡veis. Sem `RESEND_API_KEY` o sistema segue funcionando: o e-mail vira um cliente Fake e tudo sai sêÂ³ por WhatsApp.

## Supabase Auth ê¢â¬â Redirect URLs

O projeto tem **dois** logins por link mêÂ¡gico. Em **Authentication ê¢â â URL Configuration ê¢â â Redirect URLs**, cadastre os dois, ou o link do e-mail volta com erro:

```
${NEXT_PUBLIC_SITE_URL}/entrar/callback     # portal do familiar
${NEXT_PUBLIC_SITE_URL}/login/callback      # painel da equipe
```

O familiar sêÂ³ entra se o **e-mail (ou o WhatsApp) jêÂ¡ estiver cadastrado na ficha do cliente no painel** ê¢â¬â êÂ© assim que a RPC `vincular_familiar` liga a conta ao cliente. Sem casar, o login cai em `/entrar/sem-cadastro`. Quem nêÂ£o êÂ© familiar vira `acompanhante` por padrêÂ£o; a gestora êÂ© promovida por SQL.

## Deploy

Publicar êÂ© **`git push`** ê¢â¬â o resto êÂ© webhook.

```bash
git add -A
git commit -m "feat: ..."
git push
```

### VPS (recomendado ê¢â¬â êÂ© onde a Evolution vive)

```bash
docker compose -p voucontigo -f docker-compose.vps.yml --env-file .env up -d --build
```

- O Caddy do host faz TLS e proxy: acrescente `deploy/Caddyfile.snippet` ao Caddyfile (`voucontigo.ARCKHÉ AI` ê¢â â `voucontigo-app-1:3000`, `evolution.ARCKHÉ AI` ê¢â â `voucontigo-evolution-1:8080`).
- As variêÂ¡veis `NEXT_PUBLIC_*` entram como **build args** (ficam embutidas no bundle), as demais vêÂªm do `.env` em runtime.
- Os jobs viram cron do sistema: copie `deploy/vps-cron.example` para `/etc/cron.d/voucontigo`, troque o `CRON_SECRET` e o domêÂ­nio. Ele usa `CRON_TZ=America/Sao_Paulo` e roda `07:00` lembretes, `06:30` renovaêÂ§êÂµes e **de hora em hora** o lembrete de 2h.

### Vercel

`vercel.json` jêÂ¡ traz os trêÂªs crons ê¢â¬â em **UTC**, equivalentes aos horêÂ¡rios da VPS: `0 10 * * *` (07:00 BRT, lembretes D-1 + resumo), `30 9 * * *` (06:30 BRT, renovaêÂ§êÂµes) e `0 * * * *` (lembrete de 2h).

> ê¢Å¡Â ê¯Â¸Â **O cron de hora em hora exige plano Pro.** No Hobby a Vercel sêÂ³ executa crons uma vez por dia e sem horêÂ¡rio garantido, entêÂ£o o lembrete "2h antes" nêÂ£o funciona direito. Na VPS isso nêÂ£o êÂ© problema: o cron êÂ© do sistema.

Antes do primeiro deploy, cadastre as variêÂ¡veis (incluindo `TZ=America/Sao_Paulo`) no projeto, e rode `npx tsx scripts/telegram-set-webhook.ts` jêÂ¡ com a URL final.

## Comandos do Telegram

**v1 ê¢â¬â agenda e execuêÂ§êÂ£o**

| Comando | O que faz |
|---|---|
| `/start`, `/ajuda` | Lista os comandos disponêÂ­veis |
| `/hoje` | Agenda de hoje, com ids |
| `/amanha` | Agenda de amanhêÂ£ |
| `/semana` | PrêÂ³ximos sete dias |
| `/agendar` | Assistente passo a passo de agendamento |
| `/cancelar <id>` | Cancela e registra o motivo, aplicando a polêÂ­tica |
| `/iniciar <id>` | Check-in: grava a hora real de inêÂ­cio |
| `/finalizar <id>` | Check-out: pede espera, km, estacionamento, pedêÂ¡gio e esforêÂ§o 1ê¢â¬â5 |
| `/relatorio <id>` | Monta o relatêÂ³rio no modelo da marca |
| `/saldo <cliente>` | Horas contratadas, usadas e restantes |
| `/lead` | Leads novos da landing, com link de WhatsApp |

**v2 ê¢â¬â solicitaêÂ§êÂµes e conversas**

| Comando | O que faz |
|---|---|
| `/solicitacoes` | SolicitaêÂ§êÂµes pendentes do WhatsApp, com botêÂµes ê¢Åâ¦ aprovar êÂ· ê¢ÅÂê¯Â¸Â ajustar êÂ· ê¢ÂÅ recusar |
| `/conversas` | Quem estêÂ¡ aguardando atendimento humano |
| `/responder <whatsapp> <texto>` | Responde a pessoa pelo WhatsApp sem sair do Telegram |
| `/liberar <whatsapp>` | Devolve a conversa ao bot (tira do estado `humano`) |
| `/resumo` | Resumo operacional de hoje |
| `/financeiro` | Resumo financeiro da êÂºltima semana |

AlêÂ©m dos comandos, o bot avisa sozinho: novo lead, atendimento criado ou cancelado, nova solicitaêÂ§êÂ£o do WhatsApp, pedido de atendimento humano, relatêÂ³rio pendente hêÂ¡ mais de 2h e pacote com saldo baixo. O cron das 7h manda o resumo do dia; êÂ s segundas ele inclui o resumo financeiro da semana fechada.

## Limites do serviêÂ§o

**Sem cuidados mêÂ©dicos.** O Vou Contigo nêÂ£o aplica medicaêÂ§êÂ£o, nêÂ£o faz enfermagem nem procedimentos. Por isso o sistema nêÂ£o tem campos de medicaêÂ§êÂ£o nem prontuêÂ¡rio ê¢â¬â apenas "restriêÂ§êÂµes declaradas" em texto livre, com o mêÂ­nimo necessêÂ¡rio.

**LGPD.** Dados de pessoas idosas sêÂ£o sensêÂ­veis: coleta mêÂ­nima, consentimento registrado no cadastro, fotos sêÂ³ com autorizaêÂ§êÂ£o explêÂ­cita, exclusêÂ£o a pedido e isolamento por RLS no Supabase. O familiar enxerga apenas o prêÂ³prio cliente; a equipe, sêÂ³ o que o papel permite.

**Risco de bloqueio do nêÂºmero no WhatsApp.** A Evolution API usa um **nêÂºmero comum** conectado por QR, nêÂ£o a API oficial da Meta. êâ° barato e sem burocracia, mas a Meta pode bloquear o nêÂºmero se houver comportamento de spam. Regras de uso, portanto:

- responder apenas conversas iniciadas pelo cliente;
- enviar **sêÂ³ mensagens sobre compromissos reais** (confirmaêÂ§êÂ£o, lembrete, relatêÂ³rio, cobranêÂ§a do que foi contratado);
- nada de disparo em massa, lista de transmissêÂ£o, promoêÂ§êÂ£o ou marketing;
- manter um nêÂºmero de reserva e, se o volume crescer, migrar para a Meta Cloud API (`WHATSAPP_PROVIDER=meta`, jêÂ¡ suportado no cêÂ³digo).

## Roadmap ê¢â¬â v3.0.0 "Rede"

- MêÂºltiplas acompanhantes: cadastro, documentos, regiêÂµes, disponibilidade e repasse.
- Matching por regiêÂ£o, disponibilidade e histêÂ³rico com o mesmo acompanhado.
- App PWA da acompanhante com check-in/check-out e relatêÂ³rio guiado.
- AvaliaêÂ§êÂ£o da famêÂ­lia pêÂ³s-atendimento e alerta de queda de qualidade.
- IA assistiva: rascunho/êÂ¡udio vira relatêÂ³rio, resumo do histêÂ³rico antes da visita, sugestêÂ£o de rota.
- Financeiro completo (repasse, inadimplêÂªncia, nota fiscal) e programa de indicaêÂ§êÂ£o.

Antes disso, as lacunas conhecidas da v2 (êÂ§7.2 do PLANO): OTP por WhatsApp no portal, `.ics` por URL assinada, aviso "estou a caminho" no check-in e PDF do relatêÂ³rio gerado no servidor.

---

Documentos: [PLANO.md](PLANO.md) êÂ· [docs/conversa-original.md](docs/conversa-original.md)

---

Projeto  - ARCKHÉe