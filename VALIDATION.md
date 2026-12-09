# Validação do snapshot

## Recuperação de contexto isolada

Um subagente sem o histórico da conversa leu apenas START_HERE, AGENTS, LLM_CONTEXT, CURRENT_STATE e NEXT_ACTION. Respondeu os dez pontos previstos. Recuperou o produto, a fase G3-A, a diferença entre mock e aceite, a razão da pausa textual, os quatro estados, a próxima ação, as vedações, as evidências a pedir e os erros a evitar.

A recuperação distinguiu P9-S1 aceito de S2 diagnóstica. Identificou P10 aberto e P7/P2 históricos, sem promover ninguém à prova temporal. Assinalou que os hashes operacionais estavam no índice e que o teste não verificou os binários privados. A ficha de retomada passou a trazer os três hashes principais também no nível essencial. O teste usou um subagente isolado disponível na sessão. Compatibilidade com uma LLM básica específica permanece sem ensaio dedicado.

## Verificação editorial e de segurança

O conjunto de publicação é definido por lista explícita de arquivos textuais. Os controles de pré-envio verificam extensão, bytes UTF-8, JSON, caminhos relativos, correspondência de estados, hashes, indicadores de segredos e dados privados e ausência de código, patches, bundles, compactados e mídia. Direitos de redistribuição são controlados pela matriz de proveniência. Nenhum visual integra a lista deste snapshot por falta de comprovação pública por ativo.

O MANIFEST registra o SHA-256 e o tamanho dos arquivos publicados. O próprio manifesto é coberto pelo commit do Git. Este ensaio mede a capacidade de retomar pela documentação. As contagens da suíte de engenharia em HISTORY são evidências históricas. [Manifesto](MANIFEST.json) · [Governança](AGENTS.md) · [Direitos](RIGHTS_PROVENANCE.md).

## Revisão local 2026-12-08.2

Foram conferidos os 28 arquivos textuais do manifesto de origem. A prova privada passou na conferência de entradas e lacres, na verificação de links locais do comparador e na análise de sintaxe JavaScript. O replay reproduziu seis arquivos por SHA-256. Os quatro controles da régua repetiram os deslocamentos e os estados arquivados. A maior diferença absoluta de correlação dos controles em relação ao registro anterior foi 0.00004065. O histórico lacrado permaneceu preservado.

A revisão local conserva somente o conjunto documental permitido. O comparador, máscaras, imagens e a reprodução ficam no pacote privado. P10-L1 tem avaliação técnica e parecer visual e aguarda aceite humano.

## Snapshot 2026-12-08.3

A leitura de S009 conferiu SHA-256, resolução, taxa e PTS no arquivo original via ffprobe. O HTML privado de P10 tem apenas imagens incorporadas e o ZIP foi reaberto para conferir os bytes dos PNGs originais. P7 e P2 passaram em diferença de pixels fora da máscara e inspeção estática. Nenhum resultado externo ou temporal foi produzido. A publicação inclui somente documentação sanitizada, com links relativos e manifesto atualizado.

## Snapshot 2026-12-08.4

Conferidos hashes das matrizes e variantes, igualdade fora das quatro máscaras, quatro PNGs exportados e 29 imagens incorporadas ao HTML autocontido. A lógica de ajuste da camada e opacidade foi exercitada localmente. A central abriu no Chrome. S009 tem 13 insumos inventariados e 120 entradas consecutivas verificadas no mapa PTS. O vídeo de origem foi conferido por SHA-256 e metadados de stream. A execução do piloto continua pendente.

## Snapshot 2026-12-08.5

Os três PNGs corrigidos preservaram os pixels fora das máscaras antes da codificação. Os hashes dos PNGs, máscaras e pranchas foram conferidos. P10 repetiu o deslocamento zero nos cinco eixos de arquitetura. A seção da central e o arquivo de P9-S1 preservaram seus bytes. As três comparações foram abertas no Chrome. Nenhum piloto temporal foi executado.

