# Sprint 3 — Divisão em blocos

Planejamento de 20/11/2026. Em 28/11/2026, os blocos **3.1 e 3.2 estão implementados localmente** e o bloco **3.3 está em validação**. O aceite integral depende das verificações em andamento e das validações físicas adiadas.

A Sprint 3 fica organizada em dois blocos de implementação e um bloco de correção de erros e pendências das Sprints 1 e 2. As 22 histórias mantêm a prioridade baixa e os critérios de aceitação do [Backlog](Backlog). A quantidade de histórias por bloco não representa uma estimativa de esforço.

| Bloco | Foco | Escopo |
| --- | --- | --- |
| 3.1 | Rotinas pessoais, lembretes e acompanhamento | 11 histórias |
| 3.2 | Receitas, social e personalização | 11 histórias |
| 3.3 | Correções e pendências das Sprints 1 e 2 | Defeitos, retestes e validações herdadas |

Sequência prevista: **3.1 → 3.2 → 3.3**. Defeitos anteriores que impeçam uma implementação ou comprometam a preservação de dados devem ser corrigidos antes do fluxo dependente e registrados no bloco 3.3. Cada bloco de implementação inclui seus próprios testes e correções; o bloco 3.3 concentra as pendências herdadas e a regressão integrada.

## Bloco 3.1 — Rotinas pessoais, lembretes e acompanhamento

**Acompanhamento de 20/11/2026:** implementação local entregue, com testes automatizados e cenários nos emuladores API 24/36. Aceite integral pendente. Consulte [implementação, evidências e limites do bloco 3.1](Sprint-3-Bloco-1).

Ampliar os fluxos individuais sobre os registros, perfis e sincronização já existentes. Consolidar o comportamento de notificações e a aparência clara/escura antes das novas telas sociais.

