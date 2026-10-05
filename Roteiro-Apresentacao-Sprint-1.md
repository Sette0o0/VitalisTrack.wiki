# Roteiro de apresentação — Sprint 1 do VitalisTrack

**Duração sugerida: 20 minutos.** Roteiro para uma apresentação com demonstração do aplicativo e explicação do funcionamento. As falas podem ser lidas ou adaptadas. Os valores dos exemplos são dados de demonstração, não configurações recomendadas ao usuário.

**Mensagem principal:** a primeira sprint construiu os fluxos essenciais de acompanhamento diário, com autenticação, registros locais, indicadores e sincronização após a reconexão. As correções funcionais foram retestadas; o fechamento integral ainda depende das validações explicitadas no final.

## Preparação antes de apresentar

Para demonstrar pelo celular e exibir a tela no computador, seguir o [guia de espelhamento por USB](Apresentacao-no-Celular.md).

- Usar uma conta de demonstração e o APK de QA correspondente ao aparelho. No celular conectado, o app separado chama-se **VitalisTrack QA**; a versão de demonstração é 1.0.0.
- Confirmar que a API está acessível. Cadastro, login inicial e sincronização precisam de conexão com o servidor. O APK de QA do celular usa a ponte USB para a API local; deixar o computador e o cabo disponíveis se essa for a configuração utilizada.
- Preparar os exemplos: peso de 70 kg, altura de 175 cm, meta de água de 2.000 mL, meta calórica de 2.000 kcal e limite de 400 kcal por refeição. Começar os exemplos de água e alimentação sem outros registros no dia ou explicar o saldo inicial existente.
- Para gráficos e tendência, preparar uma conta com pesagens nas duas janelas de sete dias e histórico de passos. Se usar capturas dos retestes, identificar que são evidências registradas, com a versão e a data; não apresentá-las como dados coletados ao vivo.
- Deixar uma imagem JPEG, PNG ou WebP de até 5 MiB disponível para o perfil. Para GPS, confirmar permissão e disponibilidade de localização; se o ambiente não permitir trajeto real, usar as evidências do ensaio com GPS simulado.
- **Preservar as evidências do ensaio de 24 horas:** a tentativa 2 foi encerrada inconclusiva por lacuna de continuidade. Não usar os dados do AVD `VitalisFixAPI24` nem a conta `sprint1-api24-20261004@example.com` para a apresentação; manter uma conta de demonstração separada.
- Conferir o [relatório das correções](/home/rafael/Documentos/github/VitalisTrack/docs/qa/correcoes-sprint-1-2026-10-04.md) pouco antes da apresentação para atualizar o estado das pendências. O quadro abaixo registra a situação de 04/10/2026.

## Sequência e tempo

| Tempo | Bloco | Histórias da Sprint 1 |
|---|---|---|
| 00:00–01:00 | Problema e objetivo | Contexto da entrega |
| 01:00–03:00 | Conta, sessão e perfil | US-009, US-010, US-012, US-013, US-016 |
| 03:00–04:00 | Resumo diário | US-014 |
| 04:00–06:00 | Hidratação | US-001, US-002, US-003, US-004, US-005 |
| 06:00–08:00 | Alimentação | US-018, US-019, US-022 |
| 08:00–11:00 | Atividades, GPS e histórico | US-029, US-030, US-031 |
| 11:00–13:00 | Peso, IMC e evolução | US-037, US-038, US-039 |
| 13:00–14:00 | Painel de progresso | US-054 |
| 14:00–16:00 | Demonstração offline | US-065 e sincronização dos registros |
| 16:00–18:00 | Como o sistema funciona | Arquitetura e tratamento de falhas |
| 18:00–20:00 | Qualidade, limites e encerramento | Evidências e requisitos transversais |

As histórias e os critérios completos estão no [Backlog](Backlog.md). O roteiro percorre as **22 histórias da Sprint 1**, que possuem **89 critérios de aceite**; a demonstração não substitui a matriz de testes.

## 1. Abertura — 00:00 a 01:00

**Mostrar:** nome do projeto e tela de entrada.

**Fala sugerida:**

