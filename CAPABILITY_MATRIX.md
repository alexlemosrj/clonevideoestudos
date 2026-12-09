# Capacidades e maturidade

| Capacidade | Estado | Evidência e limite |
| --- | --- | --- |
| Ingestão, tempo e referência | Implementada e testada offline | G2 conferiu hash, PTS e decupagem da amostra |
| Identidade e referências por função | Implementada e testada offline | P0.1 distingue entidades, oclusão, papéis e atributos exclusivos |
| Estado e continuidade planejada | Implementada e testada offline | P0.2 vincula estado, evento, intervalo e evidência |
| Atuação observável e fotografia | Implementada e testada offline | P1.1 e P1.2 registram pose, alvos, câmera, luz, foco e trajetória |
| Direção de arte | Implementada e testada offline | P1.3 descreve ambiente, material e mudança de estado |
| Previs e pacote de trabalho | Implementados e testados offline | R3.1, Previs V1 (360 q) e **Previs V2** (159 q com placas inéditas estáticas + PiP V1 e 201 q com lacunas). Acabamento fotorrealista depende de geração |
| **Generalização cinematográfica (9 operações)** | **Reutilizável e demonstrada fora do benchmark** | **Microprova `G001`** (`96 q`, `4,0 s`, `CinematicPlan@6`) validou enquadramento, escala, eixo, câmera `compound`, perspectiva, profundidade, rack focus, blocking e iluminação fora de *Planeta Libra* (não comprova interpretação universal de qualquer vídeo) |
| **Oclusão e continuidade entre planos** | **Reutilizável, mas ainda não testada fora do benchmark** | Validadas no benchmark (`S002→S003`, `S007`, `S009 P9→P10`); pendentes de prova multi-tomada inédita |
| **Transições além de corte seco/contínuo** | **Dependente de implementação** | Contratos atuais suportam apenas `hard-cut` e `join="continuous"` |
| **Atuação fotorrealista e direção de arte realista** | **Dependente de geração visual** | Camadas declarativas reutilizáveis; execução realista de rosto, mãos, tecidos e arquitetura depende de geração ou captura |
| Rubrica e parecer | Implementados e testados offline | P1.4 e R3.1 registram critérios, evidência, correção escopada e revisão humana |
| Operação Flow pelo Chrome | Demonstrada experimentalmente | Rodadas reais de imagem com configuração conferida. Integração definitiva futura |
| Composição estática localizada | P9 aceito e P10-L2 avaliado | Transferência de trama e costura registrada no dorso. Aceite estático recomendado para P10-L2 |
| Aplicação determinística em P7 e P2 | Demonstrada em diagnósticos estáticos | P7-L1 retém profundidade com transição de colete visível. P2-L2 retém gesto com evidência de identidade insuficiente |
| Avaliação documental multiprovedor | Concluída no escopo de sete opções | Capacidades e preços publicados. Saldo, qualidade e compatibilidade prática permanecem por confirmar |
| Pesquisa temporal de S009 | Executada e reprovada | 120 pares de PTS, 5 s e zero alterações RGB fora das guardas. Cobertura facial e estabilidade de cabelo e traje insuficientes. G3-B bloqueado |

[Histórico de testes](HISTORY.md) · [Visual Remake](experiments/README.md).

[Provedores](PROVEDORES_VISUAL_REMAKE.md) · [Piloto S009](experiments/S009_PILOTO.md).
