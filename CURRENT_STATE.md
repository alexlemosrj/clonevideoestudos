# Estado atual

**Snapshot 2026-12-09.3 · Revisão Focada Concluída (7/7 `TECH_PASS`), Dossiê `S004` e Pacotes Temporais 15 s.** Custo externo acumulado: **US$ 0,00** (`0` créditos no Google Flow via Microsoft Edge exclusivo, `0` frames do benchmark como saída). Todas as tomadas geradas no Flow atingiram `TECH_PASS` dentro do teto de 3 tentativas, mantendo `ARTISTIC_ACCEPTANCE_PENDING`, `NO-GO` artístico de 15 s, `G3-B` BLOQUEADO e `G4` BLOQUEADO. [Próxima ação](NEXT_ACTION.md) · [Decisões](DECISIONS.md) · [Operação](OPERATIONS.md).

- **Revisão focada concluída (Missão 3):** `KF-S006_try3` (`TECH_PASS` 13/13: mão direita com polegar vertical + 4 dedos paralelos sem clipping), `KF-S008A_try2` (`TECH_PASS` 13/13: bracelete no antebraço direito anatômico, trança esquerda, Mia separada ao fundo com asas exclusivas) e `KF-S003_try3` (`TECH_PASS` 13/13: trança dorsal legível em `f/8` com fios cobre, moldura única, lábios sutilmente entreabertos e reflexo plano coerente). Os 7 candidatos iniciais seguem preservados.
- **Cadência por evento (Missão 2):** `checkpoint_helper.py` integrado aos eventos `pre_submissao` e `pos_retorno` do executor Flow e aos gatilhos `pos_avaliacao`, `pos_correcao` e `pre_operacao_longa` (`within_limits=true`, sem daemon de SO).
- **Dossiê `S004` (Missão 4):** recuperadas evidências literais (quadros `53`, `61`, `70`); normal dos painéis permanece indeterminada na referência; Opções Autorais A (painéis inclinados ~20–25°, recomendada), B (verticais 18 mm) e C (poética) estruturadas sem bloquear as demais tomadas.
- **Preparação temporal 15 s (Missão 5):** pacotes de animação das 9 tomadas (`11` campos obrigatórios, `360` quadros em `1/12288`) prontos com separação gratuito (`US$ 0`) vs créditos, preservando intacto o preflight `Wan 2.2` de `S009`. Validação `--dry-run`: `PASS`.
- **Entrega no Edge (Missão 6):** `STORYBOARD-REALISTA-2026-12-09` atualizado com os 6 blocos obrigatórios e carregado no Microsoft Edge dedicado (`21/21` imagens OK).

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