> “O VitalisTrack reúne informações do dia a dia que normalmente ficam espalhadas: consumo de água, refeições, atividades e evolução do peso. Nesta primeira sprint, nosso objetivo foi entregar os fluxos essenciais para registrar esses dados, acompanhar metas e continuar usando o aplicativo durante falhas de conexão. Vou mostrar a jornada do usuário e explicar como os dados são tratados.”

**Transição:** “Começamos pela conta, porque os registros e o perfil pertencem a cada usuário.”

## 2. Conta, sessão e perfil — 01:00 a 03:00

**Demonstração:**

1. Abrir o cadastro e mostrar e-mail, senha e confirmação. Usar um e-mail exclusivo de demonstração; mostrar a validação de confirmação diferente e depois concluir o cadastro. Se a conta já estiver preparada, apresentar o formulário e fazer o login nessa conta.
2. Mostrar o acesso à tela inicial após a autenticação.
3. Abrir **Perfil → Editar perfil**. Mostrar nome, nascimento, peso, altura, gênero e foto; o e-mail permanece somente para consulta.
4. Informar uma data de nascimento no dia seguinte ao dia da apresentação e mostrar o erro. Corrigir para uma data válida e salvar o perfil com 70 kg e 175 cm.

**Fala sugerida:**

> “O cadastro valida o e-mail e a confirmação da senha. Depois do login, a API entrega uma sessão que permite acessar os dados da conta. No perfil, os dados são validados antes de serem salvos. O nascimento é tratado como uma data do calendário no fuso do aparelho, por isso amanhã continua sendo uma data futura mesmo quando o dia já mudou em UTC. A idade considera se o aniversário já aconteceu neste ano.”

**Como funciona:** o servidor valida as credenciais e emite um token de acesso JWT e um refresh token. O aplicativo guarda a sessão no SecureStore, com proteção respaldada pelo Android Keystore. O JWT acompanha as chamadas aos recursos protegidos. A renovação utiliza o refresh token e é programada aproximadamente um minuto antes da expiração do acesso; em falhas transitórias, o app tenta novamente. Sem conexão, a consulta aos dados já salvos permanece disponível.

**Observação para a apresentação:** explicar a renovação usando a evidência registrada, sem esperar os 15 minutos de validade durante a fala. Esse ciclo foi observado de verdade nos retestes, sem uma nova ação de login.

**Transição:** “Com a conta aberta, a tela inicial reúne o que importa para o dia atual.”

## 3. Resumo diário — 03:00 a 04:00

**Mostrar:** aba **Início**, com passos, calorias consumidas e hidratação.

**Fala sugerida:**

> “A tela inicial resume os registros do dia. Quando eu adiciono ou corrijo um consumo, o resumo muda junto. Isso acontece porque as telas consultam o mesmo estado dos dados, evitando totais diferentes entre a tela inicial e as telas de detalhe.”

**Como funciona:** água e calorias são somadas pelos registros da data atual. Os dados do servidor são incorporados ao armazenamento local, que também permite a consulta offline. O componente de hidratação é reutilizado na Home e na tela de Água. Os passos vêm do sensor do aparelho, quando disponível e autorizado; a coleta desta versão ocorre com o app em primeiro plano.

**Transição:** “Vamos registrar água e acompanhar essa atualização.”

## 4. Hidratação — 04:00 a 06:00

**Demonstração:**

1. Abrir **Água** e definir a meta em **2.000 mL**.
2. Com o total inicial do dia em zero, usar os atalhos de **200 mL**, **500 mL** e **1 L**.
3. Mostrar **1.700 mL e 85% da meta**.
4. Mostrar o campo personalizado e a rejeição de zero, sem criar esse registro.
5. Editar o registro de 200 para 300 mL: o total passa a **1.800 mL, 90%**. Excluir esse registro com confirmação: ficam **1.500 mL, 75%**.
6. Voltar à Home e conferir o mesmo total.

**Fala sugerida:**

> “Os atalhos reduzem o esforço de registrar os consumos mais comuns, e o campo personalizado aceita outros volumes positivos. O progresso é o total ingerido dividido pela meta. Ao editar ou excluir um registro, o aplicativo recalcula os indicadores imediatamente.”

