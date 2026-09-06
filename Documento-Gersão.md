# VitalisTrack

O VitalisTrack e um aplicativo mobile hibrido desenvolvido com React Native e Node.js, compilado exclusivamente para Android, que tem como proposito auxiliar os usuarios no gerenciamento integrado da sua saude e bem-estar. O aplicativo permite o rastreamento de atividades fisicas, o monitoramento de metricas corporais e a orientacao nutricional personalizada, oferecendo uma experiencia completa para quem deseja adotar um estilo de vida mais saudavel. A seguir, sao apresentados oitenta requisitos funcionais e dez requisitos nao funcionais que orientam o desenvolvimento deste projeto, cada um pensado para ensinar conceitos fundamentais do desenvolvimento de aplicativos hibridos, desde a manipulacao de estado ate a integracao com APIs e sensores do dispositivo.

O sistema deve permitir que o usuario crie uma conta utilizando endereco de email e senha, com confirmacao de senha e validacao de formato de email no lado do cliente. Este requisito e interessante para o aprendizado porque aborda a criacao de formularios validados em React Native, alem de introduzir conceitos de autenticacao basica e armazenamento de credenciais de forma segura.

O aplicativo deve oferecer a opcao de login com biometria, utilizando o sensor de impressao digital do dispositivo Android, por meio da biblioteca react-native-biometrics, que e software livre e tem sua documentacao disponivel no repositorio oficial do GitHub. Este requisito ensina como integrar sensores de seguranca do hardware ao aplicativo, explorando as permissoes e os fluxos de autenticacao nativos em um contexto hibrido.

Apos o login, o usuario deve ser redirecionado para uma tela inicial que exibe um resumo das suas metricas diarias, como passos, calorias consumidas e agua ingerida, buscando esses dados de um servidor Node.js via requisicoes HTTP. Este requisito e importante para aprender sobre comunicacao entre o cliente React Native e o backend, utilizando fetch ou axios para consumir uma API REST.

O aplicativo deve permitir que o usuario registre manualmente a quantidade de agua consumida ao longo do dia, com botoes de atalho para valores comuns como 200ml, 500ml e 1 litro, alem de um campo numerico para entrada personalizada. Este requisito aborda a manipulacao de entrada do usuario e a atualizacao do estado global da aplicacao, utilizando Context API ou Redux para refletir as mudancas em tempo real na interface.

O sistema deve calcular e exibir o progresso diario de consumo de agua com base em uma meta definida pelo usuario, mostrando uma barra de progresso visual que se atualiza dinamicamente a cada novo registro. Este requisito ensina a criar componentes de interface reativos e a aplicar logica de calculo de percentuais no frontend, alem de praticar a renderizacao condicional.

O aplicativo deve permitir que o usuario cadastre suas refeicoes diarias, informando o nome do alimento, a quantidade em gramas ou mililitros e o horario da refeicao, armazenando esses dados localmente com SQLite ou AsyncStorage para uso offline. Este requisito e util para aprender sobre persistencia de dados no dispositivo, utilizando bibliotecas como react-native-sqlite-storage, que e gratuita e possui documentacao ampla na comunidade.

O sistema deve sincronizar os dados de refeicoes cadastrados offline com o servidor Node.js sempre que houver conexao com a internet, utilizando um mecanismo de fila de sincronizacao para evitar perda de dados. Este requisito ensina conceitos de sincronizacao de dados em aplicativos moveis, lidando com estados de conectividade e estrategias de retry para requisicoes falhas.

O aplicativo deve fornecer uma calculadora de indice de massa corporal (IMC) que recebe peso e altura do usuario, calcula o IMC e classifica o resultado em categorias como baixo peso, normal, sobrepeso e obesidade, exibindo uma interpretacao simples. Este requisito aborda a implementacao de formulas matematicas e a criacao de telas modais para exibicao de resultados, sendo um otimo exercicio de logica de programacao.

O sistema deve permitir que o usuario defina metas pessoais de peso, passos diarios e calorias diarias, armazenando essas metas no perfil do usuario no servidor para consulta futura. Este requisito introduz o conceito de preferencias do usuario e a necessidade de enviar dados estruturados para o backend, praticando a serializacao de objetos em JSON.

