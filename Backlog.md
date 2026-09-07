# Água

## US1 - Registrar consumo de água

Como usuário,
quero registrar meu consumo de água durante o dia,
para atualizar meu consumo diário.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder registrar rapidamente consumos de 200 mL, 500 mL e 1 L por meio de botões de atalho
- o usuário deve poder registrar um valor personalizado manualmente por meio de um campo numérico em mL
- o valor registrado deve ser maior que zero
- após o registro o consumo deve ser adicionado ao total diário

**Requisitos Relacionados**
- [RF4](Requisitos#rf4---registrar-consumo-de-água)

## US2 - Exibir consumo diário de água

Como usuário,
quero visualizar quanto de água ingeri ao longo do dia,
para acompanhar meu consumo diário de água.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder ver o consumo atual de água do dia
- após novo registro, o total exibido deve ser atualizado

**Requisitos Relacionados**
- [RF3](Requisitos#rf3---exibir-tela-inicial)
- [RF74](Requisitos#rf74---exibir-resumo-diário-na-tela-inicial)

## US3 - Criar meta diária de água

Como usuário,
quero configurar uma meta para meu consumo de água ao longo do dia,
para me estimular a me manter hidratado.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder informar um valor de meta personalizado em mL
- o valor informado deve ser maior que zero
- a meta configurada deve ser registrada nas metas pessoais do usuário

**Requisitos Relacionados**
- [RF9](Requisitos#rf9---definir-metas-pessoais)

## US4 - Exibir progresso de meta de consumo de água

Como usuário,
quero acompanhar o progresso da minha meta diária de consumo de água,
para saber meu progresso atual em relação à meta.

**Prioridade: Alta**

**Critérios de Aceitação**
- o progresso da meta diária deve ser exibido por meio de uma barra de progresso
- o sistema deve exibir a porcentagem de consumo de água em relação à meta diária
- a porcentagem deve ser calculada com base no consumo diário atual e na meta diária definida pelo usuário
- após um novo registro, edição ou exclusão de consumo de água, o progresso exibido deve ser atualizado

**Requisitos Relacionados**
- [RF5](Requisitos#rf5---progresso-diário-de-consumo-de-água)

## US5 - Editar e excluir consumo de água

Como usuário,
quero editar e excluir registros dos meus consumos de água,
para corrigir algum eventual erro.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder editar a quantidade de água de um consumo já registrado
- o valor editado deve ser maior que zero
- o usuário deve poder excluir um registro de consumo de água
- após a edição ou exclusão de um registro, o consumo diário e o progresso da meta devem ser atualizados

**Requisitos Relacionados**
- [RF61](Requisitos#rf61---editar-ou-excluir-registros)

## US6 - Visualizar recomendação de hidratação diária

Como usuário,
quero visualizar a quantidade de água recomendada para mim por dia,
para saber quanto devo consumir para me manter hidratado.

**Prioridade: Média**

**Critérios de Aceitação**
- o sistema deve calcular a quantidade recomendada de água para o usuário
- o cálculo deve considerar o peso do usuário
- o cálculo deve considerar as atividades físicas realizadas pelo usuário
- a quantidade recomendada deve ser exibida em mL ou litros
- a recomendação deve ser atualizada quando os dados utilizados no cálculo forem alterados

**Requisitos Relacionados**
- [RF78](Requisitos#rf78---calcular-necessidade-de-hidratação)

## US7 - Receber lembrete para beber água

Como usuário,
quero receber lembretes para beber água ao longo do dia,
para me ajudar a manter uma rotina de hidratação.

**Prioridade: Média**

**Critérios de Aceitação**
- o sistema deve enviar uma notificação local lembrando o usuário de beber água
- a notificação deve ser enviada nos horários definidos para o lembrete de hidratação
- o sistema deve solicitar a permissão necessária para exibir notificações no dispositivo
- caso o usuário não conceda permissão para notificações, o aplicativo deve continuar funcionando normalmente

**Requisitos Relacionados**
- [RF11](Requisitos#rf11---exibir-notificações-push-locais)
