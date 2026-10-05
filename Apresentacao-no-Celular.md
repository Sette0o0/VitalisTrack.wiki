# Apresentar o VitalisTrack pelo celular

A apresentação usa o **celular físico conectado por USB**. O scrcpy exibe a tela do Android em uma janela do computador; você faz os toques no próprio celular. O APK utilizado é o **VitalisTrack QA**, separado do aplicativo anterior.

## Começar do zero neste computador

O computador já tem Node 24, pnpm 11, Java 17, Android SDK, Docker e scrcpy preparados. Os comandos abaixo usam o banco de QA existente, porta 55432, e o mesmo pacote `com.vitalistrack.qa` instalado no celular ARM64. O banco e as contas existentes são reutilizados. O Docker deve estar iniciado.

**1. Terminal do servidor:**

```bash
bash /home/rafael/Documentos/github/VitalisTrack.wiki/iniciar-servidor-celular.sh
```

O [script do servidor](iniciar-servidor-celular.sh) inicia o PostgreSQL de QA, aguarda sua disponibilidade, instala as dependências, gera o cliente Prisma, aplica migrações existentes e inicia a API em `127.0.0.1:3012`. Se a API já estiver pronta, informa isso e encerra sem abrir outro processo. Quando iniciar a API, mantenha o terminal aberto.

Em outro terminal, confira:

```bash
curl --fail http://127.0.0.1:3012/ready
```

Só prossiga para os fluxos online quando retornar HTTP 200. A rota `/ready` também verifica o banco.

**2. Terminal do build, quando quiser gerar um APK atualizado:**

```bash
bash /home/rafael/Documentos/github/VitalisTrack.wiki/build-celular.sh
```

O [script do build](build-celular.sh) gera o projeto Android, compila um APK release ARM64 com o JavaScript incluído e imprime o caminho do arquivo e o comando de instalação. Use o comando `adb -d install -r ...` impresso ao final. O pacote de QA mantém a mesma identidade, e `-r` atualiza a instalação conservando seus dados. Os arquivos temporariamente ajustados para o pacote de QA são restaurados ao sair do script. A compilação pode levar vários minutos.

Se quiser apenas repetir a apresentação com a versão já testada, use o APK existente:

```bash
/var/android-sdk/platform-tools/adb -d install -r /home/rafael/Documentos/github/VitalisTrack/artifacts/android/vitalis-sprint1-qa-1.0.0-10fe589f-arm64.apk
```

O APK existente já está instalado; reinstalá-lo é opcional. Uma nova compilação gera uma nova versão por hash e não herda automaticamente as evidências de QA do APK anterior. Este fluxo usa a assinatura local de desenvolvimento existente para a demonstração.

**3. Conectar e espelhar:** desbloqueie o celular, conecte o USB e autorize a depuração, se solicitado.

```bash
/var/android-sdk/platform-tools/adb devices
bash /home/rafael/Documentos/github/VitalisTrack.wiki/espelhar-celular.sh
```

O aparelho deve aparecer como `device`. O script liga a porta 3011 do celular à porta 3012 do computador e abre o app de QA e o espelhamento. Essa ponte também permite que as fotos servidas pela API sejam carregadas. Mantenha o cabo e o servidor conectados durante os fluxos online; o APK release abre sem Metro. Refaça o espelhamento após reconectar o cabo para restabelecer a ponte.

Entre com a conta de demonstração que já usava ou cadastre uma conta no app. Use F11 para tela cheia e faça os toques no próprio celular. Compartilhe a janela **VitalisTrack - Celular** no projetor ou na reunião.

**4. Ao encerrar:** feche a janela de espelhamento e use Ctrl+C no terminal em que iniciou a API. O banco pode permanecer ligado para conservar o ambiente preparado.

## Erros comuns ao iniciar

- `unauthorized` no ADB: aceite a autorização de depuração no celular desbloqueado.
- `No such container` ao iniciar o banco: o contêiner de QA está ausente; restaure o ambiente de QA antes de iniciar a API.
- `EADDRINUSE` na porta 3012: há um processo nessa porta. Confira `curl --fail http://127.0.0.1:3012/ready`; se falhar, identifique o processo com `ss -ltnp 'sport = :3012'` e confira o terminal dele.
- Erro interno ou falha ao sincronizar: confira `/ready`, o terminal do servidor e execute novamente o script de espelhamento para recriar a ponte USB.
- Falha de assinatura ao instalar: conserve o app instalado e a chave local original; apagar o app apaga também seu cache e fila.

Os três scripts foram executados em 05/10/2026. Foi reproduzido `Permission denied` ao executar diretamente o script do servidor: os arquivos estavam sem permissão de execução. Essa permissão foi corrigida tanto na wiki quanto nas cópias em `VitalisTrack/scripts/`. Agora também é possível executar `./scripts/iniciar-servidor-celular.sh`, `./scripts/build-celular.sh` e `./scripts/espelhar-celular.sh` a partir da raiz do projeto.

