# Sprint 3 — Bloco 3.1: implementação e validação

Atualização: **20/11/2026**. Estado: **implementado localmente; aceite integral pendente das verificações físicas e dos critérios globais ainda abertos**. Escopo: as 11 histórias do [bloco 3.1](Sprint-3#bloco-31--rotinas-pessoais-lembretes-e-acompanhamento).

## Entregas

| História | Implementação | Validação realizada |
| --- | --- | --- |
| US-006 | Estimativa de hidratação de 35 mL/kg + 500 mL/h de atividade concluída no dia, incluindo trabalho efetivo de HIIT; separada da meta pessoal. Ausência de peso real mantém a estimativa indisponível. | Contratos e Home no emulador; perfil sintético de 70 kg, sem atividade: 2.450 mL. |
| US-007 | Horários diários de água configuráveis e desativados inicialmente; permissões, agendador nativo e acesso ao perfil correto pelo lembrete. | Projeção automatizada e testes nativos de supressão/preservação nas APIs 24/36. |
| US-015 | Saudação nominal, frase da ZenQuotes, tradução MyMemory para pt-BR, atribuição e cache no servidor/aparelho; fallback em português. | Consulta real dos dois provedores e exibição traduzida na Home; falhas e quota cobertas por testes. |
| US-020 | Horários diários de refeições configuráveis no mecanismo nativo existente. | Contratos, projeção, sincronização e testes nativos de suspensão nas APIs 24/36. |
| US-023 | Câmera/seleção de imagem, compressão JPEG a 80% com maior dimensão até 1.600 px, limite de 5 MiB e dez fotos por refeição; histórico com miniatura, carrossel e botões acessíveis. | Captura pela câmera emulada, associação à refeição e envio privado; rollback, integridade, isolamento, exclusão e backup automatizados. |
| US-033 | Cronômetros de trabalho/descanso em Kotlin, som/vibração nas transições, serviço em primeiro plano, wake lock limitado, notificação com controles, checkpoints e histórico sincronizado. | Testes Kotlin; no API 36, quatro ciclos de 2 s/1 s concluíram com a tela bloqueada e sincronizaram 8 s de trabalho efetivo. |
| US-042 | Dia da semana e horário de pesagem; notificação abre Peso no perfil destinatário, após autenticação. | Contratos e projeção semanal automatizados; mecanismo nativo comum testado nas APIs 24/36. Entrega natural e toque na notificação permanecem na matriz de aceite. |
| US-043 | Galeria privada por conta/perfil, seleção de duas fotos e comparação lado a lado, com data; sincronização privada entre dispositivos. | Captura e upload no API 36; download e exibição da mesma foto no API 24; contrato, privacidade e backup automatizados. Comparação visual de duas fotos ainda exige execução completa do roteiro. |
| US-049 | Entrada manual de SpO₂ e suporte BLE padrão Pulse Oximeter; confirmação antes de salvar, histórico, gráfico e tendência entre duas janelas de sete dias. | Entrada manual de 97,5% no API 36, sincronizada e consultada no API 24; contratos, parser Kotlin e teste de formulário. Sensor físico não disponível nesta execução. |
| US-053 | Suspensão de 1/8/24 horas e retomada antecipada, por conta neste aparelho; preserva configurações e ocorrências futuras e suprime entregas atrasadas do período suspenso. | Dois testes nativos nas APIs 24/36 e suspensão de uma hora pela interface do API 36. |
| US-070 | Reutilizado o tema automático existente; novos fluxos utilizam os componentes do projeto. | Alternância do sistema e galeria em modo escuro no API 36; regressão dos temas e tokens. Auditoria visual/TalkBack integral continua pendente. |

A compatibilidade BLE cobre o serviço padrão 0x1822 e as características 0x2A5E/0x2A5F. Protocolos proprietários não foram adicionados. O HIIT é iniciado explicitamente pelo usuário, continua com a tela bloqueada e apresenta retomada explícita após interrupção do processo/reboot; não inventa passos, distância ou calorias.

## Base e persistência

- **P01 antecipado:** o payload do perfil omite nascimento ausente. A migração SQLite 5 → 6 repara somente o campo `birthDate` vazio das mutações legadas, preservando IDs, tentativas e demais operações. Teste de migração/reexecução aprovado.
- Novos registros de bem-estar: lembretes de água, refeições e pesagem, oxigenação e sessões HIIT. Clientes novos usam a capacidade `sprint3-block1` e cursor próprio; clientes anteriores não recebem os novos tipos pelo feed.
- Migração PostgreSQL `20261120120000_sprint3_block1`: fotos privadas com revisão incremental e tombstone em cascata ao excluir refeição; cache persistente de inspiração. Migrações aplicadas somente em PostgreSQL descartável de QA, porta 5552.
- Fotos: arquivo privado antes da transação de metadados/fila; upload idempotente; download com conferência de hash; acesso autenticado por conta/perfil. Operações locais pendentes são protegidas do pull. Nenhuma URI local é enviada como metadado remoto.
- Exportação/backup incorporam fotos, oxigenação e HIIT; o backup inclui os bytes e verifica hashes. Formatos anteriores continuam aceitos pelo contrato atual. Limpeza de históricos inclui oxigenação/HIIT e a exclusão de refeições propaga-se às fotos.
- API nova: `/v1/photos`, `/v1/photos/sync`, `/v1/photos/:id/file` e `/v1/daily-inspiration`; as coleções de bem-estar seguem o padrão existente.
- Build QA separado em `com.vitalistrack.qa`. Corrigidos o cache de autolinking após troca de pacote e o verificador de `fontScale`, que agora encontra a atividade launcher sem depender do nome do pacote de produção.

## Evidências e limites

[Evidências locais](/home/rafael/Documentos/github/VitalisTrack/artifacts/sprint3-block1-20261120): capturas, hierarquias, metadados, resultados nativos, testes e manifesto/hash do APK. O arquivo `apk-final.json` identifica a versão final; `apk.json` preserva a versão anterior usada nos primeiros cenários.

[APK final de QA](/home/rafael/Documentos/github/VitalisTrack/artifacts/sprint3-block1-20261120/vitalis-s3b1-qa.apk): pacote `com.vitalistrack.qa`, SHA-256 `1fa88f1903a52f8e3a058dc3e4952101f410a59ea6ac391194f0f3665a0a99e9`, API de QA em `http://10.0.2.2:3024`. Não é uma implantação de produção.

| Verificação | Resultado |
| --- | --- |
| Contratos | 17 testes aprovados. |
| App | 258 testes aprovados em 42 suítes; cobertura de linhas 88,35%. Após os ajustes finais de contraste e entrada manual/BLE, os quatro testes específicos de interface foram reexecutados e aprovados. |
| API | 52 testes aprovados; cobertura de linhas 90,17%, no PostgreSQL de QA. |
| Kotlin | 8 testes aprovados: frequência cardíaca, pacotes SpO₂ e relógio HIIT. |
| Instrumentação | 2 testes de suspensão/isolamento aprovados por API, nas APIs 24 e 36. |
| Typecheck/lint/build | Aprovados; API compilada respondeu `/health` e `/ready`. APK release QA com minSdk 24/targetSdk 36 e quatro ABIs. A versão final foi instalada e aberta nas duas APIs, restaurando oxigenação e fotos. Com a API de QA encerrada, a foto permaneceu disponível após reiniciar o APK final no API 24; isso não substitui o ensaio de 24 horas. |
| Backup com fotos | 7 testes aprovados, incluindo foto de evolução corporal e conferência dos bytes/hash. |
| Provedores | ZenQuotes e MyMemory consultados de verdade; frase traduzida exibida no APK de QA. Este ambiente precisou de `NODE_USE_ENV_PROXY=1` para a consulta pelo Node. |

Os testes Android utilizaram **somente emuladores descartáveis e dados sintéticos**. O primeiro processo do emulador API 36 encerrou inesperadamente depois dos primeiros cenários; ele foi reiniciado com renderização por software, e o APK final foi instalado e conferido novamente. O aplicativo pessoal e o celular físico não foram alterados. A execução comprova os cenários registrados e não constitui aprovação integral das três sprints.

Permanecem para aceite: oxímetro físico compatível; som/vibração perceptíveis no aparelho e restrições do fabricante; entrega natural e abertura dos novos lembretes; matriz completa de comparação/carrossel, fontes ampliadas e TalkBack; ensaio real de 24 horas offline e medições de desempenho nas condições dos RNFs. RAM ≤ 50 MB e pendências transversais das sprints anteriores seguem no bloco 3.3.

## Como repetir

1. Aplicar as migrações em um banco exclusivo de QA e iniciar a API atualizada antes de instalar o APK.
2. Executar `pnpm typecheck`, `pnpm lint`, testes de contratos, `pnpm --filter vitalis-track test --runInBand --coverage` e testes da API apontando explicitamente para o banco de QA.
3. Executar os testes Kotlin e a classe de instrumentação `com.vitalistrack.wellbeing.Sprint3ReminderTest` nos emuladores API 24/36.
4. Gerar o APK com `ANDROID_QA=true`, endereço de API de QA explícito e o script `scripts/build-android-qa.sh`. Conferir pacote, endereço exato, SDKs e `fontScale` com `scripts/verify-android-bundle.py` antes da instalação.
5. Repetir os fluxos da tabela, registrar hash/versão em cada evidência e manter como pendente qualquer cenário sem execução real. Não usar o pacote pessoal nem limpar suas informações.

Encerramento do laboratório: API de QA e os dois emuladores descartáveis encerrados; contêiner `vitalis-s3b1-qa` parado. Banco e arquivos de QA permanecem locais para reprodução.
