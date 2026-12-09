# Estado atual

**Snapshot 2026-12-09.2 · Consolidação do Lote Google Flow e Auditoria de Cadência.** Lote gratuito no Google Flow via Microsoft Edge concluído com **7 keyframes 1K gerados a 0 créditos** (`US$ 0,00` gastos, `0` frames do benchmark), aprendizado `S009-TURN` (trança) validado, auditoria objetiva de cadência concluída (`CP-019`–`CP-021`) e revisão focada aberta para `S008A`, `S006`, `S003` e `S004`. `NO-GO` artístico de 15 s vigente; `G3-B` e `G4` permanecem bloqueados. [Próxima ação](NEXT_ACTION.md) · [Decisões](DECISIONS.md) · [Operação](OPERATIONS.md).

- **Lote Google Flow concluído (0 créditos):** gerados e arquivados `KF-S005_try1`, `KF-S008A_try1`, `KF-S008B_try1`, `KF-S009-TURN_try2` (após falha `try1` e correção explícita da trança), `KF-S001_try1`, `KF-S006_try1` e `KF-S003_try1`. Todos permanecem com `ARTISTIC_ACCEPTANCE_PENDING`.
- **Revisão focada aberta (Missão 3):** reabertas as ressalvas de `S008A` (bracelete no antebraço errado), `S006` (lateralidade/polegar) e `S003` (legibilidade dorsal da trança), preservando os 7 candidatos `try1` e sem regerar planos já `TECH_PASS`.
- **Auditoria de cadência (`CP-019`–`CP-021`):** identificada causa raiz objetiva — estouro exclusivo do teto de `10 min` por agrupamento de etapas sem salvamento por evento (`pre_submissao`, `pos_retorno`, `pos_avaliacao`, `pos_correcao`, `pre_operacao_longa`).
- **S004 e S009 preservados:** `S004` segue em análise óptica não bloqueante; pacote travado `S009` (`Wan 2.2 Animate Replace 480p`, 1 submissão, teto `US$ 0,32`) intacto sem disparo. Timeline de `360` quadros (`1/12288`) validada em `--dry-run` (`PASS`).

---

**Base consolidada anterior (2026-12-08.13 · G3-A):** P9-S1 e seu aceite estático seguem preservados. Checkpoint P1.4 `761c1ba` e R3.1 continuam registrados no [histórico](HISTORY.md).

| Plano | Variante atual | Parecer | Estado humano |
| --- | --- | --- | --- |
| [P9](experiments/P9.md) | P9-C-P-A-S1 | Aceite existente, composição preservada | Aceito no escopo estático |
| [P10](experiments/P10.md) | P10-F0329-L2 | Trama e costura da dorsal mais legíveis. Aceite estático recomendado | Aguardando decisão |
| [P7](experiments/P7.md) | P7-F0137-L1 | Azul-petróleo mais legível, com transição de tecido ainda aparente. Reprovação artística recomendada | Aguardando decisão |
| [P2](experiments/P2.md) | P2-F0017-L2 | Melhora sutil nas mechas e nas alças. Identidade facial indeterminada. Reprovação como prova de identidade recomendada | Aguardando decisão |

A mesma central G3A-CENTRAL-DEFINITIVA reúne as versões anteriores e corrigidas. O índice preserva o histórico e identifica os novos PNGs, pranchas, máscaras e medições. Os três novos resultados têm zero pixels alterados fora das máscaras da rodada antes da codificação. [Índice](EVIDENCE_INDEX.json)

**Pesquisa de S009 executada e reprovada.** F0250–F0369, 120 quadros, 24 fps, 5 s. P9-S1 e P10-L2 foram usados nos escopos autorizados. Passaram o relógio e a proteção espacial. Falharam cobertura facial e estabilidade da aparência. G3-B segue condicionado aos quatro aceites e à autorização temporal prevista. Os primeiros 15 segundos receberam parecer NO-GO para execução integral neste estado. [Resultado](experiments/S009_PILOTO.md) · [Próxima ação](NEXT_ACTION.md).

**Continuidade operacional e pivot temporal.** Sessão interrompida do Codex recuperada com lacres verificados no acervo privado: pacote de uma submissão `Wan 2.2 Animate Replace` via fal.ai (`S009-PACOTE-GENERATIVO`) e previs esquemática de 15 s (`PREVIS-15S-PARECER`, `PREVIS-15S-MAPA`) concluídos sem geração ou gasto. HeyGen API verificada em leitura separadamente do Studio e fora do escopo de troca corporal/dorsal contínua de S009. Saldo disponível na aba `Balance` da fal.ai aguarda confirmação privada do Product Owner. A previs esquemática local de 15 s foi **executada e verificada via ffprobe** em CPU com custo externo US$ 0 (360 quadros, 24 fps, 360 × 640, 9 tomadas, 8 cortes físicos, PTS contíguos em 1/12288, áudio guia sintético próprio e versão silenciosa), aguardando avaliação humana sem constituir aprovação artística; o NO-GO de produção artística de 15 s e o bloqueio de G3-B permanecem. [Handoff](HANDOFF_GEMINI.md) · [Próxima ação](NEXT_ACTION.md).

**Continuidade e salvamento (encerramento 08/12/2026 · 2026-12-08.13):** Protocolo permanente [CHECKPOINT_PROTOCOL.md](CHECKPOINT_PROTOCOL.md) ativo via CLI local (sem daemon no SO). Na revisão `2026-12-08.12` (custo externo **US$ 0**), foram entregues e verificados via `ffprobe`: Previs Visual V2 (15 s: 159 q com placas históricas inéditas estáticas + PiP V1 e 201 q esquemáticos), Microprova `G001` (4,0 s fora de *Planeta Libra* em `CinematicPlan@6`), Inventário de Reutilização (14 operações) e Plano Realista de 15 s. No fechamento `2026-12-08.13`, foi consolidado o handoff privado (`HANDOFF-ENCERRAMENTO-2026-12-08`) encerrando a fase repetitiva de previs esquemáticas e fixando para **09/12/2026** a fila **`P0 → P1 → P2 → P3`**, mantendo `NO-GO` artístico de 15 s, `G3-B`/`G4` bloqueados e zero gastos externos. [Handoff](HANDOFF_GEMINI.md) · [Próxima ação](NEXT_ACTION.md).
