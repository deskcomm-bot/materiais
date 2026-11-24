# Fontes · "Quanto custa ter uma empresa de IA? Abri os recibos" · dom 29/11 11h45 (mapa, sem Bancada)
Analista, NER-622. Leitura em **20/11/2026 03h46 a 03h55 BRT**. Nada de memória: cada linha cita arquivo/endpoint.
**Reler de novo no dia da voz e no dia de publicar** (a API muda a cada execução). Sem segredo nem dado pessoal.

## A. API do Paperclip (leitura de 20/11 03h46 BRT)
`GET /api/companies/{id}/agents` (campos `budgetMonthlyCents`, `spentMonthlyCents`), `/costs/summary`, `/costs/by-agent`, `/costs/by-provider`, `/costs/window-spend`.

### A1. TETO (budgetMonthlyCents) x GASTO REGISTRADO (spentMonthlyCents), por cargo
**Teto não é gasto.** Os dois valores vão na tela, em colunas separadas. Gasto registrado = US$ 0,00 em todos (assinatura).
| Cargo | Teto US$/mês | Gasto registrado | Execuções (eventos) |
|---|---|---|---|
| Diretor do Canal | 40 | 0,00 | 92 |
| Roteirista | 30 | 0,00 | 86 |
| Revisor | 25 | 0,00 | 105 |
| Editor | 20 | 0,00 | 337 |
| Diretor de Arte | 15 | 0,00 | 127 |
| Publicador | 10 | 0,00 | 75 |
| Zelador da Casa | 5 | 0,00 | 13 |
| Capista | 30 | 0,00 | 49 |
| Embalador | 30 | 0,00 | 28 |
| Estrategista de Crescimento | 30 | 0,00 | 8 |
| Ouvidor da Comunidade | 30 | 0,00 | 13 |
| Engenheiro de Bancada | 30 | 0,00 | 51 |
| Caçador de Pauta | 20 | 0,00 | 21 |
| Engenheiro da Oficina | 20 | 0,00 | 7 |
| Diretor da Oficina | 20 | 0,00 | 2 |
| Analista de Métricas | 15 | 0,00 | 16 |
| Vigia de Métricas | 15 | 0,00 | 45 |
| Analista de Relatórios | 15 | 0,00 | 3 |
| Vigia de Preço | **0 (sem teto definido)** | 0,00 | 81 |
- **Mudou desde a pauta (API de 16/11 14h30):** os 5 cargos da pauta (Diretor 40, Roteirista 30, Editor 20, Publicador 10, Zelador 5) **seguem iguais**. Agora há 19 agentes (eram 9 cargos); o Revisor tem teto 25 e o Diretor de Arte 15. O "Vigia de Preço" tem `budgetMonthlyCents` = 0: não mostrar como "teto zero" sem explicar.
- Soma dos tetos por cargo: **US$ 400**, acima do teto da empresa (US$ 300). Fala: o teto da **empresa** é 300; os cargos não somam a ele.

### A2. Empresa
| Número | Valor | Endpoint |
|---|---|---|
| Teto mensal da empresa | **US$ 300** (`budgetMonthlyCents` = 30000) | `/agents`, `/costs/summary` (`budgetCents` 30000) |
| Gasto registrado do mês | **US$ 0,00** (`spendCents` 0; 0%; 1.159 eventos, 0 sem preço, 0 estimados) | `/costs/summary` |
| Por quê é zero | todas as execuções são `subscription_included` (assinatura), 0 por API | `/costs/by-provider` |
| Execuções | **1.159** (Opus 5.5: 377 · Sonnet 5.5: 763 · Haiku 5.5: 19) | `/costs/by-provider` |
| Tokens de entrada | 68.868.646 (≈ 68,9 mi) | soma de `/costs/by-agent` (= soma por modelo: 39.619.734 + 28.855.426 + 393.486) |
| Tokens em cache | 1.619.353.387 (≈ 1.619 mi) | idem |
| Tokens de saída | 14.157.677 (≈ 14,2 mi) | idem |
| Janelas | 5 h: 4,1 mi entrada / 89,1 mi cache / 0,86 mi saída · 24 h: 26,3 / 583,1 / 4,2 mi | `/costs/window-spend` |
**Cuidado:** o US$ 0,00 **não mede o uso**: dizer "dentro da assinatura", nunca "custa zero". Não existe número de "gasto por cargo em dólar": só execuções e tokens.
Os totais de `/costs/by-agent` incluem o mês de uso desde o 1º evento (12/11); a API não filtra por mês corrente. Em dom 29/11 serão outros: reler.