O aplicativo deve exibir um grafico de linhas semanal que mostre a evolucao do peso do usuario, utilizando a biblioteca react-native-svg ou react-native-chart-kit, que sao software livre e disponiveis no NPM. Este requisito ensina a criar visualizacoes de dados interativas em React Native, manipulando dados historicos e escalas de eixos para representacao grafica.

O sistema deve notificar o usuario por meio de notificacoes push locais, utilizando a biblioteca react-native-push-notification, para lembra-lo de beber agua, registrar refeicoes ou realizar atividades fisicas em horarios pre-definidos. Este requisito e fundamental para aprender sobre o agendamento de tarefas e a utilizacao de notificacoes como ferramenta de engajamento do usuario, explorando as permissoes de sistema.

O aplicativo deve permitir que o usuario registre suas atividades fisicas, como caminhada, corrida ou ciclismo, informando a duracao e a distancia percorrida, calculando as calorias gastas com base no peso do usuario e no tipo de atividade. Este requisito envolve logica de calculo baseada em formulas metabolicas e a criacao de formularios dinamicos, sendo um bom exercicio de modelagem de dados.

O sistema deve integrar com o GPS do telefone para rastrear a rota e a distancia percorrida durante uma atividade ao ar livre, utilizando a biblioteca react-native-geolocation-service, que e gratuita e possui documentacao oficial. Este requisito explora a captura de dados de localizacao em tempo real, o gerenciamento de permissoes de localizacao e a atualizacao continua da interface durante a atividade.

O aplicativo deve exibir um mapa com a rota percorrida durante a atividade fisica, utilizando a API do MapLibre ou OpenStreetMap, que sao abertas e gratuitas, renderizando um polilinha sobre o mapa para visualizacao do trajeto. Este requisito ensina a integrar mapas de codigo aberto em React Native e a manipular coordenadas geograficas para desenhar rotas.

O sistema deve permitir que o usuario pause e retome o registro de uma atividade fisica, mantendo o tempo total e a distancia acumulada corretamente, sem perder os dados ja coletados. Este requisito aborda o gerenciamento de estado de temporizadores e a persistencia de dados durante ciclos de vida de componentes, um conceito avancado em aplicativos hibridos.

O aplicativo deve oferecer um historico completo de todas as atividades fisicas registradas, com data, tipo, duracao, distancia e calorias gastas, permitindo a ordenacao por data ou por tipo de atividade. Este requisito ensina a implementar filtros e ordenacoes em listas de dados, utilizando funcoes de array e renderizacao otimizada com FlatList.

O sistema deve calcular o total de calorias gastas e o total de passos acumulados na semana e no mes, exibindo esses resumos em uma tela de estatisticas com cards informativos. Este requisito envolve operacoes de agregacao de dados e a apresentacao de resumos numericos, praticando a manipulacao de conjuntos de dados maiores.

O aplicativo deve permitir que o usuario escaneie o codigo de barras de alimentos utilizando a camera do telefone, com a biblioteca react-native-vision-camera ou react-native-camera, que sao livres e possuem documentacao publica, para buscar informacoes nutricionais em uma API aberta como a Open Food Facts. Este requisito e um dos que envolvem sensores e ensina a capturar imagens, processar codigos de barras e realizar requisicoes a APIs externas de forma assincrona.

O sistema deve exibir as informacoes nutricionais do alimento escaneado, como calorias, proteinas, carboidratos e gorduras, permitindo que o usuario adicione esse alimento diretamente ao seu diario alimentar do dia. Este requisito ensina a integracao entre a captura de dados via camera e a atualizacao do estado da aplicacao, criando um fluxo continuo de entrada e saida de dados.

O aplicativo deve permitir que o usuario pesquise alimentos por nome em um banco de dados local ou remoto, exibindo uma lista de resultados com suas respectivas informacoes nutricionais para selecao rapida. Este requisito aborda a implementacao de barra de pesquisa com debounce, otimizando as requisicoes e melhorando a experiencia do usuario com busca assincrona.

O sistema deve registrar o consumo calorico diario com base nos alimentos adicionados, subtraindo esse valor da meta diaria definida pelo usuario e mostrando o saldo restante em tempo real. Este requisito e util para praticar a logica de atualizacao de estado baseada em multiplas entradas e a exibicao de informacoes financeiras analogas ao orcamento caloricos.

