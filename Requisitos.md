# Funcionais

## RF1 - Criar uma conta

O sistema deve permitir que o usuario crie uma conta.

**Entrada:**
- endereço de email
- senha

**Validações:**
- confirmação de senha
- formato de email

> Este requisito e interessante para o aprendizado porque aborda a criacao de formularios validados em React Native, alem de introduzir conceitos de autenticacao basica e armazenamento de credenciais de forma segura.

## RF2 - Login por biometria

O aplicativo deve oferecer a opcao de login com biometria.

**Bibliotecas**
- react-native-biometrics

> Este requisito ensina como integrar sensores de seguranca do hardware ao aplicativo, explorando as permissoes e os fluxos de autenticacao nativos em um contexto hibrido.


## RF3 - Exibir tela inicial

Apos o login, o usuario deve ser redirecionado para uma tela inicial que exibe um resumo das suas metricas diarias.

**Métricas exibidas:**
- passos
- calorias consumidas
- Água ingerida

**Origem dos dados:**
- servidor backend por uma API REST

**Possíveis tecnologias:**
- fetch
- axios

> Este requisito e importante para aprender sobre comunicacao entre o cliente React Native e o backend, utilizando fetch ou axios para consumir uma API REST.

## RF4 - Registrar consumo de água

O aplicativo deve permitir que o usuario registre manualmente a quantidade de agua consumida ao longo do dia.

**Entrada:**
- botões de atalho
  - 200ml
  - 500ml
  - 1 litro
- campo numérico para valor personalizado

refletir as mudanças em tempo real na interface.

**Possíveis tecnologias:**
- Context API
- Redux

> Este requisito aborda a manipulacao de entrada do usuario e a atualizacao do estado global da aplicacao, utilizando Context API ou Redux para refletir as mudancas em tempo real na interface.

## RF5 - Progresso diário de consumo de água

O sistema deve calcular e exibir o progresso diario de consumo de agua com base em uma meta definida pelo usuario.

**Comportamento esperado:**
- utilizar a meta diária definida pelo usuario
- exibir uma barra de progresso visual
- atualizar a barra de progresso a cada novo registro
- calcular e exibir a porcentagem de consumo em relação à meta

> Este requisito ensina a criar componentes de interface reativos e a aplicar logica de calculo de percentuais no frontend, alem de praticar a renderizacao condicional.

## RF6 - Cadastrar refeições diárias

O sistema deve permitir que o usuário registre suas refeições diárias.

**Dados da refeição:**
- nome do alimento
- horário da refeicao
- quantidade
  - gramas ou mililitros

**Persistência:**
- armazenamento local

**Possíveis tecnologias:**
- SQLite
- AsyncStorage
- react-native-sqlite-storage

> Este requisito e util para aprender sobre persistencia de dados no dispositivo, utilizando bibliotecas como react-native-sqlite-storage, que e gratuita e possui documentacao ampla na comunidade.

## RF7 - Sincronizar refeições com o servidor

O sistema deve sincronizar os dados de refeicoes cadastrados offline com o servidor Node.js sempre que houver conexao com a internet.

**Implementação:**
- fila de sincronização
- retry

> Este requisito ensina conceitos de sincronizacao de dados em aplicativos moveis, lidando com estados de conectividade e estrategias de retry para requisicoes falhas.

## RF8 - Calculadora de IMC

O aplicativo deve fornecer uma calculadora de indice de massa corporal (IMC) que recebe peso e altura do usuario.

**Entrada:**
- peso
- altura

**Classificações:**
- abaixo peso
- normal
- sobrepeso
- obesidade

> Este requisito aborda a implementacao de formulas matematicas e a criacao de telas modais para exibicao de resultados, sendo um otimo exercicio de logica de programacao.

## RF9 - Definir metas pessoais

O sistema deve permitir que o usuario defina metas pessoais de peso, passos diarios, calorias diarias e consumo diário de água.

**Metas:**
- peso
- passos diarios
- calorias diarias
- consumo de água

**Persistencia:**
- servidor
  - perfil do usuário

> Este requisito introduz o conceito de preferencias do usuario e a necessidade de enviar dados estruturados para o backend, praticando a serializacao de objetos em JSON.

## RF10 - Exibir gráfico de evolução do peso

O aplicativo deve exibir um grafico de linhas semanal que mostre a evolucao do peso do usuario.

**Possíveis tecnologias:**
- react-native-svg
- react-native-chart-kit

> Este requisito ensina a criar visualizacoes de dados interativas em React Native, manipulando dados historicos e escalas de eixos para representacao grafica.

## RF11 - Exibir notificações push locais

O sistema deve notificar o usuario por meio de notificacoes push locais em horários pre-definidos.

**Notificações:**
- beber água
- registrar refeições
- realizar atividades físicas

