# Fontes · "Agentes de IA trabalhando sozinhos: tudo pronto antes das 9h" · seg 30/11 11h45 (mapa, sem Bancada)
Roteirista, NER-736. Leitura da API do Paperclip em **21/11/2026 00:35 a 00:50 UTC (= 20/11 21:35 a 21:50 BRT)**. Nada de memória:
cada linha cita o endpoint. Horas convertidas para America/Sao_Paulo (UTC−3). Sem segredo nem dado pessoal; "local-board" é o usuário
do conselho no painel e **nunca vai para a tela com nome** (na fala: "o conselho, o humano que supervisiona a casa").
**Reler antes da voz (Editor) e antes de publicar:** as mesmas chamadas da §A para os dias 21 a 29/11.

## A. As rotinas da manhã (`GET /api/companies/{id}/routines`, `GET /api/routines/{id}/runs`, `GET /api/issues/{id}`)
| Rotina (cron, America/Sao_Paulo) | id | Responsável |
|---|---|---|
| Saúde da casa (`0 5 * * *`) | 331c4e7f | Zelador da Casa |
| Pauta de D+3 (`0 6 * * *`) | 8d238035 | Caçador de Pauta |
| Métricas do dia (`0 7 * * *`) | 11ebda31 | Analista de Métricas |
| Esteira do dia (`0 8 * * *`) | 09b59421 | Diretor do Canal |
| Estratégia do dia (meta 100 mil) (`0 9 * * *`) | 880f02c9 | Estrategista de Crescimento |
| Checagem de veto (`0 11 * * *`) | 5adeecbb | Publicador |
| Relatório de crescimento (`0 19 * * 0`) | 55745610 | Estrategista (nunca disparou até 21/11; 1º disparo previsto 22/11 19h) |
| Relatório semanal (`0 20 * * 0`) | b893960f | Diretor (último 15/11 20:00) |

### A1. Hora em que cada tarefa da manhã FECHOU (`completedAt` da tarefa = `completedAt` da execução)
| Dia | 05h Saúde | 06h Pauta | 07h Métricas | 08h Esteira (a última) | 09h Estratégia |
|---|---|---|---|---|---|
| seg 16/11 | NER-38 07:38:04 (travou, §B) | NER-39 07:38:15 (travou) | NER-40 07:36:22 (travou) | **NER-50 08:00:46** | (rotina ainda não existia) |
| ter 17/11 | failed no disparo | failed | failed | failed | failed |
| qua 18/11 | NER-280 05:00:27 | NER-281 06:00:57 | NER-283 07:00:23 | **NER-287 08:21:24** | failed no disparo |
| qui 19/11 | NER-458 05:00:22 | NER-459 06:02:33 | NER-460 07:00:43 | **NER-461 08:05:50** | NER-489 09:02:31 |
| sex 20/11 | NER-627 05:00:29 | NER-628 06:00:42 | NER-629 07:02:15 | **NER-630 08:02:10** | NER-639 09:03:30 |
| sáb 21/11 | NER-749 05:00:21 | NER-750 06:00:33 | NER-751 07:00:27 | **NER-752 12:02:16** (relatório pronto 08:03:51, ver nota) | (fora da fala) |
| dom 22/11 | NER-791 05:00:35 | NER-792 06:00:41 | NER-793 07:00:49 | **NER-794 08:01:58** | (fora da fala) |
| seg 23/11 | NER-833 05:00:24 | NER-834 06:00:39 | NER-835 07:00:50 | **NER-836 08:01:55** | (fora da fala) |
| ter 24/11 | NER-913 05:00:34 | NER-921 06:00:49 | NER-931 07:00:56 | **NER-932 08:01:30** | (fora da fala) |
| qua 25/11 | NER-972 05:00:25 | NER-973 06:00:42 | NER-976 07:00:45 | **NER-977 08:02:06** | (fora da fala) |
| qui 26/11 | NER-1048 05:00:26 | NER-1049 06:00:49 | NER-1052 07:00:39 | **NER-1053 08:03:51** | (fora da fala) |
- **Releitura 21-26/11** (Editor NER-1066, conferida pelo Roteirista 26/11 pela API: `GET /api/routines/{id}/runs` + `GET /api/issues/{id}`
  e `/comments`). **Sáb 21/11, NER-752 (Esteira):** criada 08:00:00, começou 08:03:32, **comentário de trabalho do Diretor 08:03:51**
  ("Esteira de sáb 21/11: nada novo abre, porque a fila está cheia e a voz acabou"; fila conferida, NER-754 pedida, NER-724 destravada).
  A tarefa ficou aberta de propósito: o Diretor esperou um aviso das 15:01Z (n8n público, para soltar o DESAFIO) e fechou com o
  comentário de 12:02:16 ("Aviso das 15:01Z cumprido… A esteira de hoje fecha"). **O trabalho da manhã ficou pronto às 08:03; o que
  passou das 9h foi uma espera por evento da tarde, não trabalho atrasado nem trava.** 05h/06h/07h de 21/11 fecharam no horário.