O aplicativo deve permitir que o usuario adicione receitas proprias, com nome, ingredientes, modo de preparo e informacoes nutricionais estimadas, armazenando-as em uma area pessoal no servidor. Este requisito ensina a criar formularios complexos com multiplos campos e a enviar dados estruturados para o backend, incluindo arrays de ingredientes.

O sistema deve permitir que o usuario compartilhe suas receitas com outros usuarios do aplicativo, por meio de um codigo de convite ou link, promovendo uma comunidade de troca de alimentacao saudavel. Este requisito aborda a geracao de links dinamicos e a logica de compartilhamento entre dispositivos, utilizando a API de compartilhamento nativa do React Native.

O aplicativo deve exibir uma lista de receitas recomendadas com base no perfil nutricional do usuario, como receitas com baixo teor de carboidratos para quem tem meta de reducao de peso. Este requisito ensina a implementar sistemas de recomendacao simples baseados em regras, utilizando filtros e ordenacao personalizada no frontend.

O sistema deve permitir que o usuario avalie as receitas que experimentou, atribuindo uma nota de 1 a 5 e deixando um comentario opcional, armazenando essas avaliacoes no servidor. Este requisito aborda a criacao de componentes de entrada de avaliacao estrelar e a gestao de dados relacionados entre usuarios e receitas.

O aplicativo deve oferecer um modo escuro que se ativa automaticamente com base nas configuracoes de tema do sistema Android, utilizando o hook useColorScheme do React Native. Este requisito ensina a adaptar a interface ao tema do sistema, praticando o uso de contextos de tema e estilizacao condicional.

O sistema deve permitir que o usuario exporte seus dados de saude, incluindo peso, atividades e refeicoes, em formato CSV, para download local ou envio por email. Este requisito envolve a geracao de arquivos no dispositivo e a utilizacao de bibliotecas como react-native-csv, que e gratuita, para serializar dados tabulares.

O aplicativo deve implementar um sistema de autenticacao com token JWT, onde o servidor Node.js emite um token no login e o cliente o envia em todas as requisicoes protegidas. Este requisito e fundamental para aprender sobre seguranca em APIs, armazenamento seguro de tokens e gerenciamento de sessoes em aplicativos moveis.

O sistema deve renovar automaticamente o token JWT antes da expiracao, utilizando um refresh token armazenado de forma segura, para evitar que o usuario seja desconectado abruptamente. Este requisito ensina a implementar fluxos de autenticacao avancados, lidando com requisicoes concorrentes e a logica de refresh silenciosa.

O aplicativo deve permitir que o usuario visualize seu perfil com foto, nome, data de nascimento, peso atual e altura, com opcao de editar todos os campos, exceto o email. Este requisito aborda a criacao de telas de perfil com formularios editaveis e a validacao de dados do lado do cliente antes do envio.

O sistema deve calcular a idade do usuario a partir da data de nascimento e exibir essa informacao no perfil, atualizando-a automaticamente quando a data atual mudar. Este requisito ensina a trabalhar com objetos de data em JavaScript e a realizar calculos de diferenca entre datas no frontend.

O aplicativo deve oferecer um painel de controle que mostre o progresso diario, semanal e mensal do usuario em relacao as suas metas, utilizando indicadores visuais como aneis de progresso. Este requisito incentiva a criacao de componentes de visualizacao personalizados, explorando a biblioteca react-native-svg para desenhar formas circulares.

O sistema deve registrar a frequencia cardiaca do usuario se houver um dispositivo vestivel pareado, mas como alternativa, deve permitir a entrada manual da frequencia cardiaca em repouso. Este requisito ensina a lidar com dados de sensores externos via bluetooth, utilizando a biblioteca react-native-ble-plx, que e livre, e tambem a oferecer fallbacks para entrada manual.

O aplicativo deve enviar lembretes diarios para o usuario realizar exercicios de respiracao profunda, com um cronometro visual guiado de 3 minutos, para auxiliar no gerenciamento do estresse. Este requisito aborda a criacao de animacoes simples com a API Animated do React Native para guiar o usuario em uma atividade de bem-estar.

O sistema deve calcular a qualidade do sono do usuario com base nas horas de sono registradas manualmente, comparando com a recomendacao de 8 horas e exibindo uma mensagem incentivadora ou alerta. Este requisito ensina a criar metricas de saude simples e a fornecer feedback textual personalizado com base em dados numericos.

