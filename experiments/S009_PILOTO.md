# S009 · preparação do piloto temporal local

**G3-B bloqueado.** Snapshot 2026-12-08.5. Fonte, mapa de 120 posições por PTS, insumos estáticos e roteiro de inspeção conferidos. Os recursos privados podem ser recuperados pelos IDs S009-ENTRADAS-E-PTS e S009-PREPARACAO-LOCAL. [Índice](../EVIDENCE_INDEX.json)

## Trecho e referências

O original FILME-PLANETA-LIBRA foi conferido por SHA-256 e leitura de PTS, em 360 × 640, 24 fps e timebase 1/12288. O mínimo que contém P9 e P10 tem **80 quadros, F0250–F0329, 3,333 s**. O piloto proposto usa **F0250–F0369, 120 quadros e 5,000 s**, com F0370 como fim exclusivo. Os 40 quadros posteriores a F0329 permitem avaliar a marcha após o marco dorsal. O fim catalogado da tomada é F0374.

| Marco | Índice desde F0250 | PTS original | Papel |
| --- | ---: | ---: | --- |
| F0250 | 0 | 129024 | Abertura. Comparar geometria, expressão e identidade com P9-C-P-A-S1, still aceito |
| F0305 | 55 | 157184 | Último quadro antes do limiar |
| F0306 | 56 | 157696 | Primeiro quadro do limiar. Comparar o avanço sem salto |
| F0329 | 79 | 169472 | Chegada dorsal. P10-F0329-L2 é o candidato estático com recomendação de aceite |
| F0369 | 119 | 189952 | Último quadro proposto |
| F0370 | 120 | 190464 | Fim exclusivo |

REF-H01-FRONT ancora a identidade de Iara. REF-H01-BACK-V1 orienta a aparência dorsal e o traje comum. P9-S1 é a referência do close aprovado. P10-L2 é o candidato dorsal e só pode virar referência vinculante após aceite específico. O manifesto privado da preparação registra L1 como insumo histórico. L2 e sua máscara constam do índice.

## Capacidades disponíveis e trabalho pendente

| Operação | Estado |
| --- | --- |
| Ingestão e conferência de tempo | FFprobe/FFmpeg, leitor de referência do checkpoint P1.4 e mapa de PTS verificado. Fonte conferida por SHA-256 e metadados de vídeo |
| Composição e máscaras estáticas | Guardas internas, suavização e aplicação por zona demonstradas em P9/P10. Zero alterações RGB fora das zonas no raster pré-codificação |
| Geometria e integração estática | P9-v2 para close e triagem de marcos arquitetônicos do P10 para a dorsal |
| Rastreamento óptico | LK piramidal, DIS, transformação afim robusta e remapeamento disponíveis na instalação OpenCV. Execução temporal do plano pendente |
| Integração temporal | Pendentes máscaras intermediárias e de oclusão, propagação por zona, tratamento de baixa confiança, composição em lote e inspeção por PTS |

## Execução futura após autorização

1. Guiar rosto, cabelo e tecidos nos marcos já verificados. Revisar a virada em torno de F0290, o par adjacente F0305/F0306, a chegada dorsal F0329 e F0369. A partir de F0341, proteger o título onde visível.
2. Propagar cada máscara em ambas as direções com verificação de ida e volta. Reancorar nas mudanças de perspectiva, no desocultamento e quando as duas direções divergirem. Preservar a ordem de oclusão de cabelo, rosto, braços, tecido e limiar.
3. Transportar somente a correção de aparência. Conservar luz, foco, câmera, eixo, passada, braços, apoio, sombra, parapeito e a revelação progressiva da cidade. Manter suavização dentro das máscaras e revisar halos, deformações e cintilação em movimento e por quadro.
4. Parear cada frame ao PTS de origem na timebase 1/12288. O PTS de saída começa em zero e sobe 512 ticks por quadro. Exigir 120 correspondências sem lacunas, duplicatas ou interpolação e zero diferenças RGB fora das guardas antes de codificar. Reaplicar a régua de arquitetura apenas onde os marcos são visíveis no PTS correspondente.

Custo de serviço externo US$ 0. O recorte é uma única tomada a 24 fps sem transição. O piloto depende dos quatro aceites estáticos e de autorização explícita do Product Owner. [Estado](../CURRENT_STATE.md) · [Direitos](../RIGHTS_PROVENANCE.md).