**Possíveis tecnologias:**
- react-native-push-notification

> Este requisito e fundamental para aprender sobre o agendamento de tarefas e a utilizacao de notificacoes como ferramenta de engajamento do usuario, explorando as permissoes de sistema.

## RF12 - Registrar atividades físicas

O aplicativo deve permitir que o usuário registre suas atividades físicas.

**Tipos de atividade:**

* caminhada
* corrida
* ciclismo

**Entrada:**

* duração
* distância percorrida

**Comportamento esperado:**

* calcular as calorias gastas com base no peso do usuário e no tipo de atividade

> Este requisito envolve lógica de cálculo baseada em fórmulas metabólicas e a criação de formulários dinâmicos, sendo um bom exercício de modelagem de dados.

## RF13 - Rastrear atividade por GPS

O sistema deve utilizar o GPS do dispositivo para rastrear a rota e a distância percorrida durante atividades ao ar livre.

**Dados coletados:**

* localização
* rota
* distância percorrida

**Possíveis tecnologias:**

* react-native-geolocation-service

> Este requisito explora a captura de dados de localização em tempo real, o gerenciamento de permissões de localização e a atualização contínua da interface durante a atividade.

## RF14 - Exibir rota da atividade no mapa

O aplicativo deve exibir em um mapa a rota percorrida durante uma atividade física.

**Comportamento esperado:**

* exibir o trajeto realizado
* desenhar uma polilinha utilizando as coordenadas coletadas

**Possíveis tecnologias:**

* MapLibre
* OpenStreetMap

> Este requisito ensina a integrar mapas de código aberto em React Native e a manipular coordenadas geográficas para desenhar rotas.

## RF15 - Pausar e retomar atividade física

O sistema deve permitir que o usuário pause e retome o registro de uma atividade física.

**Comportamento esperado:**

* manter o tempo total corretamente
* manter a distância acumulada
* preservar os dados já coletados durante a pausa

> Este requisito aborda o gerenciamento de estado de temporizadores e a persistência de dados durante ciclos de vida de componentes.

## RF16 - Exibir histórico de atividades físicas

O aplicativo deve oferecer um histórico completo das atividades físicas registradas pelo usuário.

**Dados exibidos:**

* data
* tipo da atividade
* duração
* distância
* calorias gastas

**Ordenação:**

* por data
* por tipo de atividade

**Possíveis tecnologias:**

* FlatList

> Este requisito ensina a implementar filtros e ordenações em listas de dados, utilizando funções de array e renderização otimizada.

## RF17 - Exibir estatísticas de atividades

O sistema deve calcular e exibir os totais de atividades realizadas pelo usuário.

**Períodos:**

* semanal
* mensal

**Métricas:**

* calorias gastas
* passos acumulados

**Exibição:**

* cards informativos

> Este requisito envolve operações de agregação de dados e a apresentação de resumos numéricos, praticando a manipulação de conjuntos de dados maiores.

## RF18 - Escanear código de barras de alimentos

O aplicativo deve permitir que o usuário escaneie o código de barras de alimentos utilizando a câmera do dispositivo.

**Comportamento esperado:**

* capturar o código de barras
* consultar as informações nutricionais do alimento

**Possíveis tecnologias:**

* react-native-vision-camera
* react-native-camera
* Open Food Facts

> Este requisito ensina a capturar imagens, processar códigos de barras e realizar requisições assíncronas a APIs externas.

## RF19 - Exibir informações nutricionais do alimento

O sistema deve exibir as informações nutricionais do alimento escaneado.

**Informações exibidas:**

* calorias
* proteínas
* carboidratos
* gorduras

**Comportamento esperado:**

* permitir que o alimento seja adicionado diretamente ao diário alimentar

> Este requisito ensina a integração entre a captura de dados pela câmera e a atualização do estado da aplicação.

## RF20 - Pesquisar alimentos por nome

O aplicativo deve permitir que o usuário pesquise alimentos pelo nome.

**Origem dos dados:**

* banco de dados local
* banco de dados remoto

**Comportamento esperado:**

* exibir uma lista de resultados
* mostrar informações nutricionais
* permitir a seleção rápida de um alimento

**Implementação:**

* busca com debounce

> Este requisito aborda a implementação de pesquisas assíncronas e a otimização de requisições.

## RF21 - Registrar consumo calórico diário

O sistema deve registrar o consumo calórico diário com base nos alimentos adicionados pelo usuário.

**Comportamento esperado:**

* somar as calorias consumidas
* comparar o consumo com a meta diária
* calcular o saldo restante
* atualizar as informações em tempo real

> Este requisito permite praticar a atualização de estado baseada em múltiplas entradas.

## RF22 - Adicionar receitas próprias