O aplicativo deve permitir que o usuario defina lembretes para horarios de medicacao, com nome do medicamento, dosagem e frequencia, utilizando notificacoes locais para alertar no horario programado. Este requisito explora o agendamento de notificacoes recorrentes e a gestao de uma lista de tarefas de saude, um conceito importante em aplicativos de cuidado pessoal.

O sistema deve exibir um relatorio semanal em PDF com todas as metricas registradas, utilizando a biblioteca react-native-html-to-pdf, que e gratuita, para gerar o documento a partir de um template HTML. Este requisito ensina a gerar documentos complexos no dispositivo e a compartilhar arquivos gerados via intent do Android.

O aplicativo deve permitir que o usuario compare seus dados atuais com dados de semanas anteriores, exibindo um grafico de barras lado a lado para visualizacao da evolucao. Este requisito aborda a comparacao de conjuntos de dados e a criacao de graficos comparativos, uma habilidade util para aplicativos analiticos.

O sistema deve implementar um sistema de conquistas ou badges que desbloqueia quando o usuario atinge marcos, como 10.000 passos em um dia ou 7 dias consecutivos de registro de refeicoes. Este requisito ensina a implementar gamificacao basica, utilizando regras de negocio para desbloquear conquistas e atualizar a interface em tempo real.

O aplicativo deve permitir que o usuario compartilhe suas conquistas em redes sociais, gerando uma imagem com o badge e a estatistica, utilizando a biblioteca react-native-view-shot para capturar a tela. Este requisito aborda a captura de componentes visuais como imagens e a integracao com o sistema de compartilhamento nativo.

O sistema deve sincronizar os dados do usuario entre multiplos dispositivos usando o mesmo login, garantindo que as alteracoes feitas em um dispositivo sejam refletidas no outro apos a sincronizacao. Este requisito ensina a gerenciar conflitos de dados e a implementar estrategias de sincronizacao cliente-servidor.

O aplicativo deve oferecer uma tela de configuracoes onde o usuario pode alterar a unidade de medida entre metrico e imperial, alterando a exibicao de peso, altura e distancia em todas as telas. Este requisito aborda a aplicacao de configuracoes globais no aplicativo, utilizando um contexto para propagar as mudancas.

O sistema deve permitir que o usuario exporte e importe todas as configuracoes do aplicativo, incluindo metas e lembretes, para um arquivo JSON, facilitando a migracao entre dispositivos. Este requisito ensina a serializar e desserializar objetos complexos, alem de lidar com a leitura e escrita de arquivos no sistema Android.

O aplicativo deve calcular o gasto calorico basal do usuario com base na equacao de Harris-Benedict, utilizando peso, altura, idade e genero, e exibir esse valor como referencia na tela de metas. Este requisito envolve a implementacao de formulas cientificas e a exibicao de informacoes contextuais para auxiliar o usuario.

O sistema deve permitir que o usuario registre seu humor diariamente, com uma escala de 1 a 5 e um campo de notas, armazenando esse historico para correlacao com atividades fisicas e alimentacao. Este requisito ensina a criar campos de entrada nao numericos e a pensar em correlacoes entre dados de diferentes naturezas.

O aplicativo deve exibir um grafico de dispersao que relacione as calorias consumidas com as calorias gastas ao longo dos dias, para que o usuario visualize o balanco energetico. Este requisito aborda a criacao de graficos bidimensionais e a interpretacao de relacoes entre duas variaveis, um conceito avancado de visualizacao.

O sistema deve permitir que o usuario defina um periodo de jejum intermitente, com horario de inicio e fim, e exibir um cronometro regressivo para o termino do jejum. Este requisito ensina a manipular temporizadores e a exibir contagens regressivas em tempo real, com atualizacao a cada segundo.

O aplicativo deve oferecer um modo de treino guiado para exercicios de alta intensidade, com cronometros de trabalho e descanso, utilizando sons e vibracoes para sinalizar as trocas de fase. Este requisito explora a utilizacao de vibracao e sons no React Native, com a biblioteca react-native-vibration e o modulo de som nativo.

O sistema deve registrar o nivel de oxigenacao no sangue se o usuario tiver um oximetro compativel, ou permitir entrada manual desse dado, e exibir um historico de tendencias. Este requisito aborda a integracao com dispositivos medicos via Bluetooth e a exibicao de dados de saude mais avancados.