## Snapshot 2026-12-08.6

Conferidos os SHA-256 dos 13 insumos do manifesto privado, do manifesto, do roteiro, de P10-L2 e de sua máscara de correção. Os 120 pares do mapa respeitam a cadência de 512 ticks na timebase 1/12288. FFprobe confirmou o raster 360 × 640 e 24 fps da fonte. As APIs LK, DIS, afim parcial e remapeamento estavam disponíveis no OpenCV local. A conferência abrangeu metadados e integridade dos insumos. A execução temporal aguarda autorização.

## Snapshot 2026-12-08.7

Conferidos os 120 pares por PTS em ambos os MP4s, 5,000 s a 24/1 fps e posição dos painéis contra o raster decodificado. Rechecadas a guarda de P10-L2, a reprodução das âncoras e a ausência de alterações RGB fora das guardas. A calibração detectou o pulso conhecido em todos os pares de controle. P9-v2 confirmou F0250 e perdeu legibilidade com a rotação. O comparativo privado foi aberto no Chrome. O gate experimental reprovou. [Resultado](experiments/S009_PILOTO.md).

## Snapshot 2026-12-08.9

Rechecados os 23 lacres privados de S009 (`23/23` íntegros) e os 3 lacres do pacote generativo e da previs (`3/3` íntegros: `S009-PACOTE-GENERATIVO`, `PREVIS-15S-PARECER`, `PREVIS-15S-MAPA`). Conferida a integridade da linha do tempo da previs contra a decupagem (360 quadros, 9 tomadas `S001–S009`, 8 cortes físicos, 24/1 fps, `pts_fim_exclusivo = 184320`). Revisadas em leitura as condições dos provedores sem geração, envio de ativos ou exposição de saldos pessoais. Validados manifesto, JSONs, links relativos e sanitização do acervo público.

## Snapshot 2026-12-08.11

Verificadas via `ffprobe` as duas versões MP4 da previs esquemática de 15 s (`PREVIS-15S-MP4-AUDIO-GUIA` e `PREVIS-15S-MP4-SILENCIOSA`): 360 × 640, `24/1` fps, `360` quadros, `timebase 1/12288`, PTS contíguos `0..183808` em passo `512` ticks, `15,0 s` e zero frames brutos do filme original. Lacres conferidos: `9/9` entregáveis da previs 15 s, `3/3` pacote/previs (`2026-12-08.8`) e `23/23` piloto S009 (`2026-12-08.7`). Teste simulado de recuperação cold-start executado por agente `research` isolado: `PASS` nos 6 critérios do `CHECKPOINT_PROTOCOL.md`, com completude de hashes reforçada no checkpoint subsequente e confirmação explícita de ausência de daemon no SO. Manifesto, JSONs, links relativos e sanitização validados antes do envio.

## Snapshot 2026-12-08.12

Verificadas via `ffprobe` as versões MP4 da **Previs Visual V2 (15 s)** (`PREVIS-V2-15S-AUDIO-GUIA` e `PREVIS-V2-15S-SILENCIOSA`: `360 × 640`, `24/1` fps, `360` quadros, `timebase 1/12288`, PTS `0..183808` passo `512`, `15,0 s`, `wall = 20,088 s`, `cpu = 10,500 s`, custo `US$ 0`) e da **Microprova de Generalização `G001`** (`G001-MP4-AUDIO-GUIA` e `G001-MP4-SILENCIOSA`: `360 × 640`, `24/1` fps, `96` quadros, `timebase 1/12288`, PTS `0..48640` passo `512`, `4,0 s`, `wall = 5,325 s`, `cpu = 2,375 s`, custo `US$ 0`). Contratos P1.4 (`build_plan` + `validated_plan_inputs`) validados com `PASS` em `CinematicPlan@6` para `G001` sem alteração do motor. Conferidos SHA-256 dos 4 retornos R2 inéditos (`P2-R2`, `P7-R2`, `P9-R2`, `P10-R2`), 23 entregáveis lacrados em `SHA256SUMS-V2-E-GENERALIZACAO` e checkpoints locais `CP-006..CP-010` via `checkpoint_helper.py` (`PASS`). Manifesto, JSONs, links relativos e sanitização validados antes do envio.