**Como funciona:** cada consumo tem um identificador, uma quantidade, uma data e um horário. A meta é salva por conta. A porcentagem usa `consumo ÷ meta × 100`; o total pode ultrapassar 100% quando a meta é excedida, enquanto o preenchimento visual da barra é limitado ao seu tamanho.

**Transição:** “Na alimentação, o princípio é parecido: somar os registros e comparar com uma meta.”

## 5. Alimentação — 06:00 a 08:00

**Demonstração:**

1. Abrir **Alimentação → Configurar metas** e definir 2.000 kcal por dia e 400 kcal por refeição.
2. Adicionar uma refeição de demonstração com nome, data, horário, quantidade **100 g** e **450 kcal**.
3. Mostrar o aviso de que a refeição passou do limite de 400 kcal.
4. Editar para **300 kcal**. Sem outras refeições no dia, mostrar **1.700 kcal restantes**.
5. Mostrar a opção de quantidade em **mL**, o filtro por data e a exclusão com confirmação. Se excluir a única refeição, o saldo volta a 2.000 kcal.

**Fala sugerida:**

> “Nesta entrega, o usuário informa os dados e as calorias da refeição. O aplicativo soma as calorias do dia e calcula quanto falta para a meta. O limite por refeição gera um aviso, mas não impede o registro: ele ajuda o usuário a perceber o excesso e permite corrigir os dados.”

**Como funciona:** os registros ficam primeiro no banco local. Criações, edições e exclusões entram na fila de sincronização. A interface e os totais são atualizados com o estado salvo localmente; o envio ao servidor pode acontecer depois. O saldo diário usa `meta diária − calorias consumidas`; o filtro do histórico não muda o resumo de hoje.

**Transição:** “Além do que foi consumido, o aplicativo acompanha as atividades realizadas.”

## 6. Atividades, GPS e histórico — 08:00 a 11:00

**Demonstração:**

1. Abrir **Atividades → Registrar atividade manual**. Escolher corrida, duração de **30 minutos** e distância de **5 km**. Com peso de 70 kg, a estimativa implementada é de **305 kcal**.
2. Mostrar as opções caminhada, corrida e ciclismo; apresentar edição e exclusão de um registro de demonstração.
3. Mostrar filtro por tipo, calendário e alternância de ordenação por data ou tipo.
4. Abrir um treino com GPS. Com localização disponível, mostrar o mapa, o tempo e a distância; pausar e retomar. Finalizar e conferir o registro no histórico. Se usar o ensaio gravado, identificá-lo como **GPS simulado**.
5. Mostrar totais do período e a tendência de passos. Apontar que ela mantém a comparação dos últimos sete dias com os sete anteriores, mesmo quando o filtro do histórico muda.

**Fala sugerida:**

> “Podemos registrar uma atividade manualmente ou acompanhar uma atividade ao ar livre. No treino com GPS, o app acumula pontos da rota, calcula a distância entre eles e desenha o trajeto no mapa. Ao pausar, preservamos o que já foi registrado e paramos de acumular tempo e percurso. Ao retomar, iniciamos um novo segmento para não incluir o deslocamento feito durante a pausa.”

> “No histórico, a ordenação tem desempates definidos. Isso mantém os resultados estáveis quando existem atividades com a mesma data. A API foi testada percorrendo 1.000 registros sem repetir nem omitir IDs.”

**Como funciona:**

- O mapa usa MapLibre com dados do OpenStreetMap. A localização é coletada em primeiro plano; a disponibilidade de mapas de base sem rede depende do que já estiver em cache.
- A distância soma os deslocamentos entre pontos válidos de cada segmento. Pontos com precisão pior que 50 metros são descartados. Um treino restaurado após encerramento do processo volta pausado.
- Para corridas, o ritmo médio divide os minutos pela distância em quilômetros. **30 minutos em 5 km equivalem a 6 min/km**; esse é um exemplo de cálculo, não uma medida de GPS coletada ao vivo.
- As calorias da atividade são estimadas pelo tipo de exercício, pelo peso e pela duração. A API utiliza a mesma regra de cálculo do app.
- O histórico local usa uma lista virtualizada. A API oferece páginas com cursor por ID e ordenação estável, incluindo desempate por ID.
- A tendência compara as médias dos dois intervalos de sete dias. Média atual de 1.000 passos e anterior de 500 significa **crescimento de 100%**. Há seta para aumento ou queda e símbolo neutro para igualdade; sem base anterior, não se inventa uma porcentagem.