O aplicativo deve permitir que o usuario adicione fotos as suas refeicoes, utilizando a camera do telefone, e associa-las ao registro do alimento no diario alimentar. Este requisito utiliza a camera como sensor e ensina a salvar imagens no armazenamento local e exibi-las em uma lista, gerenciando arquivos de midia.

O sistema deve comprimir as imagens capturadas para economizar espaco de armazenamento, utilizando a biblioteca react-native-image-resizer, que e livre, antes de salva-las no dispositivo ou envia-las ao servidor. Este requisito ensina a otimizar recursos de midia em aplicativos moveis, reduzindo o consumo de memoria e dados.

O aplicativo deve permitir que o usuario visualize as fotos das refeicoes em um carrossel na tela de historico, com navegacao por gestos de deslize. Este requisito aborda a criacao de componentes de carrossel personalizados e a gestao de indices de exibicao, utilizando a API de gestos do React Native.

O sistema deve oferecer uma funcionalidade de busca por data no historico de atividades e refeicoes, permitindo que o usuario selecione um dia especifico no calendario para visualizar os registros daquele dia. Este requisito ensina a integrar um seletor de data nativo, utilizando o componente DateTimePickerAndroid, e a filtrar dados com base em datas.

O aplicativo deve calcular a media de passos dos ultimos 7 dias e comparar com a media dos 7 dias anteriores, exibindo uma seta para cima ou para baixo indicando a tendencia. Este requisito aborda a analise de tendencias simples e a exibicao de indicadores visuais de melhora ou piora.

O sistema deve permitir que o usuario desative temporariamente as notificacoes por um periodo de 1, 8 ou 24 horas, sem perder os agendamentos futuros. Este requisito ensina a gerenciar preferencias temporarias de notificacao e a implementar logica de supressao sem remover os lembretes permanentes.

O aplicativo deve fornecer uma tela de ajuda com perguntas frequentes e um tutorial interativo que guia o usuario pelas principais funcionalidades na primeira utilizacao. Este requisito aborda a criacao de onboarding e a gestao de estado de primeira execucao, utilizando AsyncStorage para armazenar a flag de ja visualizado.

O sistema deve permitir que o usuario cadastre multiplos perfis de saude para diferentes membros da familia, alternando entre eles sem necessidade de logout e login. Este requisito ensina a gerenciar multiplos estados de usuario simultaneamente e a implementar navegacao por perfis com Context API.

O aplicativo deve sincronizar os dados de cada perfil separadamente no servidor, garantindo que as informacoes de um perfil nao se misturem com os dados de outro perfil. Este requisito aborda a estrutura de dados com chave de perfil e a logica de filtragem no backend e no frontend.

O sistema deve permitir que o usuario anexe arquivos de notas medicas, como resultados de exames, em formato PDF ou imagem, ao seu perfil para consulta futura. Este requisito ensina a lidar com a selecao de arquivos do sistema Android, utilizando a biblioteca react-native-document-picker, que e gratuita.

O aplicativo deve exibir uma linha do tempo que organize todos os registros do usuario, como refeicoes, atividades, peso e humor, em ordem cronologica reversa. Este requisito aborda a construcao de feeds de dados combinados de diferentes fontes, utilizando a ordenacao por timestamp.

O sistema deve permitir que o usuario edite ou exclua qualquer registro ja cadastrado, mantendo a integridade dos dados e atualizando as estatisticas automaticamente. Este requisito ensina a implementar operacoes CRUD completas no frontend e a refletir alteracoes no estado global.

O aplicativo deve calcular o ritmo medio de corrida com base na distancia e tempo de uma atividade, exibindo o valor em minutos por quilometro. Este requisito aborda a criacao de metricas especificas por tipo de atividade e a formatacao de unidades de medida.

O sistema deve permitir que o usuario crie planos de treino semanais, com dias especificos para cada tipo de exercicio, e notifica-lo no inicio de cada dia planejado. Este requisito ensina a estruturar dados de planejamento e a disparar notificacoes baseadas em calendario.

O aplicativo deve exibir um alerta quando o usuario estiver proximo de atingir sua meta diaria de passos, incentivando-o a completar a meta. Este requisito aborda a logica de verificacao de proximidade e a exibicao de mensagens motivacionais contextuais.