O aplicativo deve permitir que o usuário cadastre suas próprias receitas.

**Dados da receita:**

* nome
* ingredientes
* modo de preparo
* informações nutricionais estimadas

**Persistência:**

* servidor

> Este requisito ensina a criar formulários complexos com múltiplos campos e enviar dados estruturados para o backend.

## RF23 - Compartilhar receitas

O sistema deve permitir que o usuário compartilhe suas receitas com outros usuários.

**Formas de compartilhamento:**

* código de convite
* link

**Possíveis tecnologias:**

* API de compartilhamento nativa do React Native

> Este requisito aborda a geração de links dinâmicos e a lógica de compartilhamento entre dispositivos.

## RF24 - Recomendar receitas

O aplicativo deve exibir receitas recomendadas com base no perfil nutricional do usuário.

**Comportamento esperado:**

* utilizar informações do perfil nutricional
* filtrar receitas adequadas às metas do usuário
* ordenar as recomendações

> Este requisito ensina a implementar sistemas simples de recomendação baseados em regras.

## RF25 - Avaliar receitas

O sistema deve permitir que o usuário avalie receitas experimentadas.

**Entrada:**

* nota de 1 a 5
* comentário opcional

**Persistência:**

* servidor

> Este requisito aborda a criação de componentes de avaliação e a gestão de dados relacionados entre usuários e receitas.

## RF26 - Utilizar modo escuro

O aplicativo deve oferecer um modo escuro que seja ativado automaticamente conforme as configurações do sistema Android.

**Possíveis tecnologias:**

* useColorScheme

> Este requisito ensina a adaptar a interface ao tema do sistema e a utilizar estilização condicional.

## RF27 - Exportar dados de saúde em CSV

O sistema deve permitir que o usuário exporte seus dados de saúde em formato CSV.

**Dados exportados:**

* peso
* atividades
* refeições

**Formas de exportação:**

* download local
* envio por e-mail

**Possíveis tecnologias:**

* react-native-csv

> Este requisito envolve a geração de arquivos no dispositivo e a serialização de dados tabulares.

## RF28 - Autenticar utilizando JWT

O aplicativo deve implementar autenticação utilizando tokens JWT.

**Comportamento esperado:**

* servidor emitir o token após o login
* cliente armazenar o token
* enviar o token nas requisições protegidas

> Este requisito é fundamental para aprender sobre segurança em APIs, armazenamento seguro de tokens e gerenciamento de sessões.

## RF29 - Renovar token JWT automaticamente

O sistema deve renovar automaticamente o token JWT antes de sua expiração.

**Implementação:**

* refresh token
* armazenamento seguro
* renovação silenciosa

> Este requisito ensina fluxos avançados de autenticação e o tratamento de requisições concorrentes.

## RF30 - Visualizar e editar perfil

O aplicativo deve permitir que o usuário visualize e edite seu perfil.

**Dados do perfil:**

* foto
* nome
* data de nascimento
* peso atual
* altura
* gênero

**Validações:**

* o e-mail não deve ser editável
* validar os dados antes do envio

> Este requisito aborda a criação de telas de perfil com formulários editáveis e validação no cliente.

## RF31 - Calcular idade do usuário

O sistema deve calcular a idade do usuário com base na data de nascimento.

**Comportamento esperado:**

* exibir a idade no perfil
* atualizar o valor automaticamente conforme a data atual

> Este requisito ensina a trabalhar com objetos de data e cálculos de diferença entre datas em JavaScript.

## RF32 - Exibir painel de progresso

O aplicativo deve oferecer um painel com o progresso do usuário em relação às metas.

**Períodos:**

* diário
* semanal
* mensal

**Exibição:**

* indicadores visuais
* anéis de progresso

**Possíveis tecnologias:**

* react-native-svg

> Este requisito incentiva a criação de componentes de visualização personalizados.

## RF33 - Registrar frequência cardíaca

O sistema deve permitir o registro da frequência cardíaca do usuário.

**Origem dos dados:**

* dispositivo vestível pareado
* entrada manual como alternativa

**Possíveis tecnologias:**

* Bluetooth
* react-native-ble-plx

> Este requisito ensina a lidar com dados de sensores externos e a oferecer alternativas de entrada manual.

## RF34 - Exercício de respiração guiada

O aplicativo deve enviar lembretes diários para que o usuário realize exercícios de respiração profunda.

**Comportamento esperado:**

* exercício com duração de 3 minutos
* cronômetro visual guiado

**Possíveis tecnologias:**

* Animated API

> Este requisito aborda a criação de animações simples para orientar o usuário durante uma atividade de bem-estar.

## RF35 - Avaliar qualidade do sono

O sistema deve calcular a qualidade do sono com base nas horas registradas pelo usuário.

**Entrada:**

