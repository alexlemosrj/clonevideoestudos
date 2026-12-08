# S009 · preparação do piloto temporal local

**G3-B bloqueado.** Snapshot 2026-12-08.6. A proposta de pesquisa isolada aguarda autorização específica. Fonte, mapa de 120 posições por PTS, insumos estáticos e roteiro de inspeção conferidos. Os recursos privados podem ser recuperados pelos IDs S009-ENTRADAS-E-PTS e S009-PREPARACAO-LOCAL. [Índice](../EVIDENCE_INDEX.json)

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

REF-H01-FRONT ancora a identidade de Iara. REF-H01-BACK-V1 orienta a aparência dorsal e o traje comum. P9-S1 é a referência do close aprovado. P10-L2 é o candidato dorsal e só pode virar referência vinculante após aceite específico. O manifesto privado lacrado registra L1. Adicionar em registro derivado L2 como candidato e conferir a guarda efetiva contra F0329. A guarda de L1 deve ser combinada com a máscara da correção L2, sempre subordinada às proteções da tomada.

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
2. Propagar cada máscara em ambas as direções com verificação de ida e volta. Estimar o registro local por zona e reancorar quando a perspectiva mudar, uma superfície reaparecer ou as duas direções divergirem. Em baixa confiança, conservar a matriz na região afetada e registrar o PTS. Preservar a ordem de oclusão de cabelo, rosto, braços, tecido e limiar.
3. Transportar somente a correção de aparência. Conservar luz, foco, câmera, eixo, passada, braços, apoio, sombra, parapeito e a revelação progressiva da cidade. Manter suavização dentro das máscaras e revisar halos, deformações e cintilação em movimento e por quadro.
4. Parear cada frame ao PTS de origem na timebase 1/12288. O PTS de saída começa em zero e sobe 512 ticks por quadro. Exigir 120 correspondências sem lacunas, duplicatas ou interpolação e zero diferenças RGB fora das guardas antes de codificar. Reaplicar a régua de arquitetura apenas onde os marcos são visíveis no PTS correspondente.

## Critérios do ensaio

- **Relógio e proteção.** Exigir 120 pares de PTS em ordem e passo de 512 ticks de origem e saída, 360 × 640, 24/1 fps e duração visual de 5 s. Sem quadros pulados, duplicados, interpolados ou reenquadrados. Comparar RGB no raster antes do MP4 e exigir zero pixels divergentes fora das guardas autorizadas, inclusive nos elementos protegidos dentro da silhueta. A auditoria usa guardas definidas a partir do original e independentes do mapa de pixels alterados.
- **Cobertura e identidade.** Inspecionar F0250, a virada em torno de F0290, F0305/F0306, F0329, F0341 e F0369. Conferir a aparência do close contra P9-S1 e a dorsal contra o candidato P10-L2. Registrar visibilidade por atributo e PTS. No close, usar traços faciais legíveis. Na dorsal, avaliar o que se resolve de trança, cabelo e figurino. Atributos oclusos, fora do quadro ou indeterminados ficam sem confirmação. Perda de cobertura em zona obrigatória visível, troca de identidade ou incompatibilidade de raccord reprova o ensaio.
- **Movimento e acabamento.** Reaplicar os limites vigentes de P9-v2 no close e a régua de arquitetura de P10 onde os marcos forem legíveis. Acompanhar cabeça, braços, passos, apoios, sombra, recorte, cidade e ordem das oclusões na íntegra. Marcar cada ocorrência de halo, vazamento, deformação ou salto de máscara por PTS. Exigir zero ocorrências confirmadas. Para cintilação, medir a variação da correção de aparência entre pares rastreados, descontando a variação do original. Antes do primeiro resultado, calibrar e registrar o limite por zona com controle estável e alteração intermitente conhecida. Exigir zero excedências nos pares avaliáveis de superfície comum. Ausência de controle mensurável ou de evidência suficiente nos marcos obrigatórios impede o parecer de sucesso.

Saída prevista após autorização experimental. MP4 visual de 5 s e comparação privada sincronizada com o original a 1×, com ocorrências por PTS. O custo externo é zero e o áudio fica preservado na fonte. G3-B continua sujeito aos quatro aceites e à autorização específica. [Decisão e autorização proposta](../NEXT_ACTION.md) · [Direitos](../RIGHTS_PROVENANCE.md).