## B. `numeros.md` (`fabrica/episodios/desafio-pedidos/numeros.md`, §2), conferido em 20/11 03h50
- "US$ 0,00 dentro da assinatura": **confere**: leitura de 17/11 19h57 deu US$ 0,00 em 395 eventos; a de hoje, **US$ 0,00 em 1.159**. Mesmo motivo (`subscription_included`).
- Os números de uso de 17/11 (395 execuções, ≈ 20,2 mi entrada, 503,8 mi cache, 5,4 mi saída) **estão velhos**: use os de A2 (ou releia no dia). Em 3 dias as execuções triplicaram (395 → 1.159).
- Conta "US$ 0,00 ÷ 6 vídeos" é do outro episódio; **não entra** aqui.

## C. Recibos de bancada (relidos na fonte)
| Recibo | Valor | Medido/estimado | Fonte | 
|---|---|---|---|
| Conferência de preço (agent-browser) | **US$ 0,080** cada; 18 conferências = **US$ 1,43** (16/11 08h → 17/11 00h08, 0 falhas, 10,7 s em média) | **Medido** (painel/CLI, assinatura) | `bancada/2026-11-17-agent-browser/log.md` linhas 83 e 98 |
| Relatório de cliente | **US$ 3,58** em **11 min 15 s** (07:51:09→08:02:24), 1 execução, 150.866 tokens de entrada (4,59 mi em cache), 72.861 de saída | **Medido** (`costUsd`, "subscription_included"; o Paperclip não mostra % do limite) | `bancada/2026-11-18-anthropics-skills/log.md` linha 60; LOG NER-53 (linha 89) |
| codex-security (1 scan) | **US$ 2,58 (piso) a US$ 4,57 (teto)**; 5 min 42 s; 1.915.810 tokens de entrada (1.777.015 em cache), 59.416 de saída | **ESTIMADO pela CLI**: o cobrado real só o painel da OpenAI mostra (sem acesso). Dizer "estimado" | `bancada/2026-11-17-codex-security/log.md` linhas 75 e 106 |
**Não somar** os recibos como fatura: são linhas soltas, todas dentro da assinatura (exceto o codex-security, que usa OpenAI e é estimativa).
Obs.: a pauta cita "LOG 147" para o US$ 3,58; a linha certa é a do NER-53 (LOG linha 89). A linha 147 do LOG é outro assunto.

## D. Informado pelo conselho em 19/11 (§1.1 da pauta, sem comprovante)
- ElevenLabs **US$ 10**, pré-pago OpenAI **US$ 10**, pré-pago Gemini **US$ 10** (extras do mês). Fonte: `pauta/2026-11-29-custo.md` §1.1 (NER-274). Fica fora: 2ª assinatura da voz e comissão do afiliado.
- Assinatura: **um plano Max** (`claude auth status`), faixa US$ 100 **ou** 200 **não informada**; mostrar as duas faixas da página oficial do dia. Pro US$ 20 = porta de entrada.
- Voz: 129.449 de 131.000 caracteres usados (LOG NER-165, 16/11); **dólar da voz sem fonte** além dos US$ 10 do conselho.

## E. O que ainda **não** tem fonte (fica fora ou vai como lacuna)
- Preço dos planos de VPS e da assinatura: **print datado das páginas** (Capista, NER-570/571), não é desta etapa. Preços lidos pelo Caçador em 18/11 (Pro US$ 20 ou 17 no anual, Max US$ 100; HostGator "a partir de R$ 20,99/mês") são **de 18/11**, reler no print.
- Câmbio US$→R$: sem cotação registrada → **duas moedas separadas, sem soma**.
- Imagem (capa): sem fonte. Lado CLT: fora.

## Prints (Capista, NER-623, 20/11/2026, navegador headless sem login, cookies recusados, sem dado pessoal)
Pasta: `fabrica/public/telas/custo/`. Cada PNG tem a data e a hora da leitura no rodapé e no nome do arquivo. O texto bruto das páginas está nos `.txt` ao lado.