* quantidade de horas dormidas

**Comportamento esperado:**

* comparar com a recomendação de 8 horas
* exibir mensagem de incentivo ou alerta

> Este requisito ensina a criar métricas simples de saúde e feedback textual personalizado.

## RF36 - Criar lembretes de medicação

O aplicativo deve permitir que o usuário defina lembretes para medicamentos.

**Entrada:**

* nome do medicamento
* dosagem
* frequência

**Comportamento esperado:**

* enviar notificações locais nos horários programados

> Este requisito explora notificações recorrentes e a gestão de tarefas relacionadas à saúde.

## RF37 - Gerar relatório semanal em PDF

O sistema deve gerar um relatório semanal contendo as métricas registradas pelo usuário.

**Formato:**

* PDF

**Possíveis tecnologias:**

* react-native-html-to-pdf
* template HTML

**Comportamento esperado:**

* permitir o compartilhamento do arquivo pelo Android

> Este requisito ensina a gerar documentos complexos no dispositivo e compartilhar arquivos.

## RF38 - Comparar dados com semanas anteriores

O aplicativo deve permitir que o usuário compare os dados atuais com os de semanas anteriores.

**Exibição:**

* gráfico de barras
* valores lado a lado

> Este requisito aborda a comparação entre conjuntos de dados e a criação de gráficos comparativos.

## RF39 - Sistema de conquistas

O sistema deve implementar conquistas ou badges para marcos atingidos pelo usuário.

**Exemplos de conquistas:**

* 10.000 passos em um dia
* 7 dias consecutivos registrando refeições

> Este requisito ensina conceitos básicos de gamificação utilizando regras de negócio.

## RF40 - Compartilhar conquistas

O aplicativo deve permitir que o usuário compartilhe suas conquistas em redes sociais.

**Conteúdo compartilhado:**

* badge
* estatística da conquista
* imagem gerada pelo aplicativo

**Possíveis tecnologias:**

* react-native-view-shot
* API de compartilhamento nativa

> Este requisito aborda a captura de componentes como imagens e a integração com o compartilhamento nativo.

## RF41 - Sincronizar dados entre dispositivos

O sistema deve sincronizar os dados do usuário entre diferentes dispositivos utilizando a mesma conta.

**Comportamento esperado:**

* refletir alterações realizadas em outro dispositivo
* resolver conflitos de sincronização

> Este requisito ensina estratégias de sincronização cliente-servidor e gerenciamento de conflitos de dados.

## RF42 - Alterar unidades de medida

O aplicativo deve permitir que o usuário altere as unidades utilizadas pelo sistema.

**Sistemas disponíveis:**

* métrico
* imperial

**Dados afetados:**

* peso
* altura
* distância

> Este requisito aborda configurações globais e propagação de mudanças pela aplicação.

## RF43 - Exportar e importar configurações

O sistema deve permitir a exportação e importação das configurações do aplicativo.

**Dados incluídos:**

* metas
* lembretes

**Formato:**

* JSON

> Este requisito ensina a serializar e desserializar objetos complexos e trabalhar com arquivos no Android.

## RF44 - Calcular gasto calórico basal

O aplicativo deve calcular o gasto calórico basal do usuário utilizando a equação de Harris-Benedict.

**Entrada:**

* peso
* altura
* idade
* gênero

**Comportamento esperado:**

* exibir o resultado na tela de metas

> Este requisito envolve a implementação de fórmulas científicas e a apresentação de informações contextuais.

## RF45 - Registrar humor diário

O sistema deve permitir que o usuário registre seu humor diariamente.

**Entrada:**

* escala de 1 a 5
* campo de notas

**Persistência:**

* histórico de humor

> Este requisito ensina a trabalhar com diferentes tipos de entrada e a relacionar informações de diferentes naturezas.

## RF46 - Exibir gráfico de balanço energético

O aplicativo deve exibir um gráfico relacionando calorias consumidas e calorias gastas.

**Tipo de gráfico:**

* gráfico de dispersão

**Dados:**

* calorias consumidas
* calorias gastas
* dias registrados

> Este requisito aborda visualizações bidimensionais e relações entre duas variáveis.

## RF47 - Configurar jejum intermitente

O sistema deve permitir que o usuário defina um período de jejum intermitente.

**Entrada:**

* horário de início
* horário de término

**Comportamento esperado:**

* exibir cronômetro regressivo
* atualizar a contagem a cada segundo

> Este requisito ensina a manipular temporizadores e contagens regressivas em tempo real.

## RF48 - Oferecer treino guiado de alta intensidade

O aplicativo deve oferecer um modo de treino guiado para exercícios de alta intensidade.

**Comportamento esperado:**

* cronômetro de trabalho
* cronômetro de descanso
* sons de aviso
* vibrações nas trocas de fase

