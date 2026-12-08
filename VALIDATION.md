# Validação do snapshot

## Recuperação de contexto isolada

Um subagente sem o histórico da conversa leu apenas START_HERE, AGENTS, LLM_CONTEXT, CURRENT_STATE e NEXT_ACTION. Respondeu os dez pontos previstos. Recuperou o produto, a fase G3-A, a diferença entre mock e aceite, a razão da pausa textual, os quatro estados, a próxima ação, as vedações, as evidências a pedir e os erros a evitar.

A recuperação distinguiu P9-S1 aceito de S2 diagnóstica. Identificou P10 aberto e P7/P2 históricos, sem promover ninguém à prova temporal. Assinalou que os hashes operacionais estavam no índice e que o teste não verificou os binários privados. A ficha de retomada passou a trazer os três hashes principais também no nível essencial. O teste usou um subagente isolado disponível na sessão. Compatibilidade com uma LLM básica específica permanece sem ensaio dedicado.

## Verificação editorial e de segurança

O conjunto de publicação é definido por lista explícita de arquivos textuais. Os controles de pré-envio verificam extensão, bytes UTF-8, JSON, caminhos relativos, correspondência de estados, hashes, indicadores de segredos e dados privados e ausência de código, patches, bundles, compactados e mídia. Direitos de redistribuição são controlados pela matriz de proveniência. Nenhum visual integra a lista deste snapshot por falta de comprovação pública por ativo.

O MANIFEST registra o SHA-256 e o tamanho dos arquivos publicados. O próprio manifesto é coberto pelo commit do Git. Este ensaio mede a capacidade de retomar pela documentação. As contagens da suíte de engenharia em HISTORY são evidências históricas. [Manifesto](MANIFEST.json) · [Governança](AGENTS.md) · [Direitos](RIGHTS_PROVENANCE.md).
