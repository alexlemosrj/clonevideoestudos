# Aprendizados

- **Papel de referência é parte da instrução.** A matriz de uma tomada ancora geometria e fotografia. Uma frontal governa identidade. Uma dorsal governa a aparência visível no estado de traje correspondente. Imagens de passagem podem servir só à avaliação.
- **Foco muda a medição facial.** No P9, comparar medidas de olho com definições distintas produziu leituras incompatíveis. Fixar a definição, medir fundo e equalizar o foco de forma controlada melhora a interpretação.
- **Integração óptica pode reprovar geometria aprovada.** P9-C-P-A tinha o olho dentro da régua, com fundo, halo e detalhe reprovados. Uma nota única esconderia a causa.
- **Um bom cenário pode coexistir com atuação diferente.** P10-VR-A manteve os marcos arquitetônicos medidos e mudou braços e passada. O apoio e o recorte dos pés precisam de verificação própria.
- **Edição híbrida pode preservar áreas protegidas.** A composição S1 usa a matriz e um retorno real com transição interna. O mesmo método exige nova prova quando a pose ou geometria muda.
- **Incerteza é informação.** O queixo em F0250, a leitura horizontal de uma borda lisa e a óptica em P7 pedem limites diferentes. Controles sintéticos testam um método com efeito conhecido.
- **Original, derivado e decisão têm IDs diferentes.** O arquivo de provedor, a composição e o aceite humano devem continuar verificáveis em separado.
- **Capacidade de interface é observacional.** Crop, prompt e indicação de custo vistos em determinada rodada descrevem aquele modo e momento. Procure evidência antes de usar um controle em outra execução.
- **Estático e temporal pedem provas distintas.** P9 abre S009. P10 é o marco dorsal do mesmo plano. O par adjacente F0305/F0306 exige análise do movimento original por PTS quando o piloto for autorizado.

- **Trança dorsal e lateralidade no Google Flow (`S009-TURN`):** em rotação corporal (`try1`), o modelo simplificou o penteado prendendo o cabelo mesmo com as referências anexadas. Reforçar no prompt `"ONE thick long braid clearly visible hanging down over her anatomical left shoulder and upper back, never pinned up, never a bun"` e `"five clearly defined fingers on each hand"` resolveu em 1 tentativa (`try2`) sem perder cenário nem iluminação. O mesmo princípio de explicitude anatômica + lado em quadro vale para acessórios (`S008A`) e mãos (`S006`).
- **Cadência de checkpoints exige gatilho por evento:** salvar só ao fim de múltiplas gerações viola o teto de 10 minutos (`CP-019`–`CP-021`). Gravar antes da submissão, após o retorno, após avaliação, após correção e antes de operações longas mantém a recuperabilidade contínua.

- **Foco em abas e limpeza de chips no Flow via Edge CDP:** comandos CDP em aba em segundo plano exigem `Page.bringToFront` antes de abrir popovers; a remoção de chips deve acionar `button.chip-container.click()` e a busca no picker (`input`) localiza referências antigas além dos 20 itens recentes.
- **Geometria e física de espelho plano (`S006` e `S003`):** para polegar/5 dedos sem ponta fantasma atrás da barra, instruir posição explícita do polegar vertical no lado livre + 4 dedos empilhados na frente; em espelho plano frontal, `x` é preservado (ombro esquerdo no primeiro plano reflete no lado esquerdo do reflexo) e `f/8` garante legibilidade da trança dorsal sem ocultar detalhes.

[Abordagens reprovadas](FAILED_APPROACHES.md) · [Decisões](DECISIONS.md).
