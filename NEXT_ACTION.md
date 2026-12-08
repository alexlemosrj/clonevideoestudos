# Próxima missão · correção estática de P10

Prepare e avalie uma edição localizada de F0329 para aplicar a aparência de cabelo e traje comum de Iara, preservando o gesto de marcha. A proposta explora composição local offline com o acervo existente. A entrega é um parecer de candidato estático para decisão humana.

## Pré-condições e entradas

- Confirme o [estado atual](CURRENT_STATE.md) e o aceite do P9-S1.
- Leia a [ficha de P10](experiments/P10.md), as [regras](AGENTS.md) e a [matriz de direitos](RIGHTS_PROVENANCE.md).
- Recupere F0329, a dorsal REF-H01-BACK-V1, o JPEG P10-VR-A e seu parecer pelo [índice de evidências](EVIDENCE_INDEX.json). O custodiante fornece os arquivos no ambiente autorizado. Verifique cada SHA-256 antes de avaliar.
- Use F0305 e F0306, quando acessíveis, para leitura de continuidade do traje. A matriz do still é F0329.

| Entrada essencial | SHA-256 |
| --- | --- |
| F0329 | 6e3364b14f36c03a9986615ba4a0ba30430343e2e0aab112ece2b7950ab4faaa |
| REF-H01-BACK-V1 | 2d1dce84da4451483b520f783ba49fc081a11238729ea8cfd3c90fe7aaea1e7a |
| P10-VR-A | d9a25ba8aad30be9ba89960cbf0b22b5075ba2df67a817344658d5899a5a1037 |

## Procedimento

1. Compare P10-VR-A com F0329 por sobreposição sem reenquadrar. Confirme as diferenças dos braços, pés e silhueta. Use a dorsal e o retorno somente para aparência dentro da zona visível autorizada.
2. Delimite cabelo e partes do traje comum dentro do contorno de F0329. Preserve pele visível, mãos, pés, recorte, eixo, sombra, luz e foco.
3. Teste uma composição interna e registre o método. Confira se os pixels protegidos vieram da matriz. Nomeie a variante como derivado e mantenha a origem verificável.
4. Aplique a triagem da arquitetura e faça a avaliação visual de pose, contato dos pés, escala, perspectiva, luz, foco e integração. Se houver ambiguidade, indique o que ficou indeterminado.
5. Entregue comparação, máscara ou delimitação, hashes, medidas e parecer. O Product Owner decide o aceite estático.

## Aceite e interrupção

A edição altera somente a aparência autorizada, mantém o apoio e o recorte dos pés, os braços, a ação e os marcos da cidade. A integração com luz e foco precisa ser legível na comparação. A triagem arquitetônica mede cúpula e arco em x e y e parapeito em y. A decisão do Product Owner encerra o marco.

Pare se faltar o acervo autorizado, se os hashes divergirem, se o método exigir mover a pose ou se o resultado perder a integração. Registre o bloqueio e a evidência que falta. Nova geração, consumo de créditos, publicação de mídia e execução do piloto G3-B exigem autorização própria. Preserve os resultados existentes e o histórico de reprovação.