O sistema deve permitir que o usuario compartilhe um resumo do seu dia de saude com seu medico, gerando um relatorio rapido com as principais metricas do dia. Este requisito ensina a criar relatorios resumidos e a compartilha-los via email ou mensagem, utilizando a API de compartilhamento.

O aplicativo deve ter um modo offline que permite a visualizacao de todos os registros ja sincronizados, mesmo sem conexao com a internet, e armazena novas entradas em fila. Este requisito aborda o desenvolvimento de aplicativos com suporte a offline-first, utilizando bancos de dados locais e estrategias de sincronizacao.

O sistema deve limpar automaticamente registros com mais de um ano de idade, apos confirmacao do usuario, para evitar acumulo excessivo de dados no dispositivo. Este requisito ensina a implementar rotinas de manutencao de dados e a solicitar confirmacoes antes de operacoes destrutivas.

O aplicativo deve permitir que o usuario defina um limite maximo de calorias por refeicao e exiba um aviso quando esse limite for excedido. Este requisito aborda a validacao de entrada em tempo real e a exibicao de feedback imediato ao usuario.

O sistema deve gerar um codigo QR unico para o perfil do usuario, que pode ser escaneado por outro usuario para adiciona-lo como amigo e comparar progressos. Este requisito ensina a gerar codigos QR com a biblioteca react-native-qrcode-svg, que e livre, e a ler QR codes com a camera.

O aplicativo deve exibir uma lista de amigos com seus respectivos progressos semanais, como passos e calorias, para incentivar a competicao saudavel. Este requisito aborda a exibicao de dados de outros usuarios e a criacao de componentes de lista com informacoes externas.

O sistema deve permitir que o usuario curta ou comente as atividades publicas de seus amigos, criando uma rede social interna dentro do aplicativo. Este requisito ensina a construir funcionalidades de interacao social, com criacao de comentarios e atualizacao de contagem de curtidas.

O aplicativo deve calcular a estimativa de tempo necessario para atingir a meta de peso com base no deficit calorico diario atual, exibindo uma previsao em semanas. Este requisito aborda a projecao de dados futuros com base em tendencias atuais, utilizando algebra simples.

O sistema deve permitir que o usuario personalize a cor do tema principal do aplicativo, escolhendo entre uma paleta de cores pre-definidas. Este requisito ensina a implementar personalizacao de interface, utilizando contextos para aplicar estilos dinamicos em toda a aplicacao.

O aplicativo deve exibir um resumo do dia em formato de cartao na tela inicial, com as principais informacoes como passos, calorias e agua, atualizadas a cada novo registro. Este requisito aborda a agregacao de dados em tempo real e a atualizacao eficiente de componentes com base em mudancas de estado.

O sistema deve registrar a pressao arterial do usuario, caso ele informe manualmente, e exibir um grafico de linha para acompanhamento da pressao sistolica e diastolica. Este requisito ensina a trabalhar com dados de saude mais complexos e a exibir multiplas series em um mesmo grafico.

O aplicativo deve permitir que o usuario registre sintomas diarios, como dor de cabeca ou fadiga, e os associe a determinados alimentos ou atividades para identificar padroes. Este requisito aborda a criacao de um diario de sintomas e a correlacao manual de dados para autoconsciencia.

O sistema deve oferecer um modo de foco que bloqueia notificacoes durante exercicios ou periodos de meditacao, para evitar distracoes. Este requisito ensina a controlar o fluxo de notificacoes com base no estado do usuario, utilizando variaveis de controle globais.

O aplicativo deve calcular a hidratacao necessaria com base no peso do usuario e na atividade fisica realizada, recomendando a quantidade ideal de agua para o dia. Este requisito aborda a personalizacao de recomendacoes com base em multiplos fatores, aplicando formulas de hidratacao.

O sistema deve permitir que o usuario defina lembretes para pesar-se semanalmente, em um dia e horario especificos, e registrar o peso automaticamente quando a notificacao for acionada. Este requisito ensina a criar lembretes recorrentes com acoes diretas ao serem acionados.

O aplicativo deve exibir a frequencia cardiaca media durante uma atividade fisica, se o usuario tiver um monitor, ou permitir entrada manual apos o termino do exercicio. Este requisito aborda a integracao de dados de sensores externos e a entrada manual como fallback.