O teste encontrou a API já em execução e confirmou `/ready` com HTTP 200; a inicialização de uma API parada não foi reexecutada neste teste. O build terminou com `BUILD SUCCESSFUL in 32s`, gerando `artifacts/android/vitalis-celular-qa-c5a7495f-arm64.apk`. A atualização por `adb -d install -r` terminou com `Success`, conservando os dados. Foram confirmados abertura do pacote de QA, ARM64, Android API mínima 24/target 36, ponte USB `tcp:3011 → tcp:3012` e janela **VitalisTrack - Celular** aberta. O teste valida esse fluxo de preparação; não substitui a matriz funcional completa da Sprint 1.

Referências: [build local do Expo](https://docs.expo.dev/guides/local-app-production/), [CLI Expo](https://docs.expo.dev/more/expo-cli/) e [Android Debug Bridge](https://developer.android.com/tools/adb).

## Como apresentar

1. Conectar o cabo USB e desbloquear o celular. Se o Android pedir autorização de depuração USB para este computador, confirmar no aparelho.
2. Abrir o espelhamento com o comando abaixo. A janela chama-se **VitalisTrack - Celular** e o aplicativo de QA é aberto no aparelho.
3. Usar o app normalmente no celular. Cada mudança de tela aparece no computador.
4. Com a janela em foco, usar **F11** para alternar tela cheia. **Alt + F** também alterna tela cheia. Para sair do espelhamento, fechar a janela.
5. Na apresentação presencial, exibir a tela do computador no projetor. Em uma reunião online, compartilhar a janela **VitalisTrack - Celular**.

```bash
bash /home/rafael/Documentos/github/VitalisTrack.wiki/espelhar-celular.sh
```

O [script](espelhar-celular.sh) seleciona o aparelho USB, ignorando emuladores. Ele depende da versão portátil oficial do scrcpy preparada neste computador. O modo escolhido espelha sem controle pelo mouse/teclado e sem encaminhar áudio; os controles da janela, como tela cheia, continuam disponíveis.

## Preparação para os fluxos do aplicativo

- Manter computador, celular e cabo conectados durante a demonstração. O APK de QA atual usa a API local pela ponte USB; a presença de Wi-Fi ou 4G no celular, sozinha, não substitui essa conexão com o servidor local.
- A API e o banco de QA precisam estar disponíveis para cadastro, login inicial e sincronização. O script confere `localhost:3012/ready`, que valida o acesso ao banco, e prepara a ponte da porta `3011` do celular para essa API.
- Se o script avisar que a API está indisponível, a imagem do celular ainda pode ser espelhada, mas os fluxos online do app precisam ser preparados antes da apresentação.
- Usar uma conta de demonstração e seguir o [roteiro da Sprint 1](Roteiro-Apresentacao-Sprint-1.md).
- Opcionalmente, ativar **Não perturbe** no próprio celular durante a apresentação para evitar interrupções; restaurar sua preferência depois.

## Se a tela não aparecer

- Desbloquear o celular e conferir o pedido de autorização USB.
- Confirmar que o cabo permite dados e está conectado.
- Se houver mais de um celular USB conectado, deixar somente o aparelho de apresentação conectado e executar novamente o script.
- Se a imagem aparecer, mas o app estiver offline, conferir a API de QA e executar novamente o script; o espelhamento e a conexão do app são componentes distintos.

## Banco de dados da apresentação

O PostgreSQL de QA usa o contêiner `vitalis-sprint1-fixes-20261004`, separado do banco principal, na porta local 55432. Ele está configurado para reiniciar com o Docker, salvo se for parado explicitamente. Para iniciar esse serviço caso esteja parado:

```bash
docker start vitalis-sprint1-fixes-20261004
```

Em 04/10, a API permaneceu no ar após a remoção do contêiner de QA, mas as chamadas que dependiam do banco retornavam erro interno. O serviço foi restaurado. O volume disponível continha apenas o esquema; a conta sintética do celular foi recuperada com o mesmo UUID a partir das evidências, seguida de novo login para reutilizar o cache e a fila dessa conta. A checagem de preparação passou de `/health` para `/ready`, incluindo o banco. O cache do celular não foi apagado e o aplicativo não foi reinstalado.

Preparado em 04/10/2026: scrcpy **4.1**, distribuição Linux x86_64 oficial, SHA-256 `ad56ae8bfeedf41e824945c11dbf55fcb092b3e615b9b486f48a50e30d389635` conferido. Espelhamento aberto no celular Android 14 conectado, com janela de 900 px de altura e ponte da API de QA verificada. Não há gravação de vídeo configurada.

Documentação oficial: [scrcpy](https://github.com/Genymobile/scrcpy), [distribuição Linux](https://github.com/Genymobile/scrcpy/blob/master/doc/linux.md) e [atalhos](https://github.com/Genymobile/scrcpy/blob/master/doc/shortcuts.md).
