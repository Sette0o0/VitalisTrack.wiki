# Sprint 3 — Bloco 3.2

Implementação das 11 histórias de receitas, amizades, conquistas, configurações e ajuda. [Planejamento da Sprint 3](Sprint-3)

| Histórias | Entrega |
| --- | --- |
| US-026 a US-028 | Convites de receitas por código e link do app, válidos por sete dias e revogáveis. Recomendações usam o catálogo inicial e as receitas próprias com porções informadas. Nota de 1 a 5 com comentário opcional, persistida por perfil. |
| US-059 e US-060 | Badges de 10 mil passos em um dia e sete dias consecutivos registrando refeições. O servidor conserva uma concessão por perfil e marco. O app gera um PNG com o badge e a estatística para compartilhamento nativo. |
| US-061 | QR temporário, leitura pela câmera, entrada manual de código e confirmação antes de enviar a solicitação. A lista preserva aceite, recusa e remoção. |
| US-062 e US-063 | Totais dos últimos sete dias para amizades aceitas quando o perfil autoriza. As calorias incluem todas as atividades registradas. Curtidas e comentários ficam restritos às atividades visíveis para amigos. |
| US-067 | JSON versionado de metas, regras de lembretes e aparência. Prévia por perfil e confirmação antes de substituir os grupos do arquivo. Gravação local e fila de sincronização na mesma transação. |
| US-072 e US-073 | FAQ, tutorial na primeira utilização com opção de rever, e paleta verde, azul, roxa e âmbar para temas claro e escuro. |

## Decisões de uso

Gerar outro convite de receita revoga o código anterior. O destinatário escolhe o perfil ao abrir o convite. O catálogo usa estimativas por porção e omite receitas quando não consegue avaliar uma restrição informada.

O compartilhamento de progresso começa desligado. O app explica que o resumo inclui calorias de atividades privadas antes de o perfil ativar a opção. O resumo contém totais do período, com a janela exibida na lista de amizades.

A importação substitui os grupos presentes no JSON. Uma lista de lembretes vazia remove as regras desse perfil. O aparelho de destino mantém a escolha de ativação, suas permissões de notificação e seu estado de suspensão. A prévia permite revisar os horários e os dados de medicação antes de aplicar. A cor de destaque vale para toda a conta no aparelho. O modo claro ou escuro acompanha o perfil. O tamanho máximo do JSON, na exportação e na importação, é de 256 KiB.

## Validação

O PostgreSQL isolado de QA recebeu as seis migrações, incluindo a do bloco 3.2. A API compilada respondeu a `/health` e `/ready`. Os testes cobrem convite revogado ou expirado, avaliação única, recomendação por perfil e porção, consentimento, visibilidade, curtida idempotente, exclusão de comentário, conquistas permanentes e reversão integral da importação após falha da fila SQLite.

| Verificação | Resultado em 25/11/2026 |
| --- | --- |
| Tipagem, lint e build | Aprovados no workspace. |
| Suítes | 262 testes do app, 57 da API, 17 de contratos e 8 testes nativos Android aprovados. Cobertura de linhas de 88,83% no app e 90,13% na API. |
| Compatibilidade API 24 | O APK 3.1 abriu com a API migrada. A atualização preservou a sessão e o registro de 10.500 passos. O tutorial abriu na primeira utilização do recurso e pôde ser revisitado na Ajuda com fonte em 130%. |
| Amizades e conquistas API 24 | O APK gerou o QR de amizade, enviou uma solicitação pelo caminho de código manual e exibiu 9.570 passos semanais do perfil amigo que autorizou o acesso. O badge de passos abriu o seletor nativo de compartilhamento de arquivo. |
| Leitura de QR API 36 | A câmera simulada leu o QR de um perfil de teste. Após confirmação, a API registrou a amizade como pendente. |
| Convite de receita API 36 | Uma instalação limpa abriu o link, passou pelo login e exibiu a receita após confirmar o perfil destinatário. |
| Configurações em JSON | O APK gerou o arquivo no API 24. No API 36, o seletor abriu um JSON sintético, o app mostrou a prévia e a meta de 8.000 passos foi sincronizada após confirmação. O arquivo também carregou regras de lembrete, modo escuro e cor roxa. |
| APK Android | Pacote `com.vitalistrack.qa`, APIs mínima 24 e alvo 36, com quatro ABIs verificadas. SHA-256 `4b779d70d608c0168c693842ffc53b5c18226a50c2d25a57bba7e5a901716513`. |

O APK, as capturas e os relatórios estão em `artifacts/sprint32-20261125/` no checkout do app. O APK aponta para a API local de QA na porta 3025. Os ensaios usaram perfis e registros sintéticos.

O aceite integral ainda depende da matriz em aparelho físico, da navegação completa com TalkBack e da entrega ao aplicativo externo de compartilhamento. A regressão integrada está no bloco 3.3.
