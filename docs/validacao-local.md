# Validação da aplicação e implantação

A validação mais recente ocorreu em 11 de dezembro de 2026. A release ativa é `20261212T011301Z-69865` (identificador em UTC), publicada em `https://flordecacau.ddns.net`.

O CEP passou a ser opcional no pedido de entrega, com indicação no formulário. Quando preenchido, continua exigindo oito números, com ou sem hífen, e é formatado na mensagem. Quando ausente ou vazio, a linha do CEP é omitida. Rua/avenida, número, bairro, cidade e UF continuam obrigatórios.

A atualização aprovou 175 cenários E2E nos cinco perfis, sem falhas nem retries, em 14,2 minutos; 14 testes unitários, 6 contratos OAuth e 14 testes dos scripts de implantação também passaram. TypeScript/Svelte e builds de produção passaram no Docker local e no Raspberry. Foram conferidos envio sem CEP pelo navegador, ausência/vazio/espaços na requisição direta, formato inválido, preenchimento válido, preservação dos campos após erro e troca de modalidade, e mensagem sem `CEP:` ou `undefined` quando vazio. Após o reinício E2E, os cinco rascunhos continuaram presentes. O ambiente local também foi atualizado e ficou saudável.

Na versão publicada, os pedidos com CEP ausente, vazio e preenchido retornaram HTTP 303 com o endereço correto; CEP inválido e rua ausente retornaram HTTP 400. Os redirecionamentos para WhatsApp não foram seguidos e nenhuma conversa foi aberta. A comparação completa antes/depois confirmou os mesmos 18 produtos, 40 opções, 94 mídias, categorias e links antigos. Esta alteração não exigiu mudanças no schema.

## Validação de 24 de novembro de 2026

A validação de 24 de novembro de 2026 usou o snapshot `20261124T133533Z-14960`. Essa release foi publicada em `https://flordecacau.ddns.net`, com Node 24.22.3 em ARM64 e PostgreSQL 18.

| Verificação                                     | Resultado                                                               |
| ----------------------------------------------- | ----------------------------------------------------------------------- |
| TypeScript e Svelte                             | 0 erros e 0 avisos                                                      |
| Build de produção                               | Aprovado no Docker local e no Raspberry ARM64                           |
| Testes unitários                                | 13 aprovados                                                            |
| Contratos Google OAuth simulados                | 6 aprovados                                                             |
| E2E Chromium, Firefox, WebKit, Android e iPhone | 175 aprovados, zero falhas, sem retries                                 |
| Scripts de implantação                          | 10 testes aprovados                                                     |
| Persistência após reinício E2E                  | 5 rascunhos preservados                                                 |
| Ambiente local                                  | Atualizado, saudável e com os 12 produtos anteriores preservados        |
| Migração no Raspberry                           | 45 opções separadas em 45 produtos independentes                        |
| Integridade das imagens                         | 95 mídias preservadas; hashes SHA-256 dos 95 arquivos idênticos         |
| HTTPS público                                   | 45 páginas, 45 redirecionamentos antigos e respectivas fotos conferidos |
| Runtime de imagem ARM64                         | Sharp convertido para WebP em memória com sucesso                       |

Os 25 cenários novos cobrem cadastro de onze produtos em lote, inclusão de mais fotos, reordenação sem perder preços, descrição opcional, nomes provisórios, categorias e preços privados. Conferem também agrupamento pela UI, preservação de galerias e descrições ao salvar novamente, conversão de uma opção restante para produto simples, ocultação e exclusão com 404, rejeição de acessos não autorizados, falhas atômicas, envio duplicado e agrupamento concorrente com exclusão. A separação assistida é executada pelo próprio CLI contra o PostgreSQL E2E, incluindo plano somente leitura, contagem incorreta, fingerprint inválido ou desatualizado, snapshot privado e reagrupamento pela UI. Há conferência de 320 px com texto ampliado em 200%.

A primeira execução completa foi bloqueada por um falso positivo em um teste antigo: os dígitos do preço privado `8990` apareceram em um UUID de foto. O teste interrompido deixou um produto publicado e afetou quatro contagens de catálogo posteriores. A verificação passou a distinguir números de segmentos de IDs, conferir o valor privado nulo e o preço formatado; a limpeza do produto ocorre também em falhas. Os três cenários afetados passaram isoladamente e a execução completa seguinte aprovou os 175 E2E em 9,6 minutos. Nenhuma execução reprovada foi enviada ao servidor. Uma captura ampliada no iPhone também passou a usar escala CSS para respeitar o limite de pixels do WebKit.

