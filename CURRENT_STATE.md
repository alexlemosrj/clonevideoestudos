# Estado atual

**Snapshot 2026-12-08.11 · G3-A.** A rodada de refinamento estático foi encerrada com os pareceres da revisão 2026-12-08.5. P9-S1 e seu aceite estático foram preservados. Checkpoint P1.4 `761c1ba` e R3.1 continuam registrados no [histórico](HISTORY.md).

| Plano | Variante atual | Parecer | Estado humano |
| --- | --- | --- | --- |
| [P9](experiments/P9.md) | P9-C-P-A-S1 | Aceite existente, composição preservada | Aceito no escopo estático |
| [P10](experiments/P10.md) | P10-F0329-L2 | Trama e costura da dorsal mais legíveis. Aceite estático recomendado | Aguardando decisão |
| [P7](experiments/P7.md) | P7-F0137-L1 | Azul-petróleo mais legível, com transição de tecido ainda aparente. Reprovação artística recomendada | Aguardando decisão |
| [P2](experiments/P2.md) | P2-F0017-L2 | Melhora sutil nas mechas e nas alças. Identidade facial indeterminada. Reprovação como prova de identidade recomendada | Aguardando decisão |

A mesma central G3A-CENTRAL-DEFINITIVA reúne as versões anteriores e corrigidas. O índice preserva o histórico e identifica os novos PNGs, pranchas, máscaras e medições. Os três novos resultados têm zero pixels alterados fora das máscaras da rodada antes da codificação. [Índice](EVIDENCE_INDEX.json)

**Pesquisa de S009 executada e reprovada.** F0250–F0369, 120 quadros, 24 fps, 5 s. P9-S1 e P10-L2 foram usados nos escopos autorizados. Passaram o relógio e a proteção espacial. Falharam cobertura facial e estabilidade da aparência. G3-B segue condicionado aos quatro aceites e à autorização temporal prevista. Os primeiros 15 segundos receberam parecer NO-GO para execução integral neste estado. [Resultado](experiments/S009_PILOTO.md) · [Próxima ação](NEXT_ACTION.md).

**Continuidade operacional e pivot temporal.** Sessão interrompida do Codex recuperada com lacres verificados no acervo privado: pacote de uma submissão `Wan 2.2 Animate Replace` via fal.ai (`S009-PACOTE-GENERATIVO`) e previs esquemática de 15 s (`PREVIS-15S-PARECER`, `PREVIS-15S-MAPA`) concluídos sem geração ou gasto. HeyGen API verificada em leitura separadamente do Studio e fora do escopo de troca corporal/dorsal contínua de S009. Saldo disponível na aba `Balance` da fal.ai aguarda confirmação privada do Product Owner. A previs esquemática local de 15 s foi **executada e verificada via ffprobe** em CPU com custo externo US$ 0 (360 quadros, 24 fps, 360 × 640, 9 tomadas, 8 cortes físicos, PTS contíguos em 1/12288, áudio guia sintético próprio e versão silenciosa), aguardando avaliação humana sem constituir aprovação artística; o NO-GO de produção artística de 15 s e o bloqueio de G3-B permanecem. [Handoff](HANDOFF_GEMINI.md) · [Próxima ação](NEXT_ACTION.md).

**Continuidade e salvamento:** Protocolo permanente [CHECKPOINT_PROTOCOL.md](CHECKPOINT_PROTOCOL.md) incorporado à memória operacional BMAD e exercitado via mecanismo CLI local isolado (sem serviço/daemon de SO), com teste independente de recuperação cold-start aprovado (`PASS`). Nenhuma geração externa ou gasto foi executado (`US$ 0`).
