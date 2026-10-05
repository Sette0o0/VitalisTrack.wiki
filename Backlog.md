# Critérios Globais de Qualidade

Estes critérios compõem a definição de pronto de todas as histórias às quais se aplicam. Eles não representam histórias independentes e devem ser verificados junto aos respectivos fluxos funcionais.

As prioridades seguem o critério de MVP e dependências: Alta identifica fluxos essenciais ou bases para outras histórias; Média identifica extensões importantes; Baixa identifica recursos complementares de personalização, engajamento ou conveniência.

- [RNF1](Requisitos#rnf1---tempo-de-inicialização): aplicável a todo o aplicativo; a inicialização a frio deve ocorrer em menos de 3 segundos
- [RNF2](Requisitos#rnf2---consumo-de-memória): aplicável a todo o aplicativo; o uso ativo deve permanecer em no máximo 50 MB de RAM durante um roteiro de 1 minutos que percorra a tela inicial
- [RNF3](Requisitos#rnf3---funcionamento-offline): aplicável às histórias de consulta, cadastro, edição e exclusão; as ações devem ser preservadas localmente por até 24 horas e sincronizadas após a reconexão
- [RNF4](Requisitos#rnf4---controle-de-versão): aplicável a todas as entregas; deve-se utilizar Git, commits semânticos e revisão antes da integração à branch principal protegida
- [RNF5](Requisitos#rnf5---padrão-visual-da-interface): aplicável a todas as histórias com interface; componentes, estados e padrões de acessibilidade devem seguir o Material Design para Android
- [RNF6](Requisitos#rnf6---capacidade-de-registros): aplicável à US-031; listagens e buscas de atividades devem manter o comportamento esperado com 1.000 registros por usuário, utilizando paginação ou virtualização quando necessário
- [RNF7](Requisitos#rnf7---taxa-de-falhas): aplicável à US-019, US-064, US-065 e US-066; uma execução de 1.000 operações de sincronização concorrente e registros simultâneos deve apresentar menos de 10 falhas
- [RNF8](Requisitos#rnf8---tempo-de-resposta-do-servidor): aplicável às histórias que leem ou escrevem no servidor; requisições ao servidor não devem ultrapassar 2 segundos em rede estável 4g ou mais rápida
- [RNF9](Requisitos#rnf9---compatibilidade-com-android): aplicável a todo o aplicativo; todos os fluxos devem funcionar a partir do Android API 24 até a versão mais recente suportada pelo projeto
- [RNF10](Requisitos#rnf10---cobertura-de-testes): aplicável às histórias com lógica de negócio; o relatório deve demonstrar cobertura mínima de 70% das linhas de lógica de negócio

# Água

## US-001 - Registrar consumo de água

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

## US-002 - Exibir consumo diário no componente de hidratação

Como usuário,
quero visualizar no componente de hidratação quanto de água ingeri ao longo do dia,
para acompanhar meu consumo diário de água.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder ver o consumo atual de água do dia
- após novo registro, o total exibido deve ser atualizado
- o componente deve ser reutilizado pela tela inicial da US-014, sem criar uma segunda tela inicial

**Dependências**
- US-001 - Registrar consumo de água

**Entrega Compartilhada**
- o componente deve ser integrado pela US-014 - Visualizar resumo diário na tela inicial

**Requisitos Relacionados**
- [RF3](Requisitos#rf3---exibir-tela-inicial) — recorte de hidratação do resumo diário
- [RF74](Requisitos#rf74---exibir-resumo-diário-na-tela-inicial)

## US-003 - Criar meta diária de água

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

## US-004 - Exibir progresso de meta de consumo de água

Como usuário,
quero acompanhar o progresso da minha meta diária de consumo de água,
para saber meu progresso atual em relação à meta.

**Prioridade: Alta**

**Critérios de Aceitação**
- o progresso da meta diária deve ser exibido por meio de uma barra de progresso
- o sistema deve exibir a porcentagem de consumo de água em relação à meta diária
- a porcentagem deve ser calculada com base no consumo diário atual e na meta diária definida pelo usuário
- após um novo registro, edição ou exclusão de consumo de água, o progresso exibido deve ser atualizado

**Dependências**
- US-001 - Registrar consumo de água
- US-003 - Criar meta diária de água

**Requisitos Relacionados**
- [RF5](Requisitos#rf5---progresso-diário-de-consumo-de-água)

## US-005 - Editar e excluir consumo de água

Como usuário,
quero editar e excluir registros dos meus consumos de água,
para corrigir algum eventual erro.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder editar a quantidade de água de um consumo já registrado
- o valor editado deve ser maior que zero
- o usuário deve poder excluir um registro de consumo de água
- após a edição ou exclusão de um registro, o consumo diário e o progresso da meta devem ser atualizados

**Requisitos Relacionados**
- [RF61](Requisitos#rf61---editar-ou-excluir-registros)

## US-006 - Visualizar recomendação de hidratação diária

Como usuário,
quero visualizar a quantidade de água recomendada para mim por dia,
para saber quanto devo consumir para me manter hidratado.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o sistema deve calcular a quantidade recomendada de água para o usuário
- o cálculo deve considerar o peso do usuário
- o cálculo deve considerar as atividades físicas realizadas pelo usuário
- a quantidade recomendada deve ser exibida em mL ou litros
- a recomendação deve ser atualizada quando os dados utilizados no cálculo forem alterados

**Requisitos Relacionados**
- [RF78](Requisitos#rf78---calcular-necessidade-de-hidratação)

## US-007 - Receber lembrete para beber água

Como usuário,
quero receber lembretes para beber água ao longo do dia,
para me ajudar a manter uma rotina de hidratação.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o sistema deve enviar uma notificação local lembrando o usuário de beber água
- a notificação deve ser enviada nos horários definidos para o lembrete de hidratação
- o sistema deve solicitar a permissão necessária para exibir notificações no dispositivo
- caso o usuário não conceda permissão para notificações, o aplicativo deve continuar funcionando normalmente

**Requisitos Relacionados**
- [RF11](Requisitos#rf11---exibir-notificações-push-locais)

## US-008 - Visualizar progresso de hidratação no painel

Como usuário,
quero visualizar meu progresso de hidratação no painel de progresso,
para acompanhar minha evolução em relação à minha meta de consumo de água.

**Prioridade: Média**

**Critérios de Aceitação**
- o painel deve exibir o progresso do consumo de água em relação à meta definida pelo usuário
- o usuário deve poder visualizar o progresso nos períodos diário, semanal e mensal
- o progresso deve ser apresentado por meio de indicadores visuais
- o painel deve utilizar anéis de progresso para representar visualmente o avanço em relação à meta
- o indicador de hidratação deve integrar o painel geral da US-054, sem criar um painel separado

**Dependências**
- US-054 - Visualizar painel geral de progresso

**Requisitos Relacionados**
- [RF32](Requisitos#rf32---exibir-painel-de-progresso)

# Autenticação e Conta

## US-009 - Criar uma conta

Como usuário,
quero criar uma conta utilizando meu e-mail e uma senha,
para acessar as funcionalidades do aplicativo com uma conta própria.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder informar um endereço de e-mail
- o usuário deve poder informar uma senha
- o usuário deve confirmar a senha informada
- o sistema deve validar o formato do endereço de e-mail
- a conta somente deve ser criada quando a senha e a confirmação de senha corresponderem

**Requisitos Relacionados**
- [RF1](Requisitos#rf1---criar-uma-conta)

## US-010 - Entrar com e-mail e senha

Como usuário,
quero entrar na minha conta utilizando meu e-mail e senha,
para acessar meus dados e funcionalidades do aplicativo.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder informar seu endereço de e-mail
- o usuário deve poder informar sua senha
- o sistema deve validar o formato do endereço de e-mail antes de realizar o login
- o sistema deve permitir a autenticação utilizando as credenciais informadas

**Requisitos Relacionados**
- [RF86](Requisitos#rf86---login-com-e-mail-e-senha)

## US-011 - Entrar com biometria

Como usuário,
quero utilizar a biometria do meu dispositivo para entrar na minha conta,
para tornar o acesso ao aplicativo mais rápido.

**Prioridade: Média**

**Critérios de Aceitação**
- o aplicativo deve oferecer uma opção de login por biometria
- o usuário deve poder iniciar a autenticação biométrica pelo aplicativo
- o acesso à conta deve ser permitido após a autenticação biométrica ser concluída com sucesso

**Requisitos Relacionados**
- [RF2](Requisitos#rf2---login-por-biometria)

## US-012 - Manter a sessão autenticada com JWT

Como usuário,
quero que minha sessão seja autenticada de forma segura,
para acessar os recursos protegidos do aplicativo após realizar o login.

**Prioridade: Alta**

**Critérios de Aceitação**
- após o login, o servidor deve emitir um token JWT
- o cliente deve armazenar o token em mecanismo protegido pelo Android, respaldado pelo Android Keystore
- o token JWT deve ser enviado nas requisições que acessam recursos protegidos

**Requisitos Relacionados**
- [RF28](Requisitos#rf28---autenticar-utilizando-jwt)

## US-013 - Renovar a sessão automaticamente

Como usuário,
quero que minha sessão seja renovada automaticamente antes de expirar,
para continuar utilizando o aplicativo sem precisar realizar o login novamente.

**Prioridade: Alta**

**Critérios de Aceitação**
- o sistema deve utilizar um refresh token para renovar a autenticação
- o refresh token deve ser armazenado de forma segura
- a renovação do token JWT deve ocorrer antes de sua expiração
- a renovação deve ocorrer de forma silenciosa, sem exigir uma nova ação de login do usuário

**Requisitos Relacionados**
- [RF29](Requisitos#rf29---renovar-token-jwt-automaticamente)

# Tela Inicial e Resumo Diário

## US-014 - Visualizar resumo diário na tela inicial

Como usuário,
quero visualizar na tela inicial um resumo das minhas principais métricas do dia,
para acompanhar rapidamente meu estado diário em um único lugar.

**Prioridade: Alta**

**Critérios de Aceitação**
- após o login, o usuário deve ser redirecionado para a tela inicial
- a tela inicial deve exibir passos, calorias consumidas e água ingerida
- o resumo deve utilizar os dados obtidos do backend por API REST
- o resumo deve ser atualizado quando houver novos registros relacionados às métricas exibidas

**Dependências**
- US-002 - Exibir consumo diário no componente de hidratação
- US-022 - Acompanhar consumo e meta de calorias
- US-031 - Consultar histórico e estatísticas de atividades

**Requisitos Relacionados**
- [RF3](Requisitos#rf3---exibir-tela-inicial)
- [RF74](Requisitos#rf74---exibir-resumo-diário-na-tela-inicial)

## US-015 - Visualizar mensagem de boas-vindas

Como usuário,
quero visualizar uma mensagem de boas-vindas personalizada na tela inicial,
para ter uma experiência inicial mais personalizada.

**Prioridade: Baixa**

**Critérios de Aceitação**
- a mensagem deve incluir o nome do usuário
- a tela deve exibir uma dica de saúde do dia
- a dica deve ser obtida de uma API pública de frases motivacionais

**Requisitos Relacionados**
- [RF85](Requisitos#rf85---exibir-mensagem-de-boas-vindas)

# Perfil, Preferências e Configurações

## US-016 - Visualizar e editar perfil

Como usuário,
quero visualizar e editar os dados do meu perfil,
para manter minhas informações pessoais atualizadas.

**Prioridade: Alta**

**Critérios de Aceitação**
- o perfil deve permitir visualizar e editar foto, nome, data de nascimento, peso atual, altura e gênero
- o e-mail não deve ser editável
- os dados devem ser validados antes do envio
- a idade deve ser calculada a partir da data de nascimento
- a idade exibida deve ser atualizada automaticamente conforme a data atual

**Requisitos Relacionados**
- [RF30](Requisitos#rf30---visualizar-e-editar-perfil)
- [RF31](Requisitos#rf31---calcular-idade-do-usuário)

## US-017 - Gerenciar múltiplos perfis de saúde

Como usuário,
quero cadastrar e alternar entre diferentes perfis de saúde,
para acompanhar dados de diferentes membros sem precisar sair da conta.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder cadastrar múltiplos perfis de saúde
- cada perfil deve poder representar um membro diferente da família
- o usuário deve poder alternar entre perfis sem realizar logout
- os dados sincronizados devem ser identificados pelo perfil correspondente
- dados de perfis diferentes não devem ser misturados

**Requisitos Relacionados**
- [RF57](Requisitos#rf57---cadastrar-múltiplos-perfis-de-saúde)
- [RF58](Requisitos#rf58---sincronizar-dados-por-perfil)

# Alimentação e Diário Alimentar

## US-018 - Registrar e gerenciar refeições

Como usuário,
quero registrar, editar e excluir minhas refeições diárias,
para manter meu diário alimentar atualizado.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder informar nome do alimento, horário e quantidade
- a quantidade deve poder ser registrada em gramas ou mililitros
- as refeições devem ser armazenadas localmente
- o usuário deve poder editar ou excluir registros de refeições
- alterações e exclusões devem atualizar a interface e as estatísticas relacionadas
- o usuário deve poder buscar refeições por uma data selecionada em calendário

**Requisitos Relacionados**
- [RF6](Requisitos#rf6---cadastrar-refeições-diárias)
- [RF53](Requisitos#rf53---buscar-registros-por-data)
- [RF61](Requisitos#rf61---editar-ou-excluir-registros)

## US-019 - Sincronizar refeições com o servidor

Como usuário,
quero sincronizar com o servidor as refeições cadastradas localmente,
para manter meus registros alimentares disponíveis após recuperar a conexão.

**Prioridade: Alta**

**Critérios de Aceitação**
- refeições cadastradas offline devem ser sincronizadas quando houver conexão com a internet
- a sincronização deve utilizar uma fila de itens pendentes
- falhas de sincronização devem permitir novas tentativas

**Dependências**
- US-018 - Registrar e gerenciar refeições
- US-065 - Usar o aplicativo em modo offline

**Requisitos Relacionados**
- [RF7](Requisitos#rf7---sincronizar-refeições-com-o-servidor)

## US-020 - Receber lembrete para registrar refeições

Como usuário,
quero receber lembretes para registrar minhas refeições,
para não esquecer de manter meu diário alimentar atualizado.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o sistema deve enviar notificações locais em horários predefinidos para lembrar o registro de refeições
- o lembrete deve utilizar o mecanismo de notificações locais do aplicativo

**Requisitos Relacionados**
- [RF11](Requisitos#rf11---exibir-notificações-push-locais)

## US-021 - Localizar alimentos e consultar informações nutricionais

Como usuário,
quero localizar alimentos por código de barras ou pesquisa por nome e consultar seus dados nutricionais,
para adicionar alimentos ao diário de forma rápida e informada.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder escanear o código de barras de um alimento pela câmera
- o sistema deve consultar as informações nutricionais do alimento escaneado
- devem ser exibidas calorias, proteínas, carboidratos e gorduras
- o alimento consultado deve poder ser adicionado diretamente ao diário alimentar
- o usuário deve poder pesquisar alimentos pelo nome em fontes locais ou remotas
- a pesquisa deve exibir uma lista de resultados e permitir seleção rápida

**Requisitos Relacionados**
- [RF18](Requisitos#rf18---escanear-código-de-barras-de-alimentos)
- [RF19](Requisitos#rf19---exibir-informações-nutricionais-do-alimento)
- [RF20](Requisitos#rf20---pesquisar-alimentos-por-nome)

## US-022 - Acompanhar consumo e meta de calorias

Como usuário,
quero acompanhar meu consumo calórico em relação à minha meta e aos limites por refeição,
para controlar melhor minha alimentação ao longo do dia.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder definir uma meta diária de calorias
- o sistema deve somar as calorias dos alimentos adicionados
- o consumo deve ser comparado com a meta diária
- o saldo de calorias restante deve ser calculado e atualizado em tempo real
- o usuário deve poder definir um limite máximo de calorias por refeição
- o sistema deve avisar quando o limite de uma refeição for excedido

**Requisitos Relacionados**
- [RF9](Requisitos#rf9---definir-metas-pessoais)
- [RF21](Requisitos#rf21---registrar-consumo-calórico-diário)
- [RF68](Requisitos#rf68---definir-limite-de-calorias-por-refeição)

## US-023 - Adicionar e visualizar fotos das refeições

Como usuário,
quero adicionar fotos às refeições e visualizá-las no histórico,
para manter um registro visual do meu diário alimentar.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o usuário deve poder capturar uma foto da refeição pela câmera
- a imagem deve ser associada ao registro da refeição e armazenada localmente
- as imagens devem ser comprimidas antes do armazenamento ou envio
- as fotos das refeições devem ser exibidas no histórico
- o usuário deve poder navegar pelas fotos em formato de carrossel com gestos de deslize

**Requisitos Relacionados**
- [RF50](Requisitos#rf50---adicionar-fotos-às-refeições)
- [RF51](Requisitos#rf51---comprimir-imagens)
- [RF52](Requisitos#rf52---exibir-fotos-das-refeições-em-carrossel)

## US-024 - Definir perfil nutricional

Como usuário,
quero definir e editar meu perfil nutricional,
para receber funcionalidades alimentares compatíveis com meus objetivos e preferências.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder informar objetivo nutricional
- o objetivo deve permitir perder peso, manter peso ou ganhar peso
- o usuário deve poder informar restrições e preferências alimentares
- o perfil nutricional deve ser persistido no servidor
- as informações devem ficar disponíveis para a recomendação de receitas

**Requisitos Relacionados**
- [RF87](Requisitos#rf87---definir-perfil-nutricional)

# Receitas

## US-025 - Cadastrar receitas próprias

Como usuário,
quero cadastrar minhas próprias receitas,
para manter receitas pessoais disponíveis no aplicativo.

**Prioridade: Média**

**Critérios de Aceitação**
- a receita deve permitir informar nome, ingredientes e modo de preparo
- o usuário deve poder informar informações nutricionais estimadas
- a receita deve ser persistida no servidor

**Requisitos Relacionados**
- [RF22](Requisitos#rf22---adicionar-receitas-próprias)

## US-026 - Compartilhar receitas

Como usuário,
quero compartilhar minhas receitas com outros usuários,
para facilitar a troca de receitas.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o sistema deve permitir compartilhamento por código de convite
- o sistema deve permitir compartilhamento por link

**Requisitos Relacionados**
- [RF23](Requisitos#rf23---compartilhar-receitas)

## US-027 - Receber recomendações de receitas

Como usuário,
quero visualizar receitas recomendadas de acordo com meu perfil nutricional,
para encontrar opções compatíveis com minhas metas e preferências.

**Prioridade: Baixa**

**Critérios de Aceitação**
- as recomendações devem utilizar as informações do perfil nutricional
- o sistema deve filtrar receitas adequadas às metas do usuário
- as recomendações devem ser ordenadas antes da exibição

**Requisitos Relacionados**
- [RF24](Requisitos#rf24---recomendar-receitas)

## US-028 - Avaliar receitas

Como usuário,
quero avaliar receitas que experimentei,
para registrar minha opinião sobre as receitas.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o usuário deve poder atribuir uma nota de 1 a 5
- o comentário deve ser opcional
- a avaliação deve ser persistida no servidor

**Requisitos Relacionados**
- [RF25](Requisitos#rf25---avaliar-receitas)

# Atividades Físicas e Treinos

## US-029 - Registrar e gerenciar atividades físicas

Como usuário,
quero registrar, editar e excluir minhas atividades físicas,
para acompanhar os exercícios que realizo.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder registrar caminhada, corrida e ciclismo
- o registro deve permitir informar duração e distância percorrida
- o sistema deve calcular calorias gastas com base no peso e no tipo de atividade
- o usuário deve poder editar ou excluir atividades registradas
- adições, alterações e exclusões devem atualizar estatísticas e interface relacionadas

**Requisitos Relacionados**
- [RF12](Requisitos#rf12---registrar-atividades-físicas)
- [RF61](Requisitos#rf61---editar-ou-excluir-registros)

## US-030 - Rastrear atividade ao ar livre

Como usuário,
quero rastrear uma atividade ao ar livre com GPS, mapa e controles de pausa,
para acompanhar com precisão o trajeto e o desempenho da atividade.

**Prioridade: Alta**

**Critérios de Aceitação**
- o GPS deve coletar localização, rota e distância percorrida
- o trajeto deve ser exibido em um mapa por meio de uma polilinha
- o usuário deve poder pausar e retomar a atividade
- durante a pausa, tempo, distância acumulada e dados já coletados devem ser preservados
- para corridas, o sistema deve calcular o ritmo médio em minutos por quilômetro a partir de distância e tempo

**Dependências**
- US-029 - Registrar e gerenciar atividades físicas

**Requisitos Relacionados**
- [RF13](Requisitos#rf13---rastrear-atividade-por-gps)
- [RF14](Requisitos#rf14---exibir-rota-da-atividade-no-mapa)
- [RF15](Requisitos#rf15---pausar-e-retomar-atividade-física)
- [RF62](Requisitos#rf62---calcular-ritmo-médio-de-corrida)

## US-031 - Consultar histórico e estatísticas de atividades

Como usuário,
quero consultar meu histórico e minhas estatísticas de atividades,
para acompanhar minha evolução física ao longo do tempo.

**Prioridade: Alta**

**Critérios de Aceitação**
- o histórico deve exibir data, tipo, duração, distância e calorias gastas
- o usuário deve poder ordenar atividades por data ou tipo
- o usuário deve poder buscar atividades por uma data selecionada em calendário
- o sistema deve exibir totais semanais e mensais de calorias gastas e passos acumulados
- o sistema deve comparar a média de passos dos últimos 7 dias com os 7 dias anteriores
- a tendência de passos deve ser indicada visualmente por uma seta para cima ou para baixo

**Requisitos Relacionados**
- [RF16](Requisitos#rf16---exibir-histórico-de-atividades-físicas)
- [RF17](Requisitos#rf17---exibir-estatísticas-de-atividades)
- [RF53](Requisitos#rf53---buscar-registros-por-data)
- [RF54](Requisitos#rf54---calcular-tendência-de-passos)

## US-032 - Acompanhar frequência cardíaca nas atividades

Como usuário,
quero registrar minha frequência cardíaca e visualizar a média durante atividades físicas,
para acompanhar meu esforço durante os exercícios.

**Prioridade: Média**

**Critérios de Aceitação**
- a frequência cardíaca deve poder ser obtida por dispositivo vestível pareado
- deve existir entrada manual como alternativa
- o sistema deve exibir a frequência cardíaca média da atividade

**Requisitos Relacionados**
- [RF33](Requisitos#rf33---registrar-frequência-cardíaca)
- [RF80](Requisitos#rf80---exibir-frequência-cardíaca-média-da-atividade)

## US-033 - Realizar treino guiado de alta intensidade

Como usuário,
quero utilizar um treino guiado de alta intensidade,
para seguir corretamente os períodos de esforço e descanso.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o treino deve possuir cronômetro de trabalho
- o treino deve possuir cronômetro de descanso
- o sistema deve emitir sons de aviso e vibrações nas trocas de fase

**Requisitos Relacionados**
- [RF48](Requisitos#rf48---oferecer-treino-guiado-de-alta-intensidade)

## US-034 - Criar plano semanal de treino e receber lembretes

Como usuário,
quero criar um plano semanal de treino e receber lembretes nos dias planejados,
para seguir minha rotina de exercícios.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder selecionar os dias da semana
- cada dia planejado deve permitir definir o tipo de exercício
- o sistema deve notificar o usuário no início de cada dia planejado
- as notificações devem utilizar o mecanismo de notificações locais do aplicativo

**Requisitos Relacionados**
- [RF63](Requisitos#rf63---criar-planos-de-treino-semanais)
- [RF11](Requisitos#rf11---exibir-notificações-push-locais)

## US-035 - Definir meta diária de passos e receber alerta de proximidade

Como usuário,
quero definir uma meta diária de passos e ser avisado quando estiver perto de alcançá-la,
para me motivar a atingir meu objetivo diário de atividade.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder definir uma meta diária de passos
- a meta deve ser persistida no perfil do usuário
- o sistema deve considerar que o usuário está próximo da meta ao atingir 90% da quantidade diária de passos definida
- ao atingir 90% da meta, deve ser exibida uma mensagem motivacional uma única vez no dia

**Requisitos Relacionados**
- [RF9](Requisitos#rf9---definir-metas-pessoais)
- [RF64](Requisitos#rf64---alertar-proximidade-da-meta-de-passos)

## US-036 - Configurar privacidade das atividades

Como usuário,
quero definir quem pode visualizar minhas atividades físicas,
para controlar a exposição dos meus dados de atividade.

**Prioridade: Média**

**Critérios de Aceitação**
- a atividade deve poder ser definida como pública para amigos ou privada
- a visibilidade deve poder ser definida no registro ou na edição da atividade
- atividades privadas não devem ser exibidas para outros usuários
- a visibilidade deve poder ser alterada posteriormente
- somente atividades públicas devem permitir curtidas e comentários de amigos

**Requisitos Relacionados**
- [RF88](Requisitos#rf88---configurar-privacidade-das-atividades)

# Peso e Evolução Corporal

## US-037 - Calcular IMC

Como usuário,
quero calcular meu índice de massa corporal,
para entender minha classificação de IMC a partir de peso e altura.

**Prioridade: Alta**

**Critérios de Aceitação**
- o cálculo deve utilizar peso e altura
- o resultado deve ser classificado como abaixo do peso, normal, sobrepeso ou obesidade

**Requisitos Relacionados**
- [RF8](Requisitos#rf8---calculadora-de-imc)

## US-038 - Definir meta de peso e visualizar previsão

Como usuário,
quero definir uma meta de peso e visualizar uma estimativa de tempo para atingi-la,
para acompanhar meu objetivo de evolução corporal.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder definir uma meta de peso
- a meta deve ser persistida no perfil do usuário
- a estimativa deve considerar a meta de peso e o déficit calórico diário atual
- a previsão deve ser exibida em semanas

**Requisitos Relacionados**
- [RF9](Requisitos#rf9---definir-metas-pessoais)
- [RF72](Requisitos#rf72---estimar-tempo-para-atingir-meta-de-peso)

## US-039 - Acompanhar evolução do peso

Como usuário,
quero visualizar minha evolução de peso e compará-la com semanas anteriores,
para entender como meu peso está mudando ao longo do tempo.

**Prioridade: Alta**

**Critérios de Aceitação**
- o sistema deve exibir um gráfico de linhas semanal com a evolução do peso
- o usuário deve poder comparar dados atuais com semanas anteriores
- a comparação deve poder ser exibida em gráfico de barras e valores lado a lado

**Requisitos Relacionados**
- [RF10](Requisitos#rf10---exibir-gráfico-de-evolução-do-peso)
- [RF38](Requisitos#rf38---comparar-dados-com-semanas-anteriores)

## US-040 - Calcular gasto calórico basal

Como usuário,
quero visualizar meu gasto calórico basal,
para usar essa informação no acompanhamento das minhas metas.

**Prioridade: Média**

**Critérios de Aceitação**
- o cálculo deve utilizar a equação de Harris-Benedict
- o cálculo deve considerar peso, altura, idade e gênero
- o resultado deve ser exibido na tela de metas

**Requisitos Relacionados**
- [RF44](Requisitos#rf44---calcular-gasto-calórico-basal)

## US-041 - Visualizar balanço energético

Como usuário,
quero visualizar a relação entre calorias consumidas e calorias gastas,
para acompanhar meu balanço energético ao longo dos dias.

**Prioridade: Média**

**Critérios de Aceitação**
- o sistema deve exibir um gráfico de dispersão
- o gráfico deve relacionar calorias consumidas, calorias gastas e dias registrados

**Requisitos Relacionados**
- [RF46](Requisitos#rf46---exibir-gráfico-de-balanço-energético)

## US-042 - Receber lembrete semanal de pesagem

Como usuário,
quero configurar um lembrete semanal para me pesar,
para manter meu acompanhamento de peso atualizado.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o usuário deve poder escolher dia da semana e horário
- o sistema deve enviar uma notificação no horário configurado
- a notificação deve permitir iniciar o registro do peso

**Requisitos Relacionados**
- [RF79](Requisitos#rf79---criar-lembrete-semanal-de-pesagem)

## US-043 - Comparar fotos de antes e depois

Como usuário,
quero adicionar e comparar fotos de antes e depois,
para acompanhar visualmente minha transformação física.

**Prioridade: Baixa**

**Critérios de Aceitação**
- as fotos devem ser armazenadas no diretório privado do aplicativo, sem acesso público por outros aplicativos
- o usuário deve poder armazenar fotos de antes e de depois
- o sistema deve permitir comparação visual entre as fotos

**Requisitos Relacionados**
- [RF82](Requisitos#rf82---adicionar-fotos-de-antes-e-depois)

# Saúde e Bem-estar

## US-044 - Realizar exercício de respiração guiada

Como usuário,
quero realizar um exercício diário de respiração profunda guiada,
para incorporar uma prática curta de bem-estar à minha rotina.

**Prioridade: Média**

**Critérios de Aceitação**
- o exercício deve ter duração de 3 minutos
- o sistema deve exibir um cronômetro visual guiado
- o usuário deve receber lembrete diário para realizar o exercício

**Requisitos Relacionados**
- [RF34](Requisitos#rf34---exercício-de-respiração-guiada)

## US-045 - Avaliar qualidade do sono

Como usuário,
quero registrar minhas horas de sono e receber uma avaliação,
para acompanhar a qualidade do meu descanso.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve informar a quantidade de horas dormidas
- o sistema deve comparar o valor com a recomendação de 8 horas
- deve ser exibida uma mensagem de incentivo ou alerta

**Requisitos Relacionados**
- [RF35](Requisitos#rf35---avaliar-qualidade-do-sono)

## US-046 - Criar lembretes de medicação

Como usuário,
quero cadastrar lembretes para meus medicamentos,
para não esquecer os horários programados.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve informar nome do medicamento, dosagem e frequência
- o sistema deve enviar notificações locais nos horários programados

**Requisitos Relacionados**
- [RF36](Requisitos#rf36---criar-lembretes-de-medicação)

## US-047 - Manter diário de humor e sintomas

Como usuário,
quero registrar meu humor e sintomas apresentados durante o dia,
para acompanhar meu bem-estar e possíveis padrões.

**Prioridade: Média**

**Critérios de Aceitação**
- o humor deve poder ser registrado em escala de 1 a 5 com notas
- o histórico de humor deve ser mantido
- o usuário deve poder registrar sintomas como dor de cabeça e fadiga
- os sintomas devem poder ser associados a alimentos e atividades

**Requisitos Relacionados**
- [RF45](Requisitos#rf45---registrar-humor-diário)
- [RF76](Requisitos#rf76---registrar-sintomas-diários)

## US-048 - Configurar jejum intermitente

Como usuário,
quero definir um período de jejum intermitente,
para acompanhar o tempo restante do meu período de jejum.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve informar horário de início e horário de término
- o sistema deve exibir um cronômetro regressivo
- a contagem deve ser atualizada a cada segundo

**Requisitos Relacionados**
- [RF47](Requisitos#rf47---configurar-jejum-intermitente)

## US-049 - Registrar oxigenação no sangue

Como usuário,
quero registrar minha oxigenação no sangue e acompanhar tendências,
para manter um histórico das minhas medições.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o valor deve poder ser obtido por oxímetro compatível
- deve existir entrada manual como alternativa
- o sistema deve armazenar o histórico
- o sistema deve exibir tendências das medições

**Requisitos Relacionados**
- [RF49](Requisitos#rf49---registrar-oxigenação-no-sangue)

## US-050 - Registrar pressão arterial

Como usuário,
quero registrar e acompanhar minha pressão arterial,
para manter um histórico das minhas medições.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve informar pressão sistólica e diastólica
- o sistema deve manter o histórico das medições
- as medições devem poder ser visualizadas em gráfico de linha

**Requisitos Relacionados**
- [RF75](Requisitos#rf75---registrar-pressão-arterial)

## US-051 - Gerenciar documentos e resumo para o médico

Como usuário,
quero anexar documentos médicos e compartilhar um resumo diário das minhas métricas,
para organizar informações de saúde que posso levar ou enviar ao meu médico.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder anexar documentos em PDF ou imagem ao perfil
- os anexos podem representar resultados de exames ou notas médicas
- o sistema deve permitir gerar um resumo com as principais métricas de saúde do dia
- o resumo deve poder ser compartilhado por e-mail ou mensagem

**Requisitos Relacionados**
- [RF59](Requisitos#rf59---anexar-documentos-médicos)
- [RF65](Requisitos#rf65---compartilhar-resumo-diário-com-médico)

## US-052 - Ativar modo de foco

Como usuário,
quero ativar um modo de foco durante exercícios ou meditação,
para evitar distrações durante atividades de concentração.

**Prioridade: Média**

**Critérios de Aceitação**
- o modo de foco deve poder ser utilizado em exercícios e meditação
- as notificações devem ser bloqueadas enquanto o modo estiver ativo

**Requisitos Relacionados**
- [RF77](Requisitos#rf77---ativar-modo-de-foco)

# Notificações e Lembretes

## US-053 - Suspender notificações temporariamente

Como usuário,
quero suspender temporariamente as notificações do aplicativo,
para ficar sem interrupções sem perder meus agendamentos futuros.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o usuário deve poder suspender notificações por 1 hora, 8 horas ou 24 horas
- os agendamentos futuros devem ser mantidos
- a suspensão deve apenas suprimir temporariamente as notificações

**Requisitos Relacionados**
- [RF55](Requisitos#rf55---desativar-notificações-temporariamente)

# Progresso, Histórico e Relatórios

## US-054 - Visualizar painel geral de progresso

Como usuário,
quero visualizar meu progresso geral em relação às metas,
para acompanhar diferentes objetivos em um único painel.

**Prioridade: Alta**

**Critérios de Aceitação**
- o painel deve permitir visualização diária, semanal e mensal
- o progresso deve ser apresentado por indicadores visuais
- o painel deve utilizar anéis de progresso

**Requisitos Relacionados**
- [RF32](Requisitos#rf32---exibir-painel-de-progresso)

## US-055 - Visualizar linha do tempo de registros

Como usuário,
quero visualizar uma linha do tempo com meus registros de saúde,
para consultar diferentes tipos de registros em ordem cronológica.

**Prioridade: Média**

**Critérios de Aceitação**
- a linha do tempo deve combinar refeições, atividades, peso e humor
- os registros devem ser exibidos em ordem cronológica reversa

**Requisitos Relacionados**
- [RF60](Requisitos#rf60---exibir-linha-do-tempo)

## US-056 - Exportar dados de saúde em CSV

Como usuário,
quero exportar meus dados de saúde em formato CSV,
para usar meus dados fora do aplicativo.

**Prioridade: Média**

**Critérios de Aceitação**
- o arquivo deve incluir peso, atividades e refeições
- o usuário deve poder salvar o arquivo localmente
- o usuário deve poder enviar o arquivo por e-mail

**Requisitos Relacionados**
- [RF27](Requisitos#rf27---exportar-dados-de-saúde-em-csv)

## US-057 - Gerar relatório semanal em PDF

Como usuário,
quero gerar um relatório semanal em PDF,
para consultar e compartilhar um resumo das métricas registradas na semana.

**Prioridade: Média**

**Critérios de Aceitação**
- o relatório deve conter água, passos, peso, calorias consumidas, calorias gastas e atividades registradas na semana
- o relatório deve ser gerado em formato PDF
- o usuário deve poder compartilhar o arquivo pelo Android

**Requisitos Relacionados**
- [RF37](Requisitos#rf37---gerar-relatório-semanal-em-pdf)

## US-058 - Gerar relatório mensal de progresso

Como usuário,
quero gerar um relatório mensal do meu progresso,
para entender meus resultados e pontos de melhoria no mês.

**Prioridade: Média**

**Critérios de Aceitação**
- o relatório deve conter água, passos, peso, calorias consumidas, calorias gastas e atividades registradas no mês
- o relatório deve incluir um resumo textual
- o relatório deve apresentar pontos positivos e áreas de melhoria

**Requisitos Relacionados**
- [RF81](Requisitos#rf81---gerar-relatório-mensal-de-progresso)

# Social e Gamificação

## US-059 - Desbloquear conquistas

Como usuário,
quero receber conquistas quando atingir marcos no aplicativo,
para acompanhar meu progresso de forma motivadora.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o sistema deve conceder badges para marcos atingidos
- as regras podem incluir 10.000 passos em um dia
- as regras podem incluir 7 dias consecutivos registrando refeições

**Requisitos Relacionados**
- [RF39](Requisitos#rf39---sistema-de-conquistas)

## US-060 - Compartilhar conquistas

Como usuário,
quero compartilhar minhas conquistas em redes sociais,
para divulgar marcos que alcancei.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o conteúdo compartilhado deve incluir o badge
- o conteúdo deve incluir a estatística da conquista
- o aplicativo deve gerar uma imagem para compartilhamento

**Requisitos Relacionados**
- [RF40](Requisitos#rf40---compartilhar-conquistas)

## US-061 - Adicionar e gerenciar amigos

Como usuário,
quero adicionar usuários como amigos e gerenciar minha lista de amizades,
para controlar com quem compartilho e comparo meu progresso.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o sistema deve gerar um QR Code único para o perfil
- outro usuário deve poder escanear o QR Code para iniciar a adição como amigo
- o usuário deve poder visualizar, aceitar e recusar solicitações de amizade
- o usuário deve poder remover amigos
- a lista de amigos deve ser atualizada após alterações
- a relação de amizade deve permanecer sincronizada com o servidor

**Requisitos Relacionados**
- [RF69](Requisitos#rf69---gerar-qr-code-do-perfil)
- [RF89](Requisitos#rf89---gerenciar-amigos)

## US-062 - Visualizar progresso dos amigos

Como usuário,
quero visualizar minha lista de amigos e o progresso compartilhado por eles,
para acompanhar o desempenho das pessoas com quem me conectei.

**Prioridade: Baixa**

**Critérios de Aceitação**
- a lista deve exibir o progresso semanal dos amigos
- a lista deve exibir passos e calorias

**Requisitos Relacionados**
- [RF70](Requisitos#rf70---exibir-lista-de-amigos)

## US-063 - Interagir com atividades públicas de amigos

Como usuário,
quero curtir e comentar atividades públicas dos meus amigos,
para interagir com o progresso compartilhado por eles.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o usuário deve poder curtir atividades públicas de amigos
- o usuário deve poder comentar atividades públicas de amigos
- interações devem ser impedidas quando o usuário não for amigo

**Requisitos Relacionados**
- [RF71](Requisitos#rf71---interagir-com-atividades-de-amigos)
- [RF89](Requisitos#rf89---gerenciar-amigos)

# Sincronização, Offline, Backup e Exportação

## US-064 - Sincronizar dados entre dispositivos

Como usuário,
quero manter meus dados sincronizados entre diferentes dispositivos,
para acessar informações atualizadas usando a mesma conta.

**Prioridade: Média**

**Critérios de Aceitação**
- alterações realizadas em um dispositivo devem ser refletidas nos demais
- alterações em registros diferentes devem ser combinadas sem perda de dados
- quando o mesmo registro for alterado em mais de um dispositivo, deve prevalecer a versão com o `updatedAt` mais recente registrado pelo servidor

**Requisitos Relacionados**
- [RF41](Requisitos#rf41---sincronizar-dados-entre-dispositivos)

## US-065 - Usar o aplicativo em modo offline

Como usuário,
quero consultar dados sincronizados e registrar novas informações mesmo sem internet,
para continuar utilizando o aplicativo durante falhas de conexão.

**Prioridade: Alta**

**Critérios de Aceitação**
- o usuário deve poder visualizar registros previamente sincronizados
- novas entradas devem ser armazenadas localmente
- novas entradas devem permanecer em uma fila de sincronização

**Requisitos Relacionados**
- [RF66](Requisitos#rf66---operar-em-modo-offline)

## US-066 - Sincronizar dados periodicamente

Como usuário,
quero ter meus dados sincronizados automaticamente em segundo plano,
para reduzir a necessidade de sincronização manual.

**Prioridade: Média**

**Critérios de Aceitação**
- a sincronização automática deve ocorrer a cada 15 minutos
- a sincronização deve ocorrer somente quando houver conexão com a internet

**Requisitos Relacionados**
- [RF83](Requisitos#rf83---sincronizar-dados-periodicamente)

## US-067 - Exportar e importar configurações

Como usuário,
quero exportar e importar minhas configurações do aplicativo,
para reutilizar metas e lembretes em outra instalação.

**Prioridade: Baixa**

**Critérios de Aceitação**
- a exportação deve incluir metas e lembretes
- o formato utilizado deve ser JSON
- o sistema deve permitir importar novamente as configurações exportadas

**Requisitos Relacionados**
- [RF43](Requisitos#rf43---exportar-e-importar-configurações)

## US-068 - Exportar backup completo

Como usuário,
quero exportar um backup completo dos meus dados em JSON,
para manter uma cópia pessoal das minhas informações.

**Prioridade: Média**

**Critérios de Aceitação**
- o backup deve ser gerado em formato JSON
- o backup deve incluir configurações, histórico e dados de saúde

**Requisitos Relacionados**
- [RF84](Requisitos#rf84---exportar-backup-completo-em-json)

## US-069 - Limpar registros antigos

Como usuário,
quero autorizar a limpeza de registros com mais de um ano,
para manter meus dados antigos sob controle.

**Prioridade: Média**

**Critérios de Aceitação**
- o sistema deve identificar registros com mais de um ano
- o sistema deve solicitar confirmação do usuário antes da exclusão

**Requisitos Relacionados**
- [RF67](Requisitos#rf67---limpar-registros-antigos)

# Experiência e Personalização do Aplicativo

## US-070 - Utilizar modo escuro

Como usuário,
quero utilizar o modo escuro conforme a configuração do meu dispositivo,
para manter a aparência do aplicativo consistente com o Android.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o modo escuro deve ser ativado automaticamente conforme as configurações do sistema Android

**Requisitos Relacionados**
- [RF26](Requisitos#rf26---utilizar-modo-escuro)

## US-071 - Alterar unidades de medida

Como usuário,
quero alternar entre os sistemas métrico e imperial,
para visualizar as medidas no padrão que prefiro.

**Prioridade: Média**

**Critérios de Aceitação**
- o usuário deve poder escolher entre sistema métrico e imperial
- a alteração deve afetar peso, altura e distância

**Requisitos Relacionados**
- [RF42](Requisitos#rf42---alterar-unidades-de-medida)

## US-072 - Visualizar ajuda e tutorial

Como usuário,
quero acessar ajuda e um tutorial interativo das principais funcionalidades,
para entender como utilizar o aplicativo.

**Prioridade: Baixa**

**Critérios de Aceitação**
- a tela de ajuda deve conter perguntas frequentes
- o tutorial deve apresentar as principais funcionalidades
- o tutorial deve ser exibido na primeira utilização

**Requisitos Relacionados**
- [RF56](Requisitos#rf56---exibir-ajuda-e-tutorial)

## US-073 - Personalizar cor do tema

Como usuário,
quero escolher a cor principal do aplicativo,
para personalizar a aparência da interface.

**Prioridade: Baixa**

**Critérios de Aceitação**
- o usuário deve escolher a cor em uma paleta predefinida
- a cor escolhida deve ser aplicada em toda a aplicação

**Requisitos Relacionados**
- [RF73](Requisitos#rf73---personalizar-cor-do-tema)