Antes de separar o cadastro real, foram comparados todos os campos anteriores do produto, das 45 opções e das 95 mídias: a implantação e a migration aditiva `0002_product_batches_and_grouping` preservaram os dados. O CLI salvou plano, snapshot anterior e recibo em `shared/data-migrations`, fora das releases, com diretório privado e arquivos com permissão 600. O fingerprint foi conferido novamente dentro da transação de aplicação.

As 45 opções do produto “Buquê” agora são produtos simples “Opção 1” a “Opção 45”. IDs das variações, referências, preços, disponibilidade, visibilidade, categorias e imagens foram preservados. As descrições individuais ficaram vazias, conforme combinado; a descrição coletiva anterior permanece no snapshot. O agrupamento desses produtos reais ficou para o usuário testar pela interface.

Após a migração, cada página de produto e cada link antigo com `?opcao=` foram conferidos por HTTPS com validação normal de certificado. As fotos públicas retornaram os mesmos hashes dos arquivos originais. Busca por referência retornou o novo produto; `/admin` e o cadastro em lote sem sessão redirecionaram para login. Um pedido retornou HTTP 303 com referência e URL HTTPS corretas, sem seguir o link para WhatsApp ou enviar mensagens. Aplicação e banco ficaram saudáveis.

Capturas `lote-mobile.png`, `selecao-mobile.png`, `agrupar-mobile.png` e `grupo-texto-ampliado.png` estão no relatório E2E local. Os perfis mobile são emulados; o seletor nativo e o uso no aparelho físico continuam cobertos pelas conferências dos usuários. A rotina de backups permanece fora de escopo.

## Validações anteriores

A suíte completa foi executada novamente em 12 de novembro de 2026, pelo snapshot de implantação `20261112T173017Z-72445`. A mesma release foi publicada no Raspberry e conferida por SSH e HTTPS público. A aplicação usa Node 24.22.2 e PostgreSQL 18; o Raspberry executa as imagens nativas ARM64.

| Verificação                                             | Resultado                                                                                    |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| TypeScript e Svelte, incluindo scripts e testes         | 0 erros, 0 avisos                                                                            |
| Build de produção com adapter-node                      | Aprovado no Mac e no Raspberry ARM64                                                         |
| Testes unitários de domínio, autorização e CLI          | 13 aprovados                                                                                 |
| Contratos Google OAuth e ID token com provedor simulado | 6 aprovados                                                                                  |
| E2E Chromium, Firefox, WebKit, Android e iPhone         | 150 aprovados, sem retries                                                                   |
| Testes dos scripts de implantação, incluindo HTTPS      | 10 aprovados                                                                                 |
| Reinício da aplicação no ambiente E2E                   | 5 rascunhos criados pela interface preservados                                               |
| Limpeza do ambiente E2E                                 | Containers, rede e volumes descartáveis removidos                                            |
| Runtime Sharp no Raspberry                              | Conversão WebP executada em ARM64                                                            |
| Atualização no Raspberry                                | Seis produtos, seis variações e 49 mídias preservados; hashes dos dados anteriores idênticos |
| Aplicação e PostgreSQL no Raspberry                     | Saudáveis                                                                                    |

A execução completa usou `./deploy.sh update`, que chama `scripts/test-e2e.sh` sobre um snapshot imutável. Os 150 cenários Playwright concluíram em aproximadamente 8,6 minutos, além de build, preparação, testes unitários/integração e verificação após reinício. Os testes de implantação usam `python3 -m unittest discover -s tests/deploy -p 'test_*.py'`.

O relatório HTML está em `.e2e/artifacts/report/index.html`; screenshots em `.e2e/artifacts/results`; logs dos serviços em `.e2e/artifacts/services.log`; saída da execução em `.e2e/artifacts/execution.log`. Esses artefatos são locais e ignorados pelo Git. Os registros da primeira atualização, rollback e reinício do Raspberry estão em `.local/deploy-logs`.

Foram exercitados catálogo, busca por nome/referência e filtros, preços privados, 404, pedidos e cartões, endereço completo, aviso de horário, validação de entrada, autorização, CRUD de produtos e categorias, uploads reais com reenvio, ordenação e remoção, formatação da biografia, configurações e saída da sessão. Os testes também rejeitam erros JavaScript inesperados na página. A busca preserva texto digitado antes da hidratação.