**Possíveis tecnologias:**

* react-native-vibration
* módulo de som nativo

> Este requisito explora sons, vibração e temporizadores em React Native.

## RF49 - Registrar oxigenação no sangue

O sistema deve permitir que o usuário registre seu nível de oxigenação no sangue.

**Origem dos dados:**

* oxímetro compatível
* entrada manual

**Comportamento esperado:**

* armazenar o histórico
* exibir tendências

> Este requisito aborda a integração com dispositivos via Bluetooth e o tratamento de dados de saúde mais avançados.

## RF50 - Adicionar fotos às refeições

O aplicativo deve permitir que o usuário adicione fotos aos registros de refeições.

**Origem da imagem:**

* câmera do dispositivo

**Comportamento esperado:**

* associar a imagem à refeição
* armazenar a imagem localmente
* exibir a imagem no diário alimentar

> Este requisito ensina a trabalhar com câmera, armazenamento local e arquivos de mídia.

## RF51 - Comprimir imagens

O sistema deve comprimir as imagens capturadas antes de armazená-las ou enviá-las ao servidor.

**Objetivo:**

* reduzir espaço de armazenamento
* reduzir consumo de dados
* reduzir consumo de memória

**Possíveis tecnologias:**

* react-native-image-resizer

> Este requisito ensina técnicas de otimização de recursos de mídia em aplicativos móveis.

## RF52 - Exibir fotos das refeições em carrossel

O aplicativo deve permitir que o usuário visualize as fotos das refeições em formato de carrossel.

**Comportamento esperado:**

* exibir fotos no histórico
* permitir navegação por gestos de deslize

> Este requisito aborda a criação de componentes de carrossel e a gestão de índices de exibição.

## RF53 - Buscar registros por data

O sistema deve permitir que o usuário pesquise registros por uma data específica.

**Registros pesquisados:**

* atividades
* refeições

**Entrada:**

* data selecionada em calendário

**Possíveis tecnologias:**

* DateTimePickerAndroid

> Este requisito ensina a trabalhar com seletores de data e filtros baseados em datas.

## RF54 - Calcular tendência de passos

O aplicativo deve calcular a média de passos dos últimos 7 dias e compará-la com os 7 dias anteriores.

**Comportamento esperado:**

* calcular as duas médias
* comparar os valores
* exibir seta para cima ou para baixo conforme a tendência

> Este requisito aborda análise simples de tendências e indicadores visuais.

## RF55 - Desativar notificações temporariamente

O sistema deve permitir que o usuário suspenda temporariamente as notificações.

**Períodos disponíveis:**

* 1 hora
* 8 horas
* 24 horas

**Comportamento esperado:**

* manter os agendamentos futuros
* apenas suprimir temporariamente as notificações

> Este requisito ensina a gerenciar preferências temporárias sem remover configurações permanentes.

## RF56 - Exibir ajuda e tutorial

O aplicativo deve oferecer uma tela de ajuda e um tutorial interativo.

**Conteúdo:**

* perguntas frequentes
* tutorial das principais funcionalidades

**Comportamento esperado:**

* exibir o tutorial na primeira utilização

**Possíveis tecnologias:**

* AsyncStorage

> Este requisito aborda onboarding e gerenciamento do estado de primeira execução.

## RF57 - Cadastrar múltiplos perfis de saúde

O sistema deve permitir que o usuário cadastre múltiplos perfis de saúde.

**Comportamento esperado:**

* representar diferentes membros da família
* alternar entre perfis
* não exigir logout para a troca de perfil

**Possíveis tecnologias:**

* Context API

> Este requisito ensina a gerenciar múltiplos estados de usuário simultaneamente.

## RF58 - Sincronizar dados por perfil

O aplicativo deve sincronizar separadamente os dados de cada perfil de saúde.

**Comportamento esperado:**

* identificar os dados pelo perfil
* evitar mistura de informações entre perfis

> Este requisito aborda modelagem de dados com chave de perfil e filtragem no backend e frontend.

## RF59 - Anexar documentos médicos

O sistema deve permitir que o usuário anexe documentos médicos ao perfil.

**Tipos de arquivo:**

* PDF
* imagem

**Exemplos:**

* resultados de exames
* notas médicas

**Possíveis tecnologias:**

* react-native-document-picker

> Este requisito ensina a trabalhar com seleção e armazenamento de arquivos do sistema Android.

## RF60 - Exibir linha do tempo

O aplicativo deve exibir uma linha do tempo com os registros do usuário.

**Registros exibidos:**

* refeições
* atividades
* peso
* humor

**Ordenação:**

* ordem cronológica reversa

> Este requisito aborda a construção de feeds combinando dados provenientes de diferentes fontes.

