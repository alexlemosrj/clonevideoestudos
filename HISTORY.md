# Histórico técnico e artístico

Os checkpoints abaixo identificam registros preservados no ambiente autorizado. As contagens de testes são evidência histórica.

| Marco | Referência e resultado |
| --- | --- |
| G0 · descoberta | Fechado com ressalva. Comparou dez prompts por plano e analisou 373 quadros na faixa inicial entre 376 decodificados. Uma prova parcial abrangeu 52 quadros. Nove takes antigos de comparação continuavam sem arquivos recuperados e faltava uma geração própria de P2 naquele baseline. |
| G1 · auditoria | Auditoria estática aprovada. Foram indexados 483 arquivos e 59 grupos de capacidade em cinco upstreams. O estudo de código e documentação não equivale a integração ou execução. |
| G2 · offline | `52f3579`. Leitura por hash e PTS, geometria de câmera, espelho e oclusões, previs, aprovação, pacote manual e mock. |
| P0.1 · entidades | `d2ba99c`. Referências por papel, entidades independentes, oclusão e atributos com dono. |
| P0.2 · estados | `e4e0fce`. Estado de personagem, eventos por faixa e continuidade. |
| P1.1 · atuação | `0a64db4`. Atuação observável por entidade e intervalo. |
| P1.2 · fotografia | `3ef7e70`. Marcadores, foco e trajetória. A etapa teve aprovação própria. |
| P1.3 · arte | `6a5e1b0`. Bíblia de mundo, ambientes e materiais. 72/72 testes específicos. |
| P1.4 · qualidade | `761c1ba`. Contrato, critérios, evidência de integridade, revisão humana e correção protegida. 84/84 testes específicos. |
| G3-A R1 | Rodada inicial sem aceite artístico. Aprendizado de P7 levou a tratar a figura alada como entidade independente. |
| G3-A R2 | Quatro PNGs preservados a partir do chat. P7, P9 e P10 foram candidatos históricos. P2 pediu correção de atuação e contato. |
| G3-A R3 | Quatro prompts mock, 70 critérios (56 estáticos e 14 temporais) e 13 referências. Pacote manual recusou uma previs vinculada a plano diferente. Retornos reais daquela revisão pendentes. |
| G3-A R3.1 | Corrigiu vínculo plano e quadro, direção visual, ordem de referências e critérios. 25 marcos esquemáticos, pacote v6, 82 critérios e 89/89 testes específicos. O aceite da previs P9 permitiu compilar somente esse ensaio. |
| R3.2 | Suspensa. Oficina adiada até obter referências aprovadas no escopo próprio. |
| Visual Remake | Edição direta, revisão da métrica P9-v2, variantes M e P, composição local, aceite do P9-S1 e reprovação do P10 recente por pose e recorte. |

A governança ficou verde nos registros de P1.3, P1.4 e R3.1. A suíte global 37/38 registrou falhas de symlink no Windows. Nos checkpoints P1.3/P1.4, o erro foi de privilégio. Na R3.1, o Drive informou limitação de criação de link simbólico. Os controles históricos em ambiente com privilégio passaram no grupo afetado. Essas ocorrências delimitam o ambiente de teste.

Há menções a ensaios sem referência, com parâmetros, arquivo e resultado comparável ainda insuficientes para atribuir um efeito. Os dois retornos textuais de P9 em R3.1 pertencem a uma rota de três anexos, com falha de enquadramento relatada. A recuperação de seus arquivos continua pendente.

[Upstreams](UPSTREAMS.md) · [Experimentos reais](experiments/README.md) · [Estado atual](CURRENT_STATE.md).