O modo de preço por foto foi exercitado nos cinco perfis com onze imagens: preenchimento durante o upload, fila sequencial, preços e referências próprios, conversão de galeria preservando a referência original e edição/reordenação mantendo os IDs. Os cenários verificam o link direto e a mensagem da opção escolhida, busca pela referência exata, preço oculto, opção indisponível, exclusão com 404 e rejeição de vínculos de outra opção/produto sem salvar alterações parciais. Android e iPhone também conferem o editor em 320 px com texto ampliado em 200%. Screenshots `editor-preco-por-foto.png` e `opcoes-por-foto.png` registram a revisão visual.

A primeira execução encontrou uma limitação de `route.fetch` ao reproduzir uploads multipart no WebKit: os arquivos eram reenviados vazios pela interceptação. O teste passou a atrasar e encaminhar a requisição nativa, preservando os bytes das fotos. Safari, Android e iPhone passaram no cenário isolado e a execução completa seguinte aprovou os 135 cenários. A execução reprovada não foi enviada ao servidor.

Após o relato de falha de conexão em um lote de onze fotos no celular, a fila passou a ler e enviar uma foto por vez. Cada envio usa uma cópia independente em memória; os seletores nativos continuam associados aos arquivos que aguardam leitura, e novos lotes usam outro seletor sem limpar os anteriores. Falha de conexão ou timeout pausa a fila. Repetir reutiliza a cópia e retoma os demais uploads, preservando os preços; remover a foto que causou a pausa também libera a fila.

O novo cenário interrompe a terceira foto de um lote de onze, confere que as seguintes aguardam, adiciona outras duas, remove uma que estava na fila e repete a foto que falhou. As doze restantes são salvas como rascunho com suas imagens e preços associados. Esse teste passou nos cinco perfis, assim como o lote de onze sem interrupção. O seletor do sistema e o provedor de fotos de um Android físico ainda dependem da confirmação pelo usuário; a emulação não reproduz esse componente do aparelho. Os logs consultados não mostraram reinício/OOM da aplicação nem erros no Caddy, e não foi possível determinar o código de rede do navegador apenas pela mensagem “Falha de conexão”.

O usuário relatou nova falha de leitura em um Pixel 8 com Chrome, escolhendo fotos recentes aparentemente locais. A preparação foi separada do envio: um FileReader prepara arquivos antecipadamente, com até três tentativas e verificação do tamanho completo, limitando a 32 MB as cópias preparadas na fila. Prévias usam somente essas cópias, sem iniciar outra leitura do arquivo nativo. O envio continua sequencial. Quando a leitura permanece inválida, o item oferece “Selecionar foto novamente” em vez de repetir a requisição sobre o mesmo arquivo; a nova seleção preserva a posição e os campos da opção. A mesma alternativa está disponível após erro de upload.

O teste novo simula nove fotos, uma falha temporária nas duas primeiras tentativas e seis fontes que permanecem ilegíveis. As seis são selecionadas novamente no próprio item e as nove são salvas com seus preços originais e os IDs das três fotos já enviadas preservados. A rolagem até a primeira foto foi verificada no primeiro lote e ao acrescentar outro, respeitando movimento reduzido. Os cenários passaram nos cinco perfis. A leitura pelo seletor nativo do Pixel 8 continua dependendo da confirmação no aparelho; os testes injetam a falha no navegador. Capturas `fotos-reselecionar.png` registram a recuperação no desktop e no mobile.

Os avisos de formulários agora usam `svelte-sonner` 1.2.3 no topo da viewport. Foram conferidos criação e edição de produto com a página rolada, salvamentos repetidos, ausência de notificações duplicadas, fechamento manual, expiração em cinco segundos, texto de pelo menos 16 px, botão de fechar de 44 px, recuperação de validação e atualização das informações da loja. Erros do pedido também apareceram no topo com o diálogo aberto. Erros permanecem detalhados no formulário; confirmações inline somem após cinco segundos. Os placeholders de preço do produto e das opções por foto usam `0,00`. Capturas `toast-produto-salvo.png` registram a revisão visual no desktop e no celular.

Duas execuções anteriores foram bloqueadas: uma excedeu o tempo ao encerrar um contexto Chromium, e outra perdeu um clique no catálogo do Firefox durante rolagem animada. O primeiro cenário passou isoladamente. Os perfis E2E passaram a usar movimento reduzido para evitar mudança do alvo durante cliques automáticos; o mesmo cenário do Firefox e os toasts passaram isoladamente antes de a suíte completa aprovar os 150 cenários sem retries. A animação de produção continua seguindo a preferência do visitante. Nenhuma execução reprovada foi publicada. O placeholder havia sido publicado separadamente pela release `20261112T154641Z-69365`.

