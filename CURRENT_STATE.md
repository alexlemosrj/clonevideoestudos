# Estado atual

**Snapshot 2026-12-08.3 · G3-A estático em andamento.** Referência de engenharia P1.4, checkpoint `761c1ba`, com R3.1 preservada no ambiente autorizado. R3.2 está suspensa. [Histórico](HISTORY.md)

| Plano | Matriz | Estado vigente | Evidência |
| --- | --- | --- | --- |
| P9 | F0250 | S1 aceita pelo Product Owner como still final | [P9](experiments/P9.md) |
| P10 | F0329 | P10-F0329-L1 aguarda aceite humano e tem comparação privada portátil. P10-VR-A segue reprovado em passada e recorte. P10-R2 altera escala e enquadramento | [P10](experiments/P10.md) |
| P7 | F0137 | F0137-L0 é diagnóstico local de aparência e oclusão. P7-R2 continua histórico sem aceite | [P7](experiments/P7.md) |
| P2 | F0017 | P2-F0017-L1 é diagnóstico local. Aparência parcial. P2-R2 continua reprovado em gesto e contato | [P2](experiments/P2.md) |

- **Implementado no protótipo.** Leitura de referência e tempo, direção por plano, identidade, figurino por estado, atuação observável, fotografia, arte, previs e emissão de pacote manual/mock. [Arquitetura](ARCHITECTURE.md)
- **Testado tecnicamente.** A R3.1 registrou 89/89 no Cinematic Director e governança verde. A suíte global registrou 37/38 devido a um symlink em ambiente Windows com Drive. A P9-v2 foi exercitada com oito controles sintéticos. A triagem arquitetônica de P10 passou em quatro controles. [Capacidades](CAPABILITY_MATRIX.md)
- **Comprovado artisticamente.** Aceite estático somente para P9-C-P-A-S1, composição localizada no F0250 a partir de um retorno real. S2 passou tecnicamente e ficou como diagnóstico.
- **Experimental.** Visual Remake com edição direta pelo Flow, uso experimental do Chrome e composição local no P9. O editor observado ofereceu recorte e prompt. O pincel na configuração exigida ficou sem confirmação. A integração automática com o provedor segue futura.
- **Medição de P10-L1.** A correção interna alterou 17.110 pixels, com 0 px nos eixos de cúpula, arco e parapeito aferidos e 0 de 212.911 pixels alterados fora da máscara. A reprodução gerou arquivos derivados idênticos.
- **Parecer visual de P10-L1.** Passada, braços, pé na borda, sombra e perspectiva acompanham F0329. O colete tem textura simplificada e a adaptação do cabelo é tonal. A equivalência artística com a dorsal aguarda apreciação humana.
- **Pendências de evidência.** Nove retornos de geração e três composições no inventário anterior, mais dois diagnósticos locais em destaque. P7 e P2 seguem sem retorno novo de geração. Os dois retornos textuais de P9 permanecem sem arquivos localizados.
- **Bloqueios.** G3-B permanece bloqueado pelos aceites pendentes de P10, P7 e P2 e pela autorização temporal própria. G4 aguarda as provas do piloto. A revisão pública de fotografias precisa dos arquivos privados autorizados. [Índice de evidências](EVIDENCE_INDEX.json)

[Próxima missão](NEXT_ACTION.md) · [Estado para ferramentas](PROJECT_STATE.json).

- **Prova local de P7.** 62.921 pixels editados e zero alterações fora da máscara. A região direita protegida preserva a leitura de Mia, asa e coluna. A adaptação é tonal e o desfoque da matriz permanece visível. [P7](experiments/P7.md)
- **Prova local de P2.** 1.820 pixels editados no cabelo e no interior das bochechas e zero alterações fora da máscara. Mãos, polegares, boca e a faixa do contato foram preservados. A identidade facial permanece indeterminada. [P2](experiments/P2.md)
- **Provedores e S009.** Flow sem saldo informado pelo Product Owner. Os demais saldos não foram verificados em conta. Desembolso nesta sessão de US$ 0. Proposta de 120 quadros a 24 fps, primeiro por composição local de custo externo zero. Wan Animate Replace é o candidato externo condicional. [Matriz](PROVEDORES_VISUAL_REMAKE.md) · [Proposta](experiments/S009_PILOTO.md)