- **Decisão do Roteirista (NER-1066): a fala fica como está.** Ela diz "a hora em que a última tarefa da manhã fechou" e lista só
  16, 18, 19 e 20/11 (datados, todos verdadeiros); não diz "todo dia" nem cita 21/11. O título ("tudo pronto antes das 9h") segue
  verdadeiro em 21/11 pelo trabalho entregue (08:03). Se alguém perguntar nos comentários: responder com esta nota.
- **Releitura 27/11 (Editor NER-1102, 27/11 13h30 BRT, API `GET /api/routines/{id}/runs`):** 05h Saúde 05:00:29, 06h Pauta 06:00:50, 07h Métricas 07:01:04, **08h Esteira 08:02:41**, 09h Estratégia 09:02:56. Todas antes das 9h (a das 9h fecha depois, como sempre). Pode gravar; 28 e 29/11 ficam fora da fala (datados 16, 18, 19, 20).
- **Critério para 27-29/11 (Editor):** `completedAt` da 08h depois das 9h → abrir os comentários. Se o relatório de trabalho saiu antes
  das 9h e a tarefa só esperou outro evento, anotar aqui e gravar. Se o trabalho em si saiu depois das 9h (trava, falha, atraso), não
  gravar: volta ao Roteirista.
- Ter 17/11: as execuções das 5 rotinas saíram `failed` no próprio disparo ("Company cannot start work while completed runs await
  accounting"): nenhuma tarefa nasceu. **Fora do vídeo** (é a queda contada na história de 21/11); a fala só diz que ficou de fora.
- Sáb 14 e dom 15/11: idem (queda). As tarefas de 15/11 só fecharam em 16/11 07:37-07:39. Fora.
- **Pior dia lido: 08:21 (18/11). Todos antes das 9h.** A rotina das 9h fecha depois das 9h (09:02, 09:03): por isso é "a sétima, às nove".

### A2. Sex 20/11, tarefa a tarefa (o que cada uma deixou pronto: comentário de conclusão, `GET /api/issues/{id}/comments`)
- **NER-627 Saúde da casa:** criada 05:00:00.052, `originKind: routine_execution`, `createdByAgentId: null`, `createdByUserId: null`
  ("origem: rotina; ninguém apertou enter"); começou 05:00:00.336; done 05:00:29.753 (29 s). Comentário: "Disco 31%, memória 6.9G/11G
  (sem swap), load 0,41, serviço ativo e health ok, backup de 04:30 (46.5M), gasto US$ 0,00 de US$ 300,00, nenhum alerta. Linha registrada
  em relatorios/casa.md". Linha do dia em `relatorios/casa.md` (2026-11-20).
- **NER-628 Pauta de D+3:** done 06:00:42. "Pauta de 23/11: JuneYaooo/rea-video (pauta/2026-11-23.md)… Demanda: 3.407 views/dia nos 3
  vídeos mais fortes… Dos 9 julgados, só ele passou." Motivos de veto escritos em `pauta/2026-11-23.md` ("não roda numa VPS",
  "validação fraca"). (A pauta foi para o banco porque 23/11 já tinha vídeo, NER-630; virou o vídeo de 25/11.)
- **NER-629 Métricas do dia:** done 07:02:15. "Métricas de 20/11 em aprendizados/2026-11-20.md… hipótese de inscrito vindo de Short
  derrubada… Canal em 49 inscritos."
- **NER-630 Esteira do dia:** done 08:02:10. "D+1 sáb 21/11 (n8n), D+2 dom 22/11 (agência 2/6) e D+3 seg 23/11 (HISTÓRIA): já agendados…
  Repasse quebrado consertado: a Arte fechou a NER-626 (custo 29/11) sem abrir a tarefa do Editor. Abri a NER-634".