Todos os caminhos para WhatsApp foram conferidos em nova aba, preservando a aba original: pedido, cabeçalho, rodapé e links da biografia. A suíte cobre o link manual quando o navegador bloqueia a abertura automática, fechamento da aba temporária após erro e preservação dos campos para tentar novamente. As navegações ao WhatsApp são interceptadas; nenhuma mensagem real é enviada pelos testes.

O formulário de entrega coleta CEP, rua/avenida, número, bairro, cidade e UF, com complemento e ponto de referência opcionais. Foram conferidos formato do CEP, UF válida, “s/n”, preservação após erro/troca de modalidade e mensagem completa. Retirada não inclui endereço. A revisão visual mantém espaçamento compacto, rótulos alinhados à borda esquerda dos campos e chevrons com recuo à direita. Produtos indisponíveis continuam públicos apenas para visualização; solicitar diretamente retorna HTTP 409.

A prévia no Raspberry está em `https://flordecacau.ddns.net`, com certificado Let's Encrypt válido e redirecionamento HTTP para HTTPS. Saúde, páginas públicas e busca por `FC-LOJA-002` foram conferidas por HTTPS público com a validação normal de certificados. Uma solicitação gerou o redirecionamento 303 do SvelteKit, sem seguir o link ao WhatsApp; a mensagem contém a referência e o link HTTPS do produto. Uma origem estrangeira foi rejeitada com HTTP 403. O certificado emitido corresponde ao hostname e vence em 6 de fevereiro de 2027; o Caddy mantém a renovação automática. `/admin` sem sessão retorna 303 para `/entrar`.

A release ativa conferida no servidor é `20261112T173017Z-72445`, publicada após a aprovação dos 150 E2E. A anterior é `20261112T154641Z-69365`. Esta correção não alterou o schema. Foram comparados hashes completos antes/depois dos seis produtos, seis variações e 49 mídias, todos idênticos. O seed não sobrescreveu conteúdo. Saúde e catálogo retornaram 200 por HTTPS e `/admin` anônimo redirecionou para login. A migration aditiva `0001_photo_variants` já havia sido aplicada na release anterior.

Atualização, rollback e reinício anteriores foram conferidos em 8 de novembro. A configuração privada mantém permissão 600 e o PostgreSQL não publica porta no host. O Docker está habilitado no boot e os containers usam `restart: unless-stopped`; não foi necessário reiniciar fisicamente o Raspberry. Foundry VTT permanece na porta 30000. Depois de usar o modo por foto, uma recuperação deve escolher release que entenda esse modo, conforme [deploy/README.md](../deploy/README.md).

Os produtos da prévia usam fotos da própria loja e valores/disponibilidade fictícios, identificados na interface. As imagens ilustrativas da página inicial e as fixtures E2E continuam separadas. O ambiente local no Mac preserva seus 12 produtos.

Em 8 de novembro, Caddy/HTTPS e a origem pública foram configurados. O cliente OAuth preserva localhost e inclui o novo callback HTTPS. As duas contas administrativas estão também nos usuários de teste do Google; o início do login foi conferido até a seleção de conta, sem concluir autenticação em nome dos usuários. O painel permanece protegido. Os contratos OAuth usam contas e respostas fictícias; o consentimento e o retorno autenticado reais ainda exigem uma conferência pelos usuários. Perfis mobile são emulados. A configuração de backups permanece fora do escopo; os volumes estão identificados em [deploy/README.md](../deploy/README.md).

Os botões de WhatsApp usam agora os glyphs oficiais de 2026, obtidos no pacote público da Meta, sem alterações em desenho ou cores. O componente preserva os rótulos acessíveis, e os testes de nova aba passaram nos cinco perfis. Origem dos ativos em `static/brand/whatsapp-attribution.md`.

A revisão de leitura mobile usa textos principais de 18 px, controles de pelo menos 16 px e textos auxiliares de pelo menos 14 px. O link “Administração” passou de 8 para 18 px, com área de toque maior que 44 px. Foram conferidos rodapé, catálogo, pedido, login e painel em 390 px, reflow em 320 px com texto ampliado em 200% e paisagem nos perfis com toque. Os novos cenários passaram em Chromium, Firefox, WebKit, Android e iPhone; fontes usam rem e os campos se reorganizam sem rolagem horizontal. Referências em [tipografia-mobile.md](tipografia-mobile.md).

Após a publicação, o navegador confirmou na URL HTTPS, em viewport de 390 px: corpo e link “Administração” em 18 px, link com altura de aproximadamente 50,8 px e nenhuma rolagem horizontal. Captura local em `.e2e/artifacts/rodape-mobile-publicado.jpg`. O ambiente Docker local também foi reconstruído com a versão final.