## RF61 - Editar ou excluir registros

O sistema deve permitir que o usuário edite ou exclua registros cadastrados.

**Comportamento esperado:**

* manter a integridade dos dados
* atualizar as estatísticas após alterações
* atualizar a interface após exclusões

> Este requisito ensina a implementar operações CRUD completas.

## RF62 - Calcular ritmo médio de corrida

O aplicativo deve calcular o ritmo médio de corrida.

**Dados utilizados:**

* distância
* tempo

**Saída:**

* minutos por quilômetro

> Este requisito aborda métricas específicas de atividades e formatação de unidades.

## RF63 - Criar planos de treino semanais

O sistema deve permitir que o usuário crie planos semanais de treino.

**Entrada:**

* dias da semana
* tipo de exercício de cada dia

**Comportamento esperado:**

* notificar o usuário no início de cada dia planejado

> Este requisito ensina a estruturar dados de planejamento e utilizar notificações baseadas em calendário.

## RF64 - Alertar proximidade da meta de passos

O aplicativo deve alertar o usuário quando ele estiver próximo de atingir sua meta diária de passos.

**Comportamento esperado:**

* verificar a proximidade da meta
* exibir mensagem motivacional

> Este requisito aborda regras de verificação de metas e mensagens contextuais.

## RF65 - Compartilhar resumo diário com médico

O sistema deve permitir que o usuário compartilhe com seu médico um resumo das métricas do dia.

**Conteúdo:**

* principais métricas de saúde do dia

**Formas de compartilhamento:**

* e-mail
* mensagem

> Este requisito ensina a criar relatórios resumidos e utilizar a API de compartilhamento.

## RF66 - Operar em modo offline

O aplicativo deve permitir a utilização de dados previamente sincronizados mesmo sem conexão com a internet.

**Comportamento esperado:**

* permitir visualizar registros sincronizados
* armazenar novas entradas localmente
* manter as novas entradas em uma fila de sincronização

> Este requisito aborda estratégias offline-first e sincronização posterior de dados.

## RF67 - Limpar registros antigos

O sistema deve permitir a limpeza automática de registros com mais de um ano.

**Validação:**

* solicitar confirmação do usuário antes da exclusão

> Este requisito ensina a criar rotinas de manutenção e confirmações antes de operações destrutivas.

## RF68 - Definir limite de calorias por refeição

O aplicativo deve permitir que o usuário defina um limite máximo de calorias por refeição.

**Comportamento esperado:**

* comparar o valor consumido com o limite
* exibir aviso quando o limite for excedido

> Este requisito aborda validação de valores em tempo real e feedback imediato ao usuário.

## RF69 - Gerar QR Code do perfil

O sistema deve gerar um código QR único para o perfil do usuário.

**Comportamento esperado:**

* permitir que outro usuário escaneie o QR Code
* adicionar o usuário como amigo
* permitir comparação de progresso

**Possíveis tecnologias:**

* react-native-qrcode-svg
* câmera do dispositivo

> Este requisito ensina a geração e leitura de códigos QR.

## RF70 - Exibir lista de amigos

O aplicativo deve exibir uma lista dos amigos do usuário.

**Dados exibidos:**

* progresso semanal
* passos
* calorias

> Este requisito aborda a criação de listas contendo informações relacionadas a outros usuários.

## RF71 - Interagir com atividades de amigos

O sistema deve permitir interações com atividades públicas de amigos.

**Interações:**

* curtir
* comentar

> Este requisito ensina a implementar funcionalidades sociais com comentários e contagem de curtidas.

## RF72 - Estimar tempo para atingir meta de peso

O aplicativo deve estimar o tempo necessário para o usuário atingir sua meta de peso.

**Dados utilizados:**

* meta de peso
* déficit calórico diário atual

**Saída:**

* previsão em semanas

> Este requisito aborda projeções simples de dados futuros utilizando tendências atuais.

## RF73 - Personalizar cor do tema

O sistema deve permitir que o usuário personalize a cor principal do aplicativo.

**Entrada:**

* seleção em uma paleta de cores predefinidas

**Comportamento esperado:**

* aplicar a cor escolhida em toda a aplicação

> Este requisito ensina a implementar personalização de interface por meio de estilos dinâmicos.

## RF74 - Exibir resumo diário na tela inicial

O aplicativo deve exibir um resumo das principais informações do dia na tela inicial.

**Dados exibidos:**

* passos
* calorias
* água

**Comportamento esperado:**

* atualizar o resumo a cada novo registro

> Este requisito aborda agregação de dados e atualização eficiente de componentes em tempo real.

## RF75 - Registrar pressão arterial

O sistema deve permitir que o usuário registre manualmente sua pressão arterial.

**Entrada:**

* pressão sistólica
* pressão diastólica