**Transição:** “Os dados do perfil também sustentam os indicadores de peso e evolução corporal.”

## 7. Peso, IMC e evolução — 11:00 a 13:00

**Demonstração:**

1. Abrir **Peso e evolução**, acessível pelo Perfil ou pelo Progresso.
2. Com 70 kg e 175 cm, mostrar **IMC 22,9** e a classificação **Normal** exibida pelo app.
3. Salvar meta de **68 kg** e déficit diário estimado de **500 kcal**: o modelo implementado apresenta **5 semanas** para esse exemplo.
4. Mostrar o registro de uma nova pesagem e a atualização dos dados.
5. Apresentar o gráfico dos últimos sete dias e as barras das médias dos dois intervalos. Usar dados preparados nas duas janelas; se uma estiver vazia, explicar a indicação **Sem registros**.

**Fala sugerida:**

> “O IMC é calculado a partir do peso e da altura informados. A meta de peso usa um modelo simples de estimativa em semanas, baseado na diferença de peso e no déficit diário informado. A evolução mostra as pesagens disponíveis e compara as médias das duas janelas; quando faltam dados, o aplicativo informa essa ausência.”

**Como funciona:** o IMC usa `peso em kg ÷ altura em metros²`. A previsão atual considera 7.700 kcal por quilograma de diferença e arredonda o número de semanas para cima. É uma estimativa desse modelo, não uma garantia de resultado. Para meta maior que o peso atual ou déficit não positivo, não há previsão por essa regra. A comparação de peso usa a média das pesagens disponíveis em cada janela, com um valor por data.

**Transição:** “O painel de progresso reúne esses acompanhamentos.”

## 8. Progresso — 13:00 a 14:00

**Mostrar:** aba **Progresso**, alternando **Dia**, **Semana** e **Mês**, os anéis de passos, água e calorias e os acessos a Peso/Atividades.

**Fala sugerida:**

> “O painel permite acompanhar as metas em diferentes períodos. Os anéis mostram a relação entre os registros e as metas diárias. Na semana e no mês, usamos a média de todos os dias da janela, incluindo os dias sem registros. A própria tela informa quantos dias têm dados.”

**Como funciona:** as janelas são de **1, 7 e 30 dias**, terminando no dia atual. Para cada indicador, calcula-se o total da janela dividido pelo número de dias e depois pela meta diária. A tendência de passos continua usando a comparação fixa de sete contra sete dias.

**Transição:** “Agora vamos interromper a conexão para mostrar a principal característica da persistência.”

## 9. Demonstração offline — 14:00 a 16:00

**Demonstração em uma conta fora do ensaio de 24 horas:**

1. Com a conta já autenticada e os dados carregados, interromper a conexão dessa demonstração com a API. Se estiver usando USB, retirar apenas a ponte de QA reproduz a indisponibilidade do servidor; identificar essa condição.
2. Consultar os dados existentes. Registrar **200 mL de água** e uma refeição chamada **Refeição offline**, com **100 g e 300 kcal**.
3. Selecionar uma nova foto de perfil e mostrar a prévia. Mostrar o estado de conexão/sincronização no Perfil.
4. Encerrar e reabrir somente o app de demonstração. Conferir os registros e a foto preservados.
5. Restabelecer a conexão e aguardar a sincronização. Conferir os mesmos registros e o estado **Dados sincronizados**. Se houver consulta técnica preparada, mostrar que cada operação foi processada uma vez no servidor.

**Fala sugerida:**

> “Salvar um dado não depende de esperar a resposta do servidor. O aplicativo guarda o registro no aparelho e uma operação pendente na mesma transação. Por isso ele reaparece após o reinício. A foto também é copiada para um arquivo persistente, porque a imagem escolhida na galeria pode ter apenas uma referência temporária. Quando a API volta a ficar disponível, a fila é enviada.”