## Snapshot 2026-12-08.13

Handoff de encerramento (`HANDOFF-ENCERRAMENTO-2026-12-08`) gravado sem iniciar novos experimentos, gerações ou testes repetitivos, mantendo `CP-010` e `SHA256SUMS-V2-E-GENERALIZACAO` intactos, custo externo `US$ 0`, todos os gates preservados e manifesto, JSONs, links relativos e sanitização auditados antes do envio.

## Snapshot 2026-12-09.1

Verificado `CP-011` (`PASS`, 7 artefatos) e conferidos por SHA-256 os insumos oficiais de Iara e Mia (`REF-H01-FRONT`, `REF-H01-BACK-V1`, `REF-F01-MASTER-V1`, `REF-F01-NEUTRO`). Validado `--dry-run` (`PASS`) do pipeline incremental da timeline de 15 s (`360` quadros, `9` tomadas, `8` cortes físicos, `timebase 1/12288`, `PTS 0..183808`, `0` frames do benchmark, `159` q provisórios estáticos, `201` q esquemáticos, `NO-GO` artístico vigente). Gravados checkpoints incrementais `CP-012`..`CP-014` via `checkpoint_helper.py` e auditados manifesto, JSONs, links relativos e sanitização antes do envio.

## Snapshot 2026-12-09.2

Concluído o lote de geração gratuita no Google Flow via Microsoft Edge (`7` keyframes 1K `768x1376` em `Nano Banana 2.1`, modo Imagem, `0 créditos`, custo externo `US$ 0,00`, `0` frames do benchmark). Validada a correção da trança de Iara em `KF-S009-TURN_try2` (resolução em 2ª tentativa após `try1` reprovada) e conferido `--dry-run` (`PASS`: `360` quadros, `9` tomadas, `8` cortes físicos, `10` hashes verificados, `7` candidatos técnicos, `NO-GO` artístico preservado). Auditados os checkpoints `CP-019`–`CP-021` (`within_limits=false` por `elapsed_minutes > 10.0`), mantendo manifesto, JSONs, links relativos e sanitização aprovados antes do envio.

## Snapshot 2026-12-09.3

Revisão focada concluída a custo zero (`0 créditos` no Google Flow via Microsoft Edge CDP): `KF-S006_try3`, `KF-S008A_try2` e `KF-S003_try3` inspecionadas visualmente e aprovadas em `TECH_PASS` 13/13 (`ARTISTIC_ACCEPTANCE_PENDING`, total de 13 tentativas arquivadas em 7 keyframes). Conferido SHA-256 intacto de `S009-PREFLIGHT-WAN22` (0 vídeos gerados). Validado `--dry-run` da timeline mestre (`PASS`: `360` quadros, `9` tomadas, `8` cortes, `10` hashes verificados, `7` candidatos técnicos, `0` benchmark, `NO-GO`). Storyboard atualizado verificado no Edge (`21/21` imagens carregadas, `broken=[]`), cadência de checkpoints `within_limits=true` e auditoria de sanitização/links/hashes aprovada antes do envio.

## Snapshot 2026-12-09.4

Checkpoint de pausa `CP-048` gravado e verificado via `checkpoint_helper.py verify` (`PASS`, `9` artefatos conferidos por SHA-256, `within_limits=true`, `background_service_installed=false`). Lacre `SHA256SUMS-PAUSA-2026-12-09` gerado para `30` arquivos da sprint e governança do repositório principal confirmada (`governança ok`), mantendo custo externo `US$ 0,00`, `NO-GO`, `G3-B` e `G4` bloqueados.