**Exibição:**

* gráfico de linha
* histórico das medições

> Este requisito ensina a trabalhar com dados de saúde mais complexos e múltiplas séries em gráficos.

## RF76 - Registrar sintomas diários

O aplicativo deve permitir que o usuário registre sintomas apresentados durante o dia.

**Exemplos:**

* dor de cabeça
* fadiga

**Comportamento esperado:**

* associar sintomas a alimentos
* associar sintomas a atividades

> Este requisito aborda a criação de um diário de sintomas e a identificação manual de possíveis padrões.

## RF77 - Ativar modo de foco

O sistema deve oferecer um modo de foco para evitar distrações durante determinadas atividades.

**Situações:**

* exercícios
* meditação

**Comportamento esperado:**

* bloquear notificações enquanto o modo estiver ativo

> Este requisito ensina a controlar o fluxo de notificações com base no estado global da aplicação.

## RF78 - Calcular necessidade de hidratação

O aplicativo deve calcular a quantidade recomendada de água para o usuário.

**Dados utilizados:**

* peso do usuário
* atividade física realizada

**Saída:**

* quantidade ideal de água para o dia

> Este requisito aborda recomendações personalizadas baseadas em múltiplos fatores.

## RF79 - Criar lembrete semanal de pesagem

O sistema deve permitir que o usuário configure lembretes para se pesar semanalmente.

**Entrada:**

* dia da semana
* horário

**Comportamento esperado:**

* enviar notificação no horário configurado
* permitir registrar o peso ao acionar a notificação

> Este requisito ensina a criar lembretes recorrentes com ações associadas.

## RF80 - Exibir frequência cardíaca média da atividade

O aplicativo deve exibir a frequência cardíaca média durante uma atividade física.

**Origem dos dados:**

* monitor de frequência cardíaca
* entrada manual após a atividade

> Este requisito aborda a integração de sensores externos e a utilização de entrada manual como alternativa.

## RF81 - Gerar relatório mensal de progresso

O sistema deve gerar um relatório mensal com as principais métricas do usuário.

**Conteúdo:**

* métricas principais
* resumo textual
* pontos positivos
* áreas de melhoria

> Este requisito ensina a gerar textos dinamicamente com base em dados numéricos.

## RF82 - Adicionar fotos de antes e depois

O aplicativo deve permitir que o usuário adicione fotos para acompanhar sua transformação física.

**Persistência:**

* área segura do perfil

**Comportamento esperado:**

* armazenar fotos de antes
* armazenar fotos de depois
* permitir comparação visual

> Este requisito aborda a gestão de imagens sensíveis e a criação de um álbum pessoal.

## RF83 - Sincronizar dados periodicamente

O sistema deve sincronizar automaticamente os dados com o servidor.

**Periodicidade:**

* a cada 15 minutos

**Condição:**

* possuir conexão com a internet

**Possíveis tecnologias:**

* react-native-background-timer
* tarefas em segundo plano do Android

> Este requisito ensina a implementar sincronização periódica em segundo plano.

## RF84 - Exportar backup completo em JSON

O aplicativo deve permitir que o usuário exporte todos os seus dados de saúde.

**Formato:**

* JSON

**Dados incluídos:**

* configurações
* histórico
* dados de saúde

> Este requisito aborda a criação de backups completos e a possibilidade de restauração em outro dispositivo.

## RF85 - Exibir mensagem de boas-vindas

O sistema deve exibir uma mensagem personalizada de boas-vindas na tela inicial.

**Conteúdo:**

* nome do usuário
* dica de saúde do dia

**Origem da dica:**

* API pública de frases motivacionais

> Este requisito ensina a consumir APIs externas de conteúdo e exibir informações dinâmicas.

## RF86 - Login com e-mail e senha

O sistema deve permitir que o usuário faça login com seu e-mail e senha.

**Entrada:**
- endereço de email
- senha

**Validações:**
- formato de email

## RF87 - Definir perfil nutricional

O sistema deve permitir que o usuário defina e edite informações básicas do seu perfil nutricional.

**Dados do perfil nutricional:**
- objetivo nutricional
- perder peso
- manter peso
- ganhar peso
- restrições alimentares
- preferências alimentares

**Persistência:**
- servidor
- perfil do usuário

**Comportamento esperado:**
- permitir a edição das informações do perfil nutricional
- disponibilizar essas informações para a recomendação de receitas

> Este requisito permite armazenar informações básicas sobre os objetivos e preferências alimentares do usuário para auxiliar na recomendação de receitas.

## RF88 - Configurar privacidade das atividades

O sistema deve permitir que o usuário defina a visibilidade de suas atividades físicas.

**Opções de visibilidade:**
- pública para amigos
- privada