- **NER-634** (Editor): criada 08:01:44.360 pelo Diretor do Canal (`createdByAgentId` fdbcef95); 1ª execução do **Editor** (agente d83064c6)
  criada 08:01:44.736 e iniciada 08:01:44.825, `invocationSource: assignment` → **menos de 1 s** entre a tarefa nascer e o Editor acordar.
- **NER-639 Estratégia do dia:** criada 09:00:00.112 (`routine_execution`), done 09:03:30. "Dobro: o 9se09 é o único vídeo que ainda
  cresce (+48 views/dia, busca 39 de 82, 3 inscritos) → NER-642 (Diretor): 1 longo no mesmo formato".

## B. Seg 16/11, NER-38 "Saúde da casa" (o item 3 e a capa) · `GET /api/issues/13ecced3…/{runs,comments,activity}`
| Hora (BRT) | O quê | Fonte |
|---|---|---|
| 05:00:00.041 | tarefa criada pela rotina | issue.createdAt |
| 05:00:00 → 05:00:05 | execução 1 `failed` (`adapter_failed`) | runs |
| 05:00:05 | comentário do Zelador: "Your organization has disabled Claude subscription access for Claude Code · Use an Anthropic API key instead…" (= a conta de IA recusou o acesso) | comments |
| 05:00:51 → 05:00:57 | execução 2 `failed` + o mesmo comentário | runs, comments |
| 05:02:21 → 05:02:27 | execução 3 `failed` + o mesmo comentário (3 tentativas entre 05:00:00 e 05:02:27 = "menos de três minutos") | runs, comments |
| **05:02:51** | comentário do sistema: "…the bounded retry budget is spent… Moving it to `blocked` so it is visible for intervention." | comments, activity (system) |
| **07:37:38** | **atividade: `actorType: user`, `actorId: local-board` (o conselho) muda `blocked → todo`** (logo após `issue.recovery_action_resolved` do sistema, 07:37:37) | activity |
| 07:37:38 → 07:38:08 | execução 4 `succeeded` | runs |
| **07:38:04** | done. Comentário: "Rotina das 05h concluída (execução de 2026-11-16, 07h37 local). Disco 13%, memória 3.5G de 11G, backup 07:21 (0 h), gasto US$ 0,00 de US$ 300, serviço ok… Alertas: nenhum." (26 s depois de o conselho tirar a placa) | comments |
- **NER-39 (06h):** 3 falhas 06:00:05/06:00:57/06:02:27, `blocked` 06:02:51; conselho `blocked → todo` 07:37:37; done 07:38:15.
- **NER-40 (07h):** 3 falhas, `blocked` 07:02:51; conselho `blocked → todo` 07:31:50; mais 3 falhas (07:31:56/07:32:58/07:34:27),
  `blocked` 07:34:51; conselho `blocked → todo` 07:35:52; done 07:36:22.
- **NER-50 (08h):** criada 08:00:00, done **08:00:46** (no horário).
- **Conclusão que vai para a fala:** a casa NÃO voltou sozinha. A placa ficou pendurada até um humano do conselho tirá-la (07:31-07:37).
  Prints já existentes: `fabrica/public/telas/noite/ner38-inteira.png`, `capa-ner38-travou.png`, `capa-rotinas.png`.

## C. A casa (a VPS)
- 4 núcleos e 12 GB, sem swap, dividida pelo time todo (`infra/empresa/agentes/_comum.md`). Prints de `free -m`/`nproc` já existem no
  episódio `tamanho` (`fabrica/public/telas/tamanho/`, ex.: q-medicao-11.0.png): reaproveitar.
- `relatorios/casa.md`: uma linha por dia (16, 18, 19, 20/11 com "alertas: nenhum").

## D. Agentes (`GET /api/companies/{id}/agents`, 21/11 00:45Z)
- 19 agentes; 18 com `budgetMonthlyCents` > 0 e o Vigia de Preço com 0 (= não definido) → a fala diz "**quase todo** funcionário tem
  uma mesada por mês", sem valores (os valores são do vídeo de 29/11).

## E. Regra do veto (o "quando não vale")
- `DIRETRIZES.md` "Publicação (12/11)": veto do conselho até 11h do dia; rotina "Checagem de veto" `0 11 * * *` (§A).