| Código | História |
| --- | --- |
| [US-006](Backlog#us-006---visualizar-recomendação-de-hidratação-diária) | Visualizar recomendação de hidratação diária |
| [US-007](Backlog#us-007---receber-lembrete-para-beber-água) | Receber lembrete para beber água |
| [US-015](Backlog#us-015---visualizar-mensagem-de-boas-vindas) | Visualizar mensagem de boas-vindas |
| [US-020](Backlog#us-020---receber-lembrete-para-registrar-refeições) | Receber lembrete para registrar refeições |
| [US-023](Backlog#us-023---adicionar-e-visualizar-fotos-das-refeições) | Adicionar e visualizar fotos das refeições |
| [US-033](Backlog#us-033---realizar-treino-guiado-de-alta-intensidade) | Realizar treino guiado de alta intensidade |
| [US-042](Backlog#us-042---receber-lembrete-semanal-de-pesagem) | Receber lembrete semanal de pesagem |
| [US-043](Backlog#us-043---comparar-fotos-de-antes-e-depois) | Comparar fotos de antes e depois |
| [US-049](Backlog#us-049---registrar-oxigenação-no-sangue) | Registrar oxigenação no sangue |
| [US-053](Backlog#us-053---suspender-notificações-temporariamente) | Suspender notificações temporariamente |
| [US-070](Backlog#us-070---utilizar-modo-escuro) | Utilizar modo escuro |

**Dependências e ordem interna:** verificar os fluxos de peso, atividades, refeições e perfis das sprints anteriores; consolidar US-070 e a integração de US-053 com o modo de foco antes de validar os novos lembretes. A suspensão deve preservar os agendamentos futuros. Reutilizar o armazenamento de imagens e a sincronização existentes para fotos de refeições e evolução corporal.

**Conclusão do bloco:** validar os critérios das 11 histórias, permissões concedidas/negadas, retomada dos lembretes após suspensão, isolamento entre contas/perfis, preservação offline dos registros e fotos, temas do sistema e acessibilidade das telas alteradas. Funcionalidades já presentes devem ser conferidas contra o backlog e completadas quando necessário.

## Bloco 3.2 — Receitas, social e personalização

O [registro de implementação e validação do bloco 3.2](Sprint-3-Bloco-2) reúne as entregas, as regras de privacidade e os resultados de QA.

Concluir as extensões de receitas e os recursos de interação entre usuários. Integrar conquistas aos registros existentes e finalizar a portabilidade das configurações e a orientação de uso.

| Código | História |
| --- | --- |
| [US-026](Backlog#us-026---compartilhar-receitas) | Compartilhar receitas |
| [US-027](Backlog#us-027---receber-recomendações-de-receitas) | Receber recomendações de receitas |
| [US-028](Backlog#us-028---avaliar-receitas) | Avaliar receitas |
| [US-059](Backlog#us-059---desbloquear-conquistas) | Desbloquear conquistas |
| [US-060](Backlog#us-060---compartilhar-conquistas) | Compartilhar conquistas |
| [US-061](Backlog#us-061---adicionar-e-gerenciar-amigos) | Adicionar e gerenciar amigos |
| [US-062](Backlog#us-062---visualizar-progresso-dos-amigos) | Visualizar progresso dos amigos |
| [US-063](Backlog#us-063---interagir-com-atividades-públicas-de-amigos) | Interagir com atividades públicas de amigos |
| [US-067](Backlog#us-067---exportar-e-importar-configurações) | Exportar e importar configurações |
| [US-072](Backlog#us-072---visualizar-ajuda-e-tutorial) | Visualizar ajuda e tutorial |
| [US-073](Backlog#us-073---personalizar-cor-do-tema) | Personalizar cor do tema |

**Dependências e ordem interna:** usar receitas próprias e perfil nutricional da Sprint 2 como base para US-026–028. Implementar US-059 antes de US-060 e US-061 antes de US-062/063, respeitando a privacidade das atividades da US-036. Integrar US-073 ao tema do bloco 3.1; importar configurações da US-067 considerando metas, lembretes e suspensão. Finalizar US-072 após consolidar os fluxos que serão apresentados no tutorial.

**Conclusão do bloco:** validar os critérios das 11 histórias, acesso entre contas, amizades aceitas/removidas e atividades privadas/públicas, concessão de conquistas sem duplicação, compartilhamento, recomendações conforme perfil nutricional, exportação/importação JSON e persistência das preferências. A US-067 trata de configurações; restauração de backup completo não faz parte dessa história.

## Bloco 3.3 — Correção de erros e pendências das Sprints 1 e 2

O [registro de implementação e validação do bloco 3.3](Sprint-3-Bloco-3) acompanha as correções, a regressão e o estado dos ensaios.

Inventariar as pendências na versão que iniciar o bloco, reproduzir os defeitos, corrigir e registrar o reteste com evidência da versão final. O levantamento inicial abaixo utiliza os registros de QA disponíveis até 08/11/2026, com a correção antecipada de P01 atualizada após o bloco 3.1; ele deve ser reconciliado com eventuais correções posteriores antes da execução.

| Item | Trabalho previsto | Situação registrada / condição de conclusão |
| --- | --- | --- |
| P01 — fila bloqueada por nascimento vazio | Manter na regressão a edição do perfil sem nascimento, recuperação da fila legada, novo registro, reinício e reconexão. | Correção antecipada no bloco 3.1 em 20/11/2026: payload omite nascimento ausente e migração preserva as operações existentes. Testes registrados em [implementação e validação do bloco 3.1](Sprint-3-Bloco-1). Reabrir se houver regressão. |
| P03 — concordância nos relatórios | Corrigir singular/plural no resumo e conferir textos no app e nos PDFs aplicáveis. | Corrigido em 28/11/2026. Zero, um e vários dias cobertos nos testes, com confirmação do singular na tela e no PDF Android. |
| P02 — inicialização da API compilada | Incluir a inicialização direta e em Docker na regressão da versão final. | Correção de 08/11/2026 retestada em 28/11/2026. API direta e em Docker aprovadas. |
| Sincronização e segundo plano | Retestar preservação de dados, isolamento de perfis, recuperação da fila e periodicidade natural no aparelho físico após encerramento do processo. | Reteste espontâneo aprovado no API 24. No POCO, a fila persistiu após reiniciar e sincronizou sem duplicação ao restabelecer a ponte USB. A periodicidade natural no celular segue pendente. |
| Offline por 24 horas | Executar ensaio real completo com registros/fotos locais, reinício e sincronização após reconexão; registrar duração e integridade dos dados. | Ensaio no API 36 inconclusivo em 29/11/2026 após uma lacuna de aproximadamente 3h55 na coleta. O checkpoint de 18 horas foi registrado e o aceite de 24 horas segue pendente. |
| Rede e desempenho | Revalidar abertura a frio e latência da API em rede estável 4G ou superior, com condições e versão registradas; corrigir desvios reproduzidos. | Há medições aprovadas em escopos específicos; falta comprovação integral nas condições exigidas. |
| Memória — RNF2 | Retomar a investigação de consumo e planejar/aplicar as correções sustentadas pelas medições; repetir o roteiro de uso ativo. | Limite de 50 MB permanece não atendido. A pendência anteriormente adiada é acompanhada neste bloco; qualquer impedimento deve ficar explícito, sem alterar o limite. |
| Interface, acessibilidade e Android | Completar a matriz aplicável nas APIs 24/36 e no aparelho, com fontes ampliadas, temas, teclado, navegação e TalkBack integral. | Inspeções parciais anteriores não equivalem ao aceite integral. |
| Validações físicas e permissões | Completar digital/alteração de digitais, leitura óptica, BLE compatível, caminhada/GPS/passos, reboot, restrições do fabricante e ativação/expiração do foco/DND. | No POCO, a digital ativou a proteção e a câmera abriu com permissão temporária. O reteste de desbloqueio e a leitura física do QR seguem pendentes. Os demais cenários estão no [registro do bloco 3.3](Sprint-3-Bloco-3#validação-no-poco-x5-5g). |
| Lembretes anteriores | Investigar o ensaio de alarme sem entrega e retestar medicação, treinos, foco e sua integração com os novos lembretes/suspensão. | Há entrega natural comprovada no app e falha separada no auxiliar sem causa isolada; registrar método e causa antes de classificar como defeito. |

**Ordem de trabalho:** priorizar perda de dados, bloqueio de sincronização, autenticação, isolamento e privacidade; depois corrigir falhas funcionais e concluir os retestes de qualidade. Iniciar cedo a preparação dos ensaios longos e das validações que dependem de disponibilidade física.

**Conclusão do bloco:** manter uma matriz de defeitos e pendências com origem, prioridade, reprodução, correção, versão/hash, esperado/obtido e evidência. Executar regressão integrada das três sprints e os [critérios globais de qualidade](Backlog#critérios-globais-de-qualidade) aplicáveis. Distinguir corrigido, aprovado no escopo testado, pendente e bloqueado; o aceite integral depende da conclusão das verificações obrigatórias. A proteção de `main` permanece excluída conforme a decisão anterior.

### Referências para as pendências herdadas

- [Matriz e pendências da Sprint 1](/home/rafael/Documentos/github/VitalisTrack/docs/qa/matriz-sprint-1.md) e [correções de 04/10/2026](/home/rafael/Documentos/github/VitalisTrack/docs/qa/correcoes-sprint-1-2026-10-04.md).
- [Matriz consolidada da Sprint 2](/home/rafael/Documentos/github/VitalisTrack/docs/Sprint-2-Matriz-Consolidada.md).
- [Validação física de 08/11/2026 — defeitos e limites](/home/rafael/Documentos/github/VitalisTrack/docs/VALIDACAO-SPRINT-2-CELULAR-2026-11-08.md).
- [Correção posterior de P02](/home/rafael/Documentos/github/VitalisTrack/docs/qa/wiki/Correcao-P02-API-Compilada-2026-11-08.md).
