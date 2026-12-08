# Protocolo permanente de checkpoints e memória operacional

Vigente desde 2026-12-08.10. Aplica-se a Gemini, Codex e qualquer agente substituto, inclusive em tarefas longas ou com janela pequena. O objetivo é minimizar perda de trabalho, não prometer recuperação absoluta.

## Checkpoint durante a execução (obrigatório)
- No início, leia o estado remoto mais recente e reconcilie com o ambiente privado. Registre missão, escopo autorizado, checkpoint de entrada, arquivos e critérios.
- Grave um checkpoint local incremental após cada subtarefa concluída, decisão relevante, teste/erro, mudança de hipótese, retorno de provedor ou alteração de artefato; em atividade contínua, no máximo a cada 10 minutos ou 5 operações relevantes, o que ocorrer primeiro. Divida comandos longos em lotes recuperáveis quando viável.
- Antes de geração, despesa, ação externa, troca de modelo, mudança de contexto ou operação irreversível, grave o estado e as autorizações. Após cada retorno, grave imediatamente a referência e a situação real, inclusive falhas e resultados parciais. Nunca invente sucesso.
- Salve o próximo passo executável antes de começar outra subtarefa; não espere o encerramento do chat. Se o sistema sinalizar limite, falta de crédito, interrupção ou compactação, finalize um checkpoint mínimo se ainda houver capacidade.
- Use arquivos de memória privada existentes e o grafo BMAD quando disponíveis; atualize incrementalmente, sem duplicar o acervo. Não altere arquivos lacrados. Guarde novos derivados separadamente e registre hashes.
- Registro mínimo: data/hora, agente, missão/escopo, último passo concluído, próximo passo, estado dos artefatos e seus IDs/hashes, testes e resultados, bloqueios, aprovações e custos conhecidos, incertezas e contexto mínimo para retomar. Registre uma síntese das justificativas técnicas, hipóteses, alternativas descartadas e evidências que sustentam decisões; não grave transcrições de raciocínio interno ou logs brutos.

## Publicação incremental
- Checkpoints públicos sanitizados ao concluir um marco relevante e, em sessões longas, a cada 30 minutos quando houver mudanças materiais; antes de transferência ou encerramento, publique o estado consistente se autorizado e disponível. Não publique só por passar tempo sem mudanças.
- Atualize CURRENT_STATE, NEXT_ACTION e PROJECT_STATE juntos; revise LLM_CONTEXT quando necessário e registre decisões, CHANGELOG e MANIFEST. Preserve os gates, escopos de aceite e direitos. Não publicar código, mídia privada, saldos individuais, caminhos pessoais ou segredos.
- Confira a branch, hashes, links e avanço normal antes de publicar. Leia de volta o snapshot remoto. Se falhar rede, permissão ou quota, preserve o checkpoint local e marque publicação pendente; retome a sincronização na próxima sessão. Não faça force push.
- Não use o checkpoint como autorização para gerar, gastar ou executar novos escopos. Um agente por árvore de trabalho. Compare o estado remoto e local antes de retomar para evitar duplicações.
- A cadência é uma instrução operacional para agentes ativos, não um serviço em segundo plano. Se existir ferramenta local de automação autorizada, o agente pode configurar salvamento incremental privado sem modificar o núcleo do produto e testar recuperação; sem isso, execute os checkpoints explicitamente durante a sessão. Não alegue que um temporizador ou daemon foi instalado se não foi.

## Critério de retomada
Outro agente deve conseguir identificar o último passo confirmado, a próxima operação permitida, a hipótese e sua evidência, os arquivos necessários, a autorização vigente e o bloqueio sem ler o chat anterior. Em dúvida, recupere a evidência, não refaça a tarefa nem deduza aprovações.