**Como funciona:** o app usa SQLite para registros e fila; a foto usa armazenamento persistente por conta. A operação só sai da fila após confirmação de processamento. Se o envio falhar ou a resposta se perder, a mesma operação pode ser reenviada com o mesmo identificador, permitindo ao servidor reconhecer a repetição.

**Limite da demonstração:** dois minutos sem API demonstram os mecanismos de persistência e reconexão. A comprovação de **24 horas reais offline** depende do ensaio separado; não a declarar concluída por causa desta demonstração curta.

**Transição:** “Essa sequência fica mais clara quando olhamos as partes do sistema.”

## 10. Funcionamento do sistema — 16:00 a 18:00

**Mostrar:** este esquema ou um slide equivalente.

```mermaid
flowchart LR
    Pessoa[Usuário] --> App[App React Native / Expo]
    App --> Local[SQLite: registros e fila]
    App --> Arquivos[Arquivos persistentes: foto]
    App --> Sessao[SecureStore: sessão]
    Local --> Envio[Envio ao recuperar conexão]
    Arquivos --> Envio
    Envio --> API[API REST: Fastify]
    API --> Banco[PostgreSQL via Prisma]
    API --> Consulta[Consulta e atualização local]
    Consulta --> Local
```

**Fala sugerida:**

> “A interface foi construída com React Native e Expo. Os registros e a fila ficam no SQLite; a sessão usa o armazenamento protegido do Android. A API REST recebe as operações, valida os dados e usa o Prisma para acessar o PostgreSQL. App e servidor compartilham contratos de validação para manter as regras consistentes.”

> “Cada operação tem um identificador. O servidor registra quais operações já foram aplicadas, junto com a alteração dos dados. Se a conexão cair depois de o servidor salvar, o aplicativo pode repetir a chamada: o identificador permite reconhecer que ela já foi processada. Isso evita duplicações por retry.”

**Pontos para explicar enquanto aponta o esquema:**

1. **Salvar:** validar → gravar dados e operação pendente juntos → atualizar a tela.
2. **Enviar:** consumir a fila em ordem. Dados comuns seguem em JSON; fotos usam multipart em um endpoint próprio, mantendo a posição na sequência.
3. **Confirmar:** remover da fila apenas as operações confirmadas. Falhas mantêm os dados locais e permitem nova tentativa.
4. **Consultar:** incorporar os dados do servidor sem substituir alterações locais que ainda estão pendentes. Exclusões sincronizadas usam uma marca de remoção para propagar a mudança.
5. **Isolar:** cache, arquivos e operações pertencem à conta. Uma resposta antiga não pode substituir uma foto escolhida depois ou atualizar o estado de outra conta após logout.

**Transição:** “Por fim, vamos separar as evidências já obtidas das verificações que ainda precisam ser concluídas.”

## 11. Qualidade e encerramento — 18:00 a 20:00

**Mostrar:** matriz de critérios e este quadro, atualizado se novos retestes forem concluídos.

| Item | Resultado registrado em 04/10/2026 |
|---|---|
| Escopo funcional | 22 histórias e 89 critérios revisados, com evidências identificadas na matriz |
| Testes automatizados | 163 do app + 24 da API = **187 aprovados** |
| Cobertura de linhas | **92,13% app; 84,65% API**, acima do mínimo de 70% no denominador regular ampliado |
| Paginação | 1.000 atividades, sem omissões ou duplicações nas duas ordenações da API |
| Carga | 1.000 sincronizações, **zero falhas**, com replays conferidos |
| Abertura no celular conectado | Dez amostras por tela: Home até **2,207 s**; login até **1,752 s** |
| Android | Suporte mínimo API **24+**; fluxos retestados nos emuladores API 24/36 e no celular API 34 |
| Validações ainda abertas | Ensaio real de 24 horas, rede estável 4G+, TalkBack e matriz visual/Android completa; caminhada física ainda não certificada |
| Exclusões desta entrega | Proteção de `main` sem alteração; RAM acima de 50 MB adiada para outra sprint |