**Comportamento esperado:**
- permitir definir a visibilidade ao registrar ou editar uma atividade
- impedir que atividades privadas sejam exibidas para outros usuários
- permitir alterar a visibilidade posteriormente
- somente atividades públicas devem permitir curtidas e comentários de amigos

> Este requisito ensina a implementar regras de autorização e controle de acesso a dados compartilhados entre usuários.

## RF89 - Gerenciar amigos

O aplicativo deve permitir que o usuário gerencie sua lista de amigos.

**Ações disponíveis:**
- visualizar solicitações de amizade
- aceitar solicitações de amizade
- recusar solicitações de amizade
- remover amigos

**Comportamento esperado:**
- atualizar a lista de amigos após cada alteração
- impedir interações com atividades de usuários que não sejam amigos
- manter a relação de amizade sincronizada com o servidor

> Este requisito aborda o gerenciamento de relacionamentos entre usuários e a atualização de dados sociais no cliente e no servidor.

# Não Funcionais

## RNF1 - Tempo de inicialização

O aplicativo deve possuir tempo de inicialização inferior a 3 segundos em dispositivos Android com especificações mínimas.

**Limite:**

* menos de 3 segundos

**Possíveis estratégias:**

* lazy loading de telas
* redução do bundle JavaScript

> Este requisito é importante para aprender técnicas de otimização do carregamento da aplicação.

## RNF2 - Consumo de memória

O sistema deve consumir no máximo 50 MB de memória RAM durante o uso ativo.

**Limite:**

* 50 MB de RAM

**Comportamento esperado:**

* evitar vazamentos de memória
* liberar recursos não utilizados

> Este requisito aborda a gestão de memória em React Native, incluindo desmontagem correta de componentes e liberação de recursos pesados.

## RNF3 - Funcionamento offline

A aplicação deve funcionar em modo offline por até 24 horas.

**Comportamento esperado:**

* armazenar as ações realizadas localmente
* sincronizar os dados quando a conexão for restabelecida

**Limite:**

* até 24 horas sem conexão

> Este requisito ensina a projetar aplicações resilientes a falhas de rede utilizando armazenamento local e filas de sincronização.

## RNF4 - Controle de versão

O código-fonte do aplicativo deve ser mantido em um sistema de controle de versão.

**Possível tecnologia:**

* Git

**Boas práticas:**

* commits semânticos
* branch principal protegida

> Este requisito é fundamental para o aprendizado de trabalho colaborativo e gerenciamento de código em projetos reais.

## RNF5 - Padrão visual da interface

A interface do usuário deve seguir as diretrizes do Material Design para Android.

**Comportamento esperado:**

* manter consistência visual
* seguir os padrões de usabilidade da plataforma Android

> Este requisito ensina a importância de seguir guias de design para criar interfaces consistentes e intuitivas.

## RNF6 - Capacidade de registros

O sistema deve suportar até 1.000 registros de atividades por usuário sem perda significativa de desempenho.

**Capacidade:**

* 1.000 registros por usuário

**Operações consideradas:**

* listagem
* busca

**Possíveis estratégias:**

* paginação
* virtualização

> Este requisito aborda a otimização de consultas e a renderização eficiente de listas extensas.

## RNF7 - Taxa de falhas

A aplicação deve apresentar uma taxa de falhas inferior a 1% em testes de estresse.

**Limite:**

* menos de 1% de falhas

**Cenários de teste:**

* sincronização concorrente
* registros simultâneos
* múltiplas operações concorrentes

> Este requisito ensina a desenvolver código robusto e tratar exceções adequadamente para prevenir falhas.

## RNF8 - Tempo de resposta do servidor

O tempo de resposta das operações de leitura e escrita no servidor Node.js não deve exceder 2 segundos em condições normais de rede.

**Limite:**

* máximo de 2 segundos

**Operações:**

* leitura
* escrita

**Possíveis estratégias:**

* otimização de endpoints
* utilização de índices no banco de dados

> Este requisito aborda a otimização do backend para garantir uma experiência responsiva.

## RNF9 - Compatibilidade com Android

O aplicativo deve ser compatível com versões do Android a partir da API 24.

**Compatibilidade:**

* Android API 24 / Android 7.0
* versões posteriores até a versão mais recente

> Este requisito ensina a lidar com compatibilidade entre versões, permissões e recursos específicos de diferentes APIs do Android.

## RNF10 - Cobertura de testes

A base de código deve possuir cobertura mínima de testes unitários de 70% para funções relacionadas à lógica de negócio.

**Cobertura mínima:**

* 70%

**Escopo:**

* funções de lógica de negócio

**Possíveis tecnologias:**

* Jest
* React Native Testing Library

> Este requisito é essencial para aprender a escrever testes automatizados e aumentar a confiabilidade e a manutenibilidade do software.
