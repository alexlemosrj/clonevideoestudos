# Governança do acervo de continuidade

## Objetivo e papéis

O InfinityAI Cinematic Director transforma uma intenção ou referência audiovisual em direção por plano, com fotografia, atuação e continuidade verificáveis. O Product Owner decide o escopo, autoriza execução e despesa, aceita resultados e confirma direitos de publicação. Agentes recuperam evidência, documentam, propõem correções e conferem a coerência entre estado e artefatos.

Este repositório é um acervo documental público. A manutenção do produto e a recuperação de seu código pertencem ao ambiente privado autorizado.

## Qualidade de evidência

- Classifique afirmações como observação, hipótese, recomendação ou decisão. Cite a versão da régua e o identificador da evidência.
- Registre separadamente teste com mock, teste técnico em arquivo real, avaliação visual e aceite humano. Uma aprovação tem escopo explícito de plano, variante e etapa.
- Quando um arquivo estiver ausente ou uma leitura for ambígua, declare o estado. Preserve variantes reprovadas e decisões anteriores.
- Consulte o histórico e as falhas antes de retomar. Refaça investigação encerrada somente se uma evidência nova mudar a questão ou se o Product Owner reabrir o escopo.
- A aprovação estática exige critérios e aceite humano. G3-B exige os quatro aceites estáticos e autorização temporal específica.

## Acesso e publicação

- Exclua das publicações código, patches, testes internos, bundles, configurações sensíveis, credenciais, logs brutos, dados pessoais e caminhos privados.
- Publique um ativo visual somente com origem e direito de redistribuição comprovados para o público pretendido. Aceite artístico e licença são decisões independentes.
- Para mídia privada, registre ID, papel, hash verificado e limitação. Solicite acesso ao custodiante pelo canal autorizado do projeto.
- Exija autorização específica para nova geração, gasto ou piloto temporal. A rota manual e sua automação experimental no navegador preservam esse limite.
- Antes de enviar documentação, confirme o destino de estudos, use uma lista explícita de arquivos, verifique links, JSON, hashes, segredos e direitos. Preserve o histórico do destino e use avanço normal da branch.

## Encerramento de sessão

Atualize CURRENT_STATE, NEXT_ACTION e PROJECT_STATE juntos. Ajuste LLM_CONTEXT quando a próxima sessão depender de novo conhecimento. Registre a decisão em DECISIONS, o resultado na ficha do plano e a mudança em CHANGELOG. Verifique a coerência dos gates, reconfira direitos e atualize MANIFEST. Publique somente o snapshot autorizado e confira a leitura remota.

## Checkpoints durante o trabalho (obrigatório)

Siga [CHECKPOINT_PROTOCOL.md](CHECKPOINT_PROTOCOL.md) em todas as sessões: checkpoint local a cada evento relevante e no máximo a cada 10 minutos ou 5 operações; publicação sanitizada por marco e até 30 minutos quando houver mudança material. Registre síntese de justificativas técnicas e evidências, não raciocínio privado ou logs brutos. Não espere o encerramento.
