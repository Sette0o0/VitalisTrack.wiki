# Sprint 3 — Bloco 3.3

Regressão iniciada em 28/11/2026 a partir de `301d37a`. O commit `96c2d2d` corrige a concordância nos resumos de metas de água e passos e nos dias sem registros. O gerador é compartilhado pelo app, pela API e pelo PDF. [Planejamento da Sprint 3](Sprint-3)

## Versão e evidências

O APK release de QA é `com.vitalistrack.qa`, com minSdk 24, targetSdk 36 e quatro ABIs. Seu SHA-256 é `dfd1a1e62869faa55efa0a65d38515a8bd1b526da3074e110b7a154917013471`. As execuções usaram emuladores, contas sintéticas e PostgreSQL isolado. O APK e as evidências locais estão em `artifacts/sprint33-20261128/` no checkout do app.

| Item | Estado | Resultado e evidência |
| --- | --- | --- |
| P01 — nascimento vazio | Aprovado no escopo testado | No API 24 a edição sem nascimento chegou ao servidor. Os testes de migração SQLite confirmaram a remoção do campo vazio na fila legada com preservação de IDs e das outras operações. |
| P02 — API compilada | Aprovado | `/health` e `/ready` responderam com o processo direto e com a imagem Docker da versão atual. As seis migrações foram aplicadas nos bancos de QA. |
| P03 — relatórios | Corrigido | Testes de zero, um e vários dias. O APK instalado sobre o 3.2 preservou a sessão e os dados usados no relatório. A tela e o texto extraído do PDF semanal no API 24 exibiram o singular de água e passos. |
| Volume e concorrência | Aprovado para integridade | 1.000 operações concorrentes, incluindo 100 reenvios, com zero falhas e 900 registros únicos. A listagem e o filtro responderam com 1.000 atividades cadastradas. A suíte da API conferiu a paginação sem duplicatas. |
| Lembretes e suspensão | Aprovado no escopo testado | O APK release entregou naturalmente as notificações de medicação e treino no API 24. O auxiliar confirmou entrega e reagendamento no API 36 com a permissão exata negada, em 62,7 s, e com ela autorizada. A falha histórica de 75 s não se repetiu. Na instrumentação do API 24 foram 7 casos aprovados e 3 ignorados por condições de DND. |
| Sincronização espontânea | Aprovada no API 24 | Após encerrar o processo com uma operação pendente e reativar a rede, o WorkManager iniciou espontaneamente a sincronização. O registro de 500 mL chegou ao servidor, o de 611 mL ficou persistido no SQLite e a fila foi esvaziada. O JSON `sincronizacao-natural-api24.json` registra o ciclo concluído. |
| RNF3 — 24 horas offline | Inconclusivo no API 36 | O ensaio chegou ao checkpoint de 18 horas com sete operações na fila e a foto preservada. A coleta perdeu continuidade antes da verificação de 24 horas. |
| RNF1 — abertura a frio | Medição diagnóstica | Dez aberturas da Home no API 24 com processo frio e cache do sistema preservado. Máximo de 1.727 ms até o marcador de tela utilizável. |
| RNF2 — memória | Limite em aberto | Picos de 108.788 KiB no 3.2 e 109.367 KiB no 3.3, em um minuto de Home no mesmo API 24. Uma amostra atribuiu 49.436 KiB à categoria de código. Em um segundo API 24, R8 e redução de recursos reduziram o pico de 109.001 para 99.540 KiB (8,7%). O APK experimental ficou acima da meta de 50 MB. A versão de entrega e o ensaio de 24 horas usam o APK release validado. |
| RNF8 — latência | 4G pendente | Em loopback, 20 chamadas por fluxo e máximo de 16,33 ms entre leitura, relatório e sincronização. Na carga de mil operações concorrentes, pico de 5.599 ms. Os dois ensaios medem condições distintas. |
| Acessibilidade e aparelho físico | Validação parcial | Navegação entre etapas do tutorial com fonte a 130% confirmada no API 24 e no POCO com API 34. O teclado foi exercitado no login e na edição de perfil. O tema escuro e o destaque roxo foram conferidos na tela de configurações. |
| Regressão funcional integrada | Aprovada nos cenários executados | No APK de entrega foram revalidados água e relatório, isolamento da água em um perfil secundário, geração de QR de amizade e exportação de configurações. |

## Validação no POCO X5 5G

Em 28/11/2026, o APK release de QA `com.vitalistrack.qa` foi instalado no Android 14 (API 34). SHA-256 do APK: `f2f3776f1a90c9deb53c628c4dcbb51e3b799dc22fa119d8da0083d5cc8f2b38`. O aparelho usou a API de QA por USB e um banco separado do ensaio de 24 horas.

| Caso | Resultado observado |
| --- | --- |
| Login e perfil | A sessão persistiu após reiniciar. A edição do perfil sem data de nascimento chegou ao servidor (P01). |
| Relatório semanal | A tela e o PDF gerado no aparelho exibiram o singular correto para um dia abaixo da meta de água e de passos (P03). |
| Fila offline e isolamento | O registro de 1.000 mL persistiu após reiniciar sem a ponte de QA e chegou uma vez ao servidor na reconexão. Um segundo perfil sincronizou 500 mL e os registros do primeiro foram preservados. |
| Biometria | A digital ativou a proteção. Um novo processo solicitou outra autenticação, cuja conclusão ficou pendente neste ensaio. |
| QR de amizade | O app gerou o QR e abriu a câmera com permissão de uso único. A câmera física não decodificou o QR de teste na janela observada. |
| Configurações e lembretes | O app exportou o JSON de configurações. O tutorial funcionou com fonte a 130%. A suspensão de uma hora e a retomada manual foram conferidas. |
| RNF1 — abertura a frio | Em dez amostras por tela, os máximos foram 4.739 ms no login e 5.351 ms na Home. Duas amostras por tela ultrapassaram 3.000 ms. |
| RNF2 — memória | Pico de 193.036 KiB de PSS em 60,15 s de uso na Home. |

O aceite físico ainda depende de caminhada para verificar GPS e passos, acessórios BLE compatíveis, ciclo de notificações e modo foco, sincronização espontânea após fechar o app, rede 4G estável, roteiro integral com TalkBack e envio de uma conquista a um app externo. As medições, o PDF e o log dos cenários no aparelho estão em `artifacts/sprint33-celular-20261128/` no checkout do app.

## Resultado do ensaio de 24 horas

O ensaio começou no emulador API 36 às 14h08min58s de 28/11/2026, horário de Brasília. O primeiro checkpoint confirmou criação, edição e exclusão offline, reinício do app, quatro operações preservadas na fila e a foto com o mesmo SHA-256. A API ainda continha somente o estado anterior à desconexão. Os checkpoints de 6, 12 e 18 horas registraram operações adicionais.

Em 29/11/2026, houve uma lacuna de aproximadamente 3h55 entre as amostras das 11h25 e 15h20. O verificador encerrou o ensaio como inconclusivo ao detectar a perda de continuidade. A comparação final após a reconexão não foi executada e o aceite do RNF3 segue pendente.

O histórico de amostras e o resultado estão em `offline-24h/continuity.jsonl` e `offline-24h/veredito.json`, dentro de `artifacts/sprint33-20261128/` no checkout do app.

## Verificações automatizadas

Tipagem, lint e build passaram. As suítes passaram com 262 testes do app, 57 da API, 21 de contratos e oito testes unitários nativos. A cobertura de linhas foi de 88,83% no app e 90,13% na API. A instrumentação de lembretes foi executada separadamente nos emuladores.
