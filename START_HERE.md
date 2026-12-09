# Comece aqui

**Snapshot 2026-12-08.13 · Encerramento 08/12 → Retomada 09/12.** P9-S1 permanece aceito. P10-L2 tem recomendação de aceite estático. P7-L1 e P2-L2 têm recomendação de reprovação como stills finais e seguem disponíveis como provas de oclusão e gesto. Previs V1/V2 (15 s) e Microprova `G001` (4,0 s) foram entregues localmente a custo US$ 0 e aguardam avaliação humana. Produção artística dos 15 s segue em `NO-GO`, com `G3-B` e `G4` bloqueados. [Resultado e próxima ação](NEXT_ACTION.md).

**Retomada imediata (09/12/2026):** [Handoff Gemini](HANDOFF_GEMINI.md) — fase repetitiva de previs esquemáticas encerrada; prioridades `P0` (`S009` `Wan 2.2` ou captura própria equivalente) → `P1` (keyframes mínimos) → `P2` (timeline 15 s) → `P3` (generalização futura).

**Obrigatório em toda sessão:** [Protocolo de checkpoints](CHECKPOINT_PROTOCOL.md). Salve durante o trabalho; não apenas ao encerrar.

## Leitura essencial em ordem

1. [AGENTS.md](AGENTS.md) para as regras permanentes e a autoridade de aprovação.
2. [LLM_CONTEXT.md](LLM_CONTEXT.md) para recuperar produto, método, experimentos e gates.
3. [CURRENT_STATE.md](CURRENT_STATE.md) para confirmar o snapshot e o estado de cada marco.
4. [NEXT_ACTION.md](NEXT_ACTION.md) para executar a próxima missão ou identificar a entrada privada que falta.

Uma LLM básica deve consumir os quatro documentos acima e pedir ao custodiante só a evidência exigida pela missão. Uma LLM intermediária pode em seguida abrir as [fichas dos quatro planos](experiments/README.md), o [índice de evidências](EVIDENCE_INDEX.json) e a [matriz de direitos](RIGHTS_PROVENANCE.md). Uma LLM avançada pode consultar [PROJECT_STATE.json](PROJECT_STATE.json), o [grafo](KNOWLEDGE_GRAPH.json), a [arquitetura](ARCHITECTURE.md) e o [histórico](HISTORY.md) conforme a dúvida.

## Recuperação seletiva

| Pergunta | Documento opcional |
| --- | --- |
| Por que escolhemos este caminho? | [Decisões](DECISIONS.md) e [falhas](FAILED_APPROACHES.md) |
| O que existe e o que foi validado? | [Capacidades](CAPABILITY_MATRIX.md) |
| Quais referências preservam a identidade? | [Iara](characters/IARA.md) e [Mia](characters/MIA.md) |
| Como conferir uma prova específica? | [P9, P10, P7 e P2](experiments/README.md) |
| Como retomar, arquivar e fechar uma sessão? | [Operação](OPERATIONS.md) |
| Quais alternativas ao Flow foram examinadas? | [Provedores](PROVEDORES_VISUAL_REMAKE.md) |
| O que o primeiro piloto de S009 demonstrou? | [Procedimento e resultado](experiments/S009_PILOTO.md) |
| O que foi estudado fora do produto? | [Upstreams](UPSTREAMS.md) |

## Prompt universal de retomada

> Leia AGENTS.md, LLM_CONTEXT.md, CURRENT_STATE.md e NEXT_ACTION.md, nessa ordem. Informe o snapshot, a fase, os fatos verificados e os bloqueios. Recupere pelo identificador apenas a evidência necessária à próxima missão e compare o SHA-256 quando houver. Preserve a diferença entre medida, parecer e aceite humano. Execute somente o escopo autorizado, respeite as regras de acesso e registre o resultado. Use a ficha do plano e o índice público quando precisar de detalhe.