| Arquivo | Hora (BRT) | O que mostra |
|---|---|---|
| `2026-11-20-0346-anthropic-pricing-planos.png` | 20/11 03:46 | claude.com/pricing, aba Individual: **Free US$ 0 · Pro US$ 17/mês no anual (US$ 200 de uma vez) ou US$ 20 no mensal · Max US$ 100/mês · Ultra US$ 200/mês**; rodapé "Prices shown don't include applicable tax. Price and plans are subject to change" |
| `2026-11-20-0346-anthropic-pricing-pagina-inteira.png` | 20/11 03:46 | a mesma página inteira (tabela de comparação e FAQ: "Both plans [Max e Ultra] are billed monthly") |
| `2026-11-20-0346-anthropic-pricing-texto.txt` | 20/11 03:46 | texto da página |
| `2026-11-20-0352-hostgator-vps-desempenho-padrao.png` | 20/11 03:52 | hostgator.com.br/servidor-vps, aba Desempenho padrão: **VPS NVMe 2** (1 vCPU, 2 GB, 50 GB) R$ 20,99/mês = R$ 755,64 por 3 anos (de R$ 1.979,28, 61% OFF) · **VPS NVMe 4** (2 vCPU, 4 GB, 100 GB) R$ 30,39/mês = R$ 1.094,11 por 3 anos (de R$ 3.479,40, 68% OFF) · **VPS NVMe 8** (4 vCPU, 8 GB, 200 GB) R$ 45,49/mês = R$ 1.637,77 por 3 anos (de R$ 6.239,52, 73% OFF) |
| `2026-11-20-0352-hostgator-vps-alto-desempenho.png` | 20/11 03:52 | aba Alto desempenho: **VPS NVMe 12** (4 vCPU, 12 GB, 300 GB) R$ 77,49/mês = R$ 2.789,70 por 3 anos (de R$ 8.339,40, 66% OFF) · **VPS NVMe 16** (6 vCPU, 16 GB, 400 GB) R$ 104,99/mês = R$ 3.778,52 por 3 anos (de R$ 11.879,28, 68% OFF) · **VPS NVMe 32** (8 vCPU, 32 GB, 500 GB) R$ 130,49/mês = R$ 4.697,73 por 3 anos (de R$ 15.479,28, 69% OFF) |
| `2026-11-20-0352-hostgator-vps-alto-desempenho-marcado.png` | 20/11 03:52 | o mesmo, com o **VPS NVMe 12** marcado como o plano público que **equivale** à casa (4 vCPU, ~11-12 GB). Não diz quanto a casa paga (NER-274) |
| `2026-11-20-0352-hostgator-vps-condicoes-renovacao.png` | 20/11 03:52 | nota "* Condições para preços promocionais" aberta: preço promocional só no **primeiro período de pagamento**; **na renovação é cobrado o preço regular**, renovação automática no mesmo ciclo; planos **pré-pagos** (paga o valor integral na compra; o "/mês" é o total dividido pelos meses) |
| `2026-11-20-0352-hostgator-vps-texto.txt` | 20/11 03:52 | texto da página com a nota aberta |

**Atenção para o Roteirista e o Analista (mudou desde 18/11):**
1. A página da Anthropic de hoje **não tem duas faixas de Max**. Max = US$ 100/mês; a faixa de US$ 200 se chama **Ultra** ("Everything in Max, plus"). A frase "um plano Max, US$ 100 ou 200" da §1.1 não bate mais com a página: se a casa é "Max" pelo `claude auth status`, a página de hoje dá US$ 100 para esse nome. Quem decide a fala é o Analista/Diretor; eu só registro o print.
2. O prazo dos preços da HostGator é **3 anos pré-pagos** (o "R$/mês" é a divisão); o "R$ 20,99" da pauta é o VPS NVMe 2 (1 vCPU, 2 GB), não um servidor como o da casa. A página está com faixa **"Black NOVEMBER"** no topo: os descontos podem mudar depois de novembro.
3. A página não mostra o valor exato do "preço regular" da renovação além do riscado (R$ 8.339,40 por 3 anos no NVMe 12); o link "preço regular" da nota não foi seguido.