O sistema deve gerar um relatorio de progresso mensal que inclui todas as metricas principais, com um resumo textual que destaca os pontos positivos e areas de melhoria. Este requisito ensina a criar textos gerados dinamicamente com base em dados numericos, utilizando condicionais para construir narrativas.

O aplicativo deve permitir que o usuario adicione fotos de antes e depois para acompanhar sua transformacao fisica, armazenando-as em uma area segura do perfil. Este requisito aborda a gestao de imagens sensiveis e a criacao de um album pessoal com comparacao visual.

O sistema deve sincronizar automaticamente os dados do aplicativo com um servidor Node.js a cada 15 minutos, quando houver conexao, para garantir a seguranca dos dados. Este requisito ensina a implementar sincronizacao periodica em background, utilizando a API de tarefas em segundo plano do Android com a biblioteca react-native-background-timer.

O aplicativo deve permitir que o usuario exporte todos os seus dados de saude para um arquivo JSON completo, incluindo configuracoes e historico, para backup pessoal. Este requisito aborda a criacao de backups completos e a restauracao de dados em caso de troca de dispositivo.

O sistema deve exibir uma mensagem de boas-vindas personalizada com o nome do usuario e uma dica de saude do dia, buscada de uma API publica de frases motivacionais. Este requisito ensina a consumir APIs externas de conteudo e a exibir informacoes dinamicas na tela inicial.

Agora, seguem os requisitos nao funcionais.

O aplicativo deve ter um tempo de inicializacao inferior a 3 segundos em dispositivos Android com especificacoes minimas, garantindo uma experiencia fluida desde o primeiro contato. Este requisito e importante para ensinar a otimizacao de carregamento, incluindo lazy loading de telas e reducao do bundle JavaScript.

O sistema deve consumir no maximo 50 megabytes de memoria RAM em uso ativo, evitando vazamentos de memoria que possam degradar o desempenho em dispositivos com recursos limitados. Este requisito aborda a gestao de memoria em React Native, incluindo a correta desmontagem de componentes e a liberacao de recursos pesados como imagens.

A aplicacao deve funcionar perfeitamente em modo offline por ate 24 horas, armazenando todas as acoes do usuario localmente e sincronizando quando a conexao for restabelecida. Este requisito ensina a projetar aplicativos resilientees a falhas de rede, utilizando bancos de dados locais e filas de sincronizacao.

O codigo fonte do aplicativo deve ser mantido em um sistema de controle de versao, como Git, com commits semanticos e uma branch principal protegida, seguindo boas praticas de engenharia de software. Este requisito e fundamental para o aprendizado de trabalho colaborativo e gestao de codigo em projetos reais.

A interface do usuario deve seguir as diretrizes do Material Design para Android, garantindo consistencia visual e usabilidade de acordo com os padroes da plataforma. Este requisito ensina a importancia de aderir a guias de design para criar aplicativos nativos aparentes e intuitivos.

O sistema deve ser capaz de suportar ate 1000 registros de atividades por usuario sem perda significativa de desempenho nas operacoes de listagem e busca. Este requisito aborda a otimizacao de consultas e a renderizacao eficiente de listas longas, utilizando tecnicas como paginacao e virtualizacao.

A aplicacao deve ter uma taxa de falhas inferior a 1% em testes de estresse, simulando multiplas operacoes concorrentes como sincronizacao e registro simultaneo de dados. Este requisito ensina a escrever codigo robusto e a tratar excecoes adequadamente, prevenindo crashes em condicoes adversas.

O tempo de resposta para qualquer operacao de leitura ou escrita no servidor Node.js nao deve exceder 2 segundos em condicoes normais de rede, garantindo uma experiencia responsiva. Este requisito aborda a otimizacao de endpoints e a utilizacao de indices de banco de dados para acelerar consultas.

O aplicativo deve ser compativel com as versoes do Android a partir da API 23 (Android 6.0) ate a versao mais recente, garantindo ampla cobertura de dispositivos no mercado. Este requisito ensina a lidar com compatibilidade de versoes, permissoes e recursos especificos de cada API.

A base de codigo deve ter uma cobertura de testes unitarios de pelo menos 70% para as funcoes de logica de negocio, utilizando frameworks como Jest e React Native Testing Library. Este requisito e essencial para aprender a escrever testes automatizados, garantindo a confiabilidade e a manutencao do software a longo prazo.