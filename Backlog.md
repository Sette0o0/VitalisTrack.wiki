# Product Backlog

- Registrar consumo de água
- Registrar atividades físicas
- Registrar refeições diárias
- Exibir consumo de água na tela inicial
- Exibir calorias consumidas na tela inicial
- Exibir contagem de passos na tela inicial
- Criar conta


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
- [RF4](./Requisitos.md#rf4---registrar-consumo-de-água)

## US2 - Exibir consumo diário de água

Como usuário,
quero visualizar quanto de água ingeri ao longo do dia,
para acompanhar meu consumo diário de água.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder ver o consumo atual de água do dia
- após novo registro, o total exibido deve ser atualizado

**Requisitos Relacionados**
- [RF3](./Requisitos.md#rf3---exibir-tela-inicial)
- [RF74](./Requisitos.md#rf74---exibir-resumo-diário-na-tela-inicial)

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
- [RF9](./Requisitos.md#rf9---definir-metas-pessoais)

## US4 - Exibir progresso de consumo de água

Como usuário,
quero acompanhar o progresso da minha meta diária de consumo de água,
para saber meu progresso atual em relação à meta.

**Prioridade: Alta**

**Critérios de Aceitação**
- o progresso da meta diária deve ser exibido por meio de uma barra de progresso
- após novo registro, o progresso exibido deve ser atualizado

**Requisitos Relacionados**
- [RF5](./Requisitos.md#rf5---progresso-diário-de-consumo-de-água)

## USX - Editar e excluir consume de água

Como usuário,
quero editar e excluir registros dos meus consumos de água,
para corrigir algum eventual erro.

**Prioridade: Média**

**Requisitos Relacionados**
- [RF61](./Requisitos.md#rf61---editar-ou-excluir-registros)