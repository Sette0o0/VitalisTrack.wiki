# Apresentar o VitalisTrack pelo celular

A apresentação usa o **celular físico conectado por USB**. O scrcpy exibe a tela do Android em uma janela do computador; você faz os toques no próprio celular. O APK utilizado é o **VitalisTrack QA**, separado do aplicativo anterior.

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