**Fala sugerida:**

> “A auditoria encontrou falhas em paginação, foto offline, nascimento no fuso do aparelho e tendência de passos. Essas falhas foram corrigidas e receberam testes de regressão. Também validamos a renovação real da sessão, o processamento único da foto e os registros offline.”

> “Temos 187 testes aprovados, cobertura acima do mínimo e nenhuma falha no ensaio de 1.000 sincronizações. Esses resultados têm um escopo definido: não substituem a medição em 4G+, o checklist completo de acessibilidade ou as 24 horas reais sem rede. Esses itens permanecem registrados como pendentes. Por decisão de escopo, não alteramos a proteção de main e deixamos a adequação de memória para outra sprint.”

> “A entrega apresenta os fluxos essenciais funcionando e as correções retestadas. O próximo fechamento depende das evidências restantes, que estão discriminadas no relatório.”

**Estado atualizado do ensaio de 24 h em 04/10:** a tentativa 2, iniciada às 15:04:35 de Brasília, foi encerrada **inconclusiva** após uma lacuna de 4 h 47 min 05 s na coleta e atraso do relógio do emulador. Os dados locais estavam preservados, mas não há comprovação de 24 horas reais. O AVD do ensaio foi parado e a continuação automática foi excluída. Uma nova execução completa será necessária; atualizar esta informação antes de apresentar.

## Respostas curtas para perguntas

**“Por que SQLite e PostgreSQL?”** SQLite mantém dados consultáveis no aparelho, inclusive sem servidor. PostgreSQL mantém os dados no servidor; a sincronização conecta as duas persistências.

**“Como não duplicar quando a conexão cai?”** O app repete o mesmo identificador da operação. O servidor registra esse identificador com a alteração e reconhece replays. A resposta confirmada permite retirar a pendência local.

**“A foto funciona depois de fechar o aplicativo?”** A seleção é copiada para um arquivo persistente por conta, com referência no SQLite. A operação de envio é salva junto. A prévia e a pendência são restauradas; após confirmar o upload, uma cópia local continua disponível.

**“O GPS e os passos funcionam o dia inteiro em segundo plano?”** A implementação atual coleta em primeiro plano. Não apresentar rastreamento contínuo em segundo plano como funcionalidade desta entrega.

**“As calorias dos alimentos são calculadas pela quantidade?”** Neste fluxo, o usuário informa as calorias. O app soma esses valores; busca de alimentos e informações nutricionais pertencem a outra história/sprint.

**“Semana e mês significam calendário fechado?”** Nesta implementação são janelas móveis dos últimos sete e trinta dias. O gráfico de peso mostra os últimos sete e compara com os sete anteriores.

**“O que acontece quando não há histórico anterior?”** O gráfico informa a ausência de registros; a tendência não exibe uma porcentagem sem base. Na comparação de passos, os sete dias compõem o denominador mesmo quando alguns não têm registros.

**“Os 89 critérios estão totalmente aprovados?”** A matriz identifica atendimento no escopo funcional verificado e a evidência de cada critério. A aprovação integral da sprint ainda depende das verificações transversais pendentes e mantém as exclusões de main e RAM.

## Referências para apoiar a apresentação

- [Backlog da Sprint 1](Home.md#sprint-1) e [critérios completos](Backlog.md).
- [Matriz dos 89 critérios](/home/rafael/Documentos/github/VitalisTrack/docs/qa/matriz-sprint-1.md).
- [Relatório das correções e limites dos retestes](/home/rafael/Documentos/github/VitalisTrack/docs/qa/correcoes-sprint-1-2026-10-04.md).
- [Evidências do celular conectado](/home/rafael/Documentos/github/VitalisTrack/docs/qa/evidence/correcoes-sprint1-2026-10-04/physical-api34/README.md).
- [Contratos de foto, datas e paginação](/home/rafael/Documentos/github/VitalisTrack/docs/api-sprint1.md).
- [Cálculos implementados](/home/rafael/Documentos/github/VitalisTrack/app/lib/health.ts) e [regras de agregação dos indicadores](/home/rafael/Documentos/github/VitalisTrack/app/state/selectors.ts).
