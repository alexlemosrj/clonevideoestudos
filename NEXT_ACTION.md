# Próxima ação · avaliação da Previs V2, Microprova G001 e decisão da prova temporal

**Snapshot 2026-12-08.12.** Concluídas a **Previs Visual V2 de 15 s**, a **Folha de Contato Comparativa V1 vs V2**, a **Microprova de Generalização `G001` (4,0 s)** fora de *Planeta Libra*, o **Inventário de Reutilização Cinematográfica (14 operações)** e o **Plano de Preparação Realista de 15 s** com custo externo **US$ 0,00** e checkpoints incrementais verificados. [Estado](CURRENT_STATE.md) · [Matriz de capacidades](CAPABILITY_MATRIX.md).

O piloto determinístico de S009 permanece preservado e reprovado (cobertura facial de 40,1% e excedências de cintilação em cabelo, colete e calça). [Resultado](experiments/S009_PILOTO.md).

1. **Avaliação humana da Previs V2 (15 s) e da Microprova `G001` (4 s) no ambiente privado.**
   - **Previs V2 (`PREVIS-V2-15S-AUDIO-GUIA`, `PREVIS-V2-15S-SILENCIOSA`, `FOLHA-CONTATO-COMPARATIVA-V1-VS-V2`):** 360 quadros (`24/1` fps, `1/12288`, `360 × 640`), 159 quadros em placas estáticas inéditas (`P2-R2`, `P7-R2`, `P9-R2`, `P10-R2`) + PiP blocking V1 (sem falso 2.5D e sem frames do benchmark) e 201 quadros em esquemático V1 com lacunas identificadas.
   - **Microprova `G001` (`G001-MP4-AUDIO-GUIA`, `G001-MP4-SILENCIOSA`, `G001-FOLHA-CONTATO`):** 96 quadros (`4,0 s`, `24/1` fps, `1/12288`), Iara e Mia em ambiente inédito (*Oficina Noturna*), câmera `compound` 35 mm f/1.8, rack focus `f036–f060` e baixa chave quente, validada por `build_plan` + `validated_plan_inputs` em `CinematicPlan@6`. **Ressalva:** não comprova capacidade universal de interpretar qualquer vídeo.
2. **Prova temporal generativa prioritária em `S009` (única tomada priorizada — bloqueada).**
   - Manter `S009-PACOTE-GENERATIVO` (`Wan 2.2 Animate Replace` via fal.ai a 480p, 1 submissão, 120 quadros / 5 s, estimativa US$ 0,30, teto proposto US$ 0,32 sem recarga). `Kling O1 Edit` segue como reserva; `HeyGen API` permanece vedada para `S009` e funções incompatíveis.
   - **Pré-requisitos antes de executar:** confirmação privada do saldo `Balance` na fal.ai pelo Product Owner, autorização expressa da submissão e comprovação de direitos por ativo (ou captura própria equivalente de 5 s). [Matriz de provedores](PROVEDORES_VISUAL_REMAKE.md) · [Direitos](RIGHTS_PROVENANCE.md).
3. **Lacunas de keyframes, capturas locais gratuitas e aceites pendentes.**
   - Produção integral de 15 s permanece **NO-GO**. Keyframes ainda ausentes: macro de olho (`S001`), contracampo/espelho (`S003`), zenital + decisão óptica (`S004`), nuca/trança em ambiente (`S005`), agarre no montante (`S006`, mitigável com captura própria gratuita), corredor/raccord (`S008`) e giro `P9→P10` (`S009 f294–f305`).
   - Decisões humanas pendentes sobre `P10-L2` (aceite estático recomendado), `P7-L1`, `P2-L2` e comparativo `S009`. `P9-S1` mantém o aceite estático e `G3-B` permanece bloqueado. [Índice](EVIDENCE_INDEX.json).

**Protocolo obrigatório:** manter [CHECKPOINT_PROTOCOL.md](CHECKPOINT_PROTOCOL.md) ativo em toda sessão.
