<!-- #
# GUIA RÁPIDO PARA AGENTES DE IA E DESENVOLVEDORES:
#
# 1. VERIFICAÇÃO DE VERSÃO EM PRODUÇÃO:
#    - Antes de registrar novas notas, sempre verifique a versão atual em package.json e confira se a última versão listada já foi liberada/lançada para produção.
#    - NUNCA adicione novidades ou alterações a uma versão já publicada!
#
# 2. PRÓXIMA RELEASE (SEMPRE UMA VERSÃO ACIMA):
#    - Se a última versão já foi liberada, crie um novo bloco ACIMA com a próxima versão.
#    - PERGUNTE AO USUÁRIO se deve manter a sequência de build menor (patch, ex.: 0.9.2 -> 0.9.3)
#      ou se o escopo da entrega deve subir para uma release maior (minor/major, ex.: 0.9.x -> 0.10.x ou 1.0.0).
#
# 3. ESTRUTURA DO BLOCO DE VERSÃO:
#    ## [X.Y.Z] - DD de Mês de AAAA
#    "Frase de Destaque da Versão entre Aspas"
#
#    ### O que há de novo
#    - **[FB-XXXX] Título Curto da Novidade:** Descrição em linguagem simples e amigável para leigos (sem jargões técnicos). O prefixo `[FB-XXXX]` é obrigatório quando o item vier de um chamado/ticket e opcional em entregas internas.
#
#    ### Melhorias e Correções
#    - **[FB-XXXX] Título Curto do Ajuste:** Descrição objetiva do benefício ou da correção.
-->

## [0.11.6] - 18 de Dezembro de 2026

"Build de Melhoria e Correção"

### Melhorias e Correções

- **Agendamento em Bloco Livre na Agenda:** A busca de horários livres agora considera apenas vagas realmente disponíveis, evitando que agendamentos já ocupados ou cancelados apareçam por engano e causem erro de permissão ao salvar. Ao criar um agendamento avulso, você também pode marcar a opção para já criá-lo como bloco de Agenda Livre.
- **Imagens Coladas na Intranet DeMaria:** Ao clicar numa imagem que veio do Editor de Textos, ela agora abre no visualizador de imagens do próprio SAO, com zoom e a opção de copiar. Antes o clique não fazia nada dentro do SAO.
- **Mini Editor de Textos:** O campo de texto agora tem fundo e borda com contraste mais confortável, e o negrito e o código inline se destacam melhor do texto comum, nos temas claro e escuro. Também passou a mostrar o texto de ajuda quando está vazio.

## [0.11.5] - 15 de Dezembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **Aviso de Reportes Parecidos:** Ao descrever um erro ou uma ideia em **Reportar erro ou solicitar melhoria**, o SAO agora avisa se alguém já relatou algo parecido, mostrando o andamento e, quando já foi resolvido, a versão em que isso aconteceu. Assim você evita abrir um relato repetido e já sabe o que esperar.

### Melhorias e Correções

- **[FB-0062] Aviso de Mensagem Encaminhada no ComuChat!:** Mensagens encaminhadas agora exibem o aviso "Encaminhada" para quem as recebe, e o aviso permanece ao reabrir a conversa. Mensagens encaminhadas antes desta versão não têm o aviso.
- **[FB-0130] Resposta a Imagens no ComuChat!:** Ao responder uma mensagem que só tem imagem, a citação agora mostra "Imagem" (ou "Arquivo", para outros anexos) em vez de ficar vazia.
- **[FB-0129] Acompanhamento com Anexo na Intranet DeMaria:** Ao enviar um acompanhamento com anexo e confirmar o aviso do SAC, a Intranet não volta mais para a tela de login: o envio é feito uma única vez, com o anexo. O botão **Cancelar** desses avisos agora também cancela de verdade a ação.

## [0.11.4] - 02 de Dezembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **Iniciar como "Aparecer Offline" com o Windows:** Em **Configurações → Geral**, você agora pode escolher que o SAO inicie como **Aparecer Offline** sempre que abrir junto com o Windows. Seu status permanece invisível até você trocá-lo manualmente no menu do perfil, sem afetar o status normal quando você abre o aplicativo por conta própria.

### Melhorias e Correções

- **Abertura Mais Rápida e Estável da Agenda:** Corrigido um problema que podia deixar a Agenda travada na tela "Carregando agendas..." quando várias pessoas abriam ou atualizavam o módulo ao mesmo tempo. Agora o carregamento das suas agendas acontece de forma imediata e sem filas de espera.
- **[FB-0128] Gravação de Vídeo Mais Nítida:** Os vídeos gravados no módulo de Captura de Tela agora saem com mais nitidez, e textos pequenos, como menus e legendas, ficam bem mais fáceis de ler. Ao enviar a gravação pelo ComuChat!, o vídeo também mantém a resolução original (até Full HD) em vez de ser reduzido, e o arquivo continua leve.

## [0.11.3] - 25 de Novembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **[FB-0126] [FB-0127] Checklist Completo e Listas em Colunas nos Formulários:** Nas perguntas de múltipla seleção do módulo Formulários, agora você pode escolher o formato Checklist completo para exibir todas as opções no documento final — marcadas com ☑ e não marcadas com ☐. Tanto o checklist quanto a lista com marcadores podem ser distribuídos automaticamente em 1, 2 ou 3 colunas sem bordas, evitando documentos extensos, e a tela de preenchimento ganhou atalhos para marcar todos ou limpar a seleção.

### Melhorias e Correções

- **[FB-0125] Login e Janelas Funcionam em Telas Pequenas:** Em notebooks e monitores pequenos, o botão "Entrar" da tela de login ficava escondido e não havia como rolar a tela. Agora o login e a tela de primeiro acesso se ajustam à altura da janela e rolam quando necessário. Revisamos também outras janelas do SAO (como edição de senhas, cofres, imagens, áudio, tabelas e avatar), que agora também rolam em vez de cortar o conteúdo.

- **[FB-0125-2] Login com o Visual Padrão do SAO:** Os botões da tela de login e da tela de primeiro acesso ("Entrar", "Enviar Código", "Voltar ao Login" e outros) agora seguem o mesmo estilo dos demais botões do SAO, com a mesma altura. Os avisos de erro e de sucesso ganharam um ícone e ficam mais fáceis de ler nos temas claro e escuro.

## [0.11.2] - 24 de Novembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **[FB-0121] Use o SAO Sem Conexão com a Empresa:** Se o SAO abrir sem VPN ou rede da empresa e você tiver usado o SAO conectado neste computador nos últimos 7 dias, a tela de erro de conexão agora oferece **Continuar sem conexão**. Nesse modo ficam disponíveis Captura de Tela, Editor de Texto, SenhaDB, Licença Temporária, Controle de Scripts SQL (pasta local e banco local), Mini Editor, Formatar Telefone, as preferências do sistema e os downloads, e o botão **Tentar reconectar**, no topo da tela, devolve todos os recursos assim que a conexão voltar. Se a conexão cair com o SAO aberto, ele passa sozinho para o modo offline e volta ao normal quando a rede retornar.

### Melhorias e Correções

- **[FB-0124] Textos Sempre Legíveis entre Modo Claro e Modo Escuro:** Textos escritos ou colados em agendamentos, comentários, mensagens do ComuChat! e no Editor de Texto agora se ajustam automaticamente ao alternar entre o modo claro e o modo escuro. Assim, informações registradas em um tema nunca ficam invisíveis ou difíceis de ler no outro.
- **[FB-0076] Sinalização de Voz e Transmissão de Tela no ComuChat!:** Agora você identifica rapidamente quando há colegas em chamada de voz ou transmitindo a tela diretamente no ícone da comunidade, na lista de membros à direita e nas conversas diretas. Quando alguém compartilha a tela, o aviso **Ao Vivo** aparece em destaque para facilitar o acompanhamento.

## [0.11.1] - 23 de Novembro de 2026

"Build de Melhoria e Correção"

### Melhorias e Correções

- **Emojis Iguais em Todo o ComuChat:** Os emojis de reação rápida (👍 e ❤️) que aparecem ao passar o mouse sobre uma mensagem ou ao clicar com o botão direito, e os indicadores de status da lista de membros, agora têm o mesmo visual dos demais emojis do chat. O mesmo padrão foi aplicado aos rótulos e avisos com emoji em Central de Reportes, Configurações, Gerar Tópicos e ao sininho de notificações. Nas listas de seleção (que só aceitam texto), o emoji foi retirado das opções, e o texto continua igual.

## [0.11.0] - 23 de Novembro de 2026

"Nova arquitetura de comunicação e melhorias na experiência do SAO"

### O que há de novo

- **[FB-0053-3] Conexão Mais Segura e Sessão Protegida no SAO:** O acesso ao SAO, o ComuChat! e os Scripts SQL passaram a se comunicar por uma camada central protegida, com renovação automática da sua sessão e aviso imediato quando for necessário entrar novamente ou atualizar o aplicativo. Agora também é possível encerrar todas as sessões abertas em outros computadores nas configurações da sua conta, e o envio ou download de anexos grandes no ComuChat! ficou mais estável em conexões mais lentas.

### Melhorias e Correções

- **[FB-0103] Colegas Separados por Status nas Conversas Diretas do ComuChat!:** Na lista de conversas diretas do ComuChat!, os colegas agora são agrupados em **Disponível**, **Ocupado**, **Ausente** e **Offline** em seções recolhíveis, mantendo as conversas recentes no topo de cada grupo. Quando você recebe uma mensagem não lida — mesmo de alguém que esteja offline ou invisível —, a conversa sobe para o topo em **Não lidas** e volta para o grupo correspondente assim que você a visualiza.
- **[FB-0106] Aviso Visual ao Iniciar Downloads:** Ao começar um download em qualquer tela do SAO, um balão informativo aparece logo abaixo do botão de Downloads na barra superior indicando o arquivo e permitindo abrir a lista de acompanhamento com um clique.
- **[FB-0119] Lembrete de WhatsApp com 1 Hora de Carência:** Quando você cria um agendamento, reativa um cancelado ou muda a data ou o telefone dentro da janela de aviso, o lembrete automático para o cliente agora só é enviado 1 hora depois. Assim você tem tempo de corrigir ou excluir um agendamento feito por engano antes de a mensagem chegar ao cliente. Agendamentos cancelados continuam sem enviar aviso.

## [0.10.1] - 19 de Novembro de 2026

"Build de Melhoria e Correção"

### Melhorias e Correções

- **Emojis do ComuChat! no Mesmo Estilo em Todo Lugar:** As reações, as sugestões de emoji ao digitar `:` e os emojis dentro das mensagens agora usam o mesmo desenho do seletor de emojis, em vez do desenho que muda conforme o seu computador.

## [0.10.0] - 18 de Novembro de 2026

"Captura de Imagens, Gravação de Vídeo e muito mais no SAO"

### O que há de novo

- **Módulo Captura de Tela, Editor de Anotações e Histórico Pesquisável:** O novo módulo **Captura de Tela** permite capturar regiões, janelas ou a tela inteira (`PrintScreen`), copiar texto da tela, capturar cores e fixar imagens no topo, além de contar com editor completo (textos com múltiplas linhas, balões de diálogo, passos numerados com ponteira reposicionável, setas, tarja e desfoque com edição livre de cores, bordas e tamanhos), histórico das últimas 30 capturas com busca pelo texto visível na imagem, atalhos globais personalizáveis e um tutorial guiado rápido.
- **Envio Direto de Capturas para ComuChat! e Reportes:** Ao capturar uma região da tela ou concluir uma edição, você pode enviar a imagem diretamente para qualquer colega, canal ou comunidade do ComuChat! (com legenda opcional) ou abrir um novo reporte já com a imagem anexada.
- **Gravação de Vídeo da Tela, Anotações ao Vivo, Recorte e GIF Animado:** Grave vídeos de até 5 minutos de uma área, janela ou tela inteira (`Ctrl + Shift + R`), ligando e desligando o microfone, o som do computador, a câmera flutuante e o destaque visual do mouse e dos cliques. Durante a gravação, abra a paleta de desenho (`Ctrl + Shift + D`) para fazer setas, círculos, retângulos ou traços livres com sumiço automático (3 segundos) ou fixos e volte ao mouse normal com `Esc`. Você também pode gravar GIFs animados de até 30 segundos, com a opção de mostrar o ponteiro do mouse e os cliques. Ao parar a gravação do GIF, a tela é liberada na hora e um aviso acompanha o processamento até o GIF ficar pronto. Os vídeos são salvos em WebM, formato aberto e fácil de compartilhar. Você ainda pode aparar o início e o fim de qualquer gravação direto pelo histórico, exportar em formato universal compatível com qualquer aparelho ou enviar direto para o ComuChat! e Reportes.
- **Marca d'Água DeMaria em Imagens, Vídeos e GIFs:** Ative e posicione a marca d'água da DeMaria nas capturas de tela, vídeos e GIFs gravados, escolhendo entre os quatro cantos (tamanho discreto) ou o centro (grande e suave para manter o texto legível). Você pode definir um padrão nas preferências da Captura de Tela ou ligar, desligar e mudar a posição na hora pela barra rápida e no editor completo, sem perder a imagem original no histórico. O menu da marca d'água abre sempre dentro da área visível, mesmo com a seleção perto da borda do monitor.

### Melhorias e Correções

- **[FB-0093] Envio Instantâneo de Mensagens no ComuChat!:** Ao apertar `Enter`, a mensagem agora aparece na conversa na mesma hora e o campo de texto fica livre imediatamente para você continuar digitando a próxima, sem atraso e sem apagar o que você começou a escrever.
- **Download de Vídeos em Formato Original ou WebM:** Ao baixar vídeos anexados na **Central de Reportes**, você agora pode escolher entre salvar no formato original (como MP4 ou MKV) ou converter automaticamente para **WebM** antes de salvar.
- **Gravações de Chamadas do ComuChat! Mais Leves e Compatíveis:** Os vídeos de chamadas gravados no ComuChat! e anexos de vídeo enviados no sistema passam a ser otimizados automaticamente, ocupando menos espaço e abrindo rapidamente em qualquer computador ou celular.
- **[FB-0091] Agendas Canceladas na Pesquisa CTRL + K:** Na pesquisa, agendamentos cancelados agora aparecem com destaque (título riscado e selo vermelho "Cancelado"), como na Agenda. Ao clicar em um deles, você é levado até a data na Agenda em vez de abrir a tela de edição. Para voltar a editar, reative o agendamento.
- **[FB-0080] Cor da Agenda Livre ao Cancelar:** Ao cancelar um agendamento e gerar o bloco de Agenda Livre, ele agora nasce com a mesma cor do agendamento cancelado. Se preferir outra, a tela de cancelamento tem um seletor de cor para você escolher antes de confirmar.
- **[FB-0112] Estabilidade ao Abrir o Editor de Textos:** Corrigido um erro que podia exibir uma tela de falha ao abrir o Editor de Textos, garantindo que suas abas carreguem normalmente e prontas para uso.
- **[FB-0104] Copiar Link da Página nas Telas Externas:** Removida a opção nativa de compartilhamento do navegador que gerava um endereço interno incorreto e adicionada a opção **Copiar link da página** ao clicar com o botão direito nas telas da Intranet, SAC e demais páginas externas.

## [0.9.6] - 13 de Novembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **[FB-0017] [FB-0017-02] Execução na Bandeja e Indicador de Alertas:** Ao clicar no botão de fechar (`X`), o SAO permanece ativo junto ao relógio do Windows exibindo uma sinalização de alertas não lidos no ícone da bandeja e a contagem na barra de tarefas. Você pode restaurar a janela com um clique no ícone, ajustar a inicialização automática com o Windows em **Configurações → Geral** ou encerrar o aplicativo pelo menu da bandeja e pelo menu do perfil.
- **[FB-0017-03] Notificações Nativas do Windows:** Quando o SAO estiver minimizado ou na bandeja do sistema, os alertas do ComuChat, Agenda, WhatsApp Corporativo, Downloads e Reportes aparecem na Central de Ações do Windows com som único e clique direto para o destino do aviso. Você pode personalizar esses alertas e as regras de WhatsApp e Downloads em **Configurações → Notificações**.

## [0.9.5] - 13 de Novembro de 2026

"Build de Melhoria e Correção"

### Melhorias e Correções

- **[FB-0053-3] Chaves de Segurança Renovadas:** Trocamos nos bastidores as chaves usadas pelo envio de e-mails de recuperação de senha e pelas chamadas de voz do ComuChat. Você não precisa fazer nada além de atualizar o SAO quando o aviso aparecer: e-mails, chamadas e compartilhamento de tela continuam funcionando como sempre.

## [0.9.4] - 12 de Novembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **[FB-0083] Recursos Configuráveis por Agenda e Painel de BI Isolado:** As **Configurações da Agenda** ganharam a nova aba **Recursos**, onde é possível ativar ou desativar em cada agenda (pessoal, de setor ou personalizada) o **Painel de BI de Cancelamentos**, os **Campos de Implantação** e a **Fila de Espera**, mantendo apenas a agenda de **Implantações** com esses recursos ligados por padrão. O **Painel Analítico de Cancelamentos & BI** agora exibe apenas os dados da agenda aberta no momento e permite escolher onde salvar a planilha de exportação no seu computador.

# Melhorias e Correções

- **[FB-0088] Card de Atualização Mais Limpo e Organizado:** Corrigido um problema em que as notas de lançamento apareciam por completo e sem formatação dentro do aviso de nova versão, deformando o quadro na aba **Sobre & Ajuda** das **Configurações** e no alerta na tela. Agora o aviso mostra um resumo curto do que mudou, com a opção de expandir a lista organizada de novidades quando você quiser conferir os detalhes antes de atualizar.
- **[FB-0085] Senha sem Data de Expiração:** Agora você consegue desligar o "Expira?" ao criar ou editar uma senha (antes a opção piscava e voltava marcada), e a lista do cofre mostra na hora a nova expiração depois de salvar. Se o "Expira?" ficar ligado sem uma data escolhida, o SAO avisa antes de salvar.
- - - **[FB-0053] [FB-0053-2] Login Salvo do SAC, Intranet, PABX Web e WhatsApp Corporativo:** Depois que você clica em **Salvar Login**, o SAO passa a preencher seu usuário e senha sozinho ao abrir esses acessos, inclusive depois de fechar e reabrir o SAO. As senhas salvas agora ficam guardadas de forma protegida, e não mais legíveis no seu computador.
      **[FB-0053-4] Abas Web Mais Seguras:** O SAC, a Intranet, o PABX Web e o WhatsApp Corporativo continuam funcionando como sempre. Os outros sites que você abrir por links dentro deles passam a ficar isolados do SAO, sem acesso às funções internas do aplicativo, e os links continuam abrindo normalmente.

# [0.9.3] - 12 de Novembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **Agendamento em Sequência Repaginado:** A tela agora tem uma área só para as sessões encontradas, em cartões com dia da semana, data, horário e responsável, para você ver todas de uma vez sem ficar rolando uma lista pequena. A busca e os dados do agendamento ficam em uma coluna ao lado, e os responsáveis viraram um filtro compacto com as mesmas siglas coloridas da Agenda.
- **Copiar Datas para o Cliente:** No agendamento em sequência, o botão "Copiar datas" copia a lista das sessões, com dia da semana, data e horário, pronta para colar na conversa do WhatsApp com o cliente.
- **Trocar o Horário de uma Sessão:** No agendamento em sequência, cada sessão tem um botão de relógio que mostra as vagas livres daquele dia, com o responsável de cada uma. Escolha outro horário e a sessão é ajustada ali mesmo, sem precisar criar tudo e corrigir depois na agenda.
- **Pular um Dia que o Cliente Não Pode:** O X em cada sessão retira aquele dia da sequência e acrescenta uma nova sessão no fim, mantendo a quantidade combinada. As outras sessões ficam como estão, e você pode desfazer logo em seguida se clicar sem querer.
- **Nova Pesquisa de Mensagens no ComuChat!:** A busca (`Ctrl + F`) ganhou um painel lateral completo que mostra a foto e o nome de quem enviou cada mensagem, a data e o horário exatos, os anexos e a palavra buscada destacada em amarelo, mantendo os resultados abertos ao lado da conversa enquanto você pula de uma mensagem para outra. Agora você também pode pesquisar em toda a comunidade de uma vez e filtrar rapidamente por pessoa, canal, período ou tipo de conteúdo (links, arquivos, imagens, vídeos, áudios e mensagens fixadas).
- **Aviso de Nova Versão Instalada:** Toda vez que uma atualização do SAO for aplicada, um aviso verde-água no canto da tela avisa que a versão foi instalada com sucesso e convida você a ver as novidades com um clique, ficando visível até você fechar ou conferir.

### Melhorias e Correções

- **Marcação `@todos` no ComuChat!:** Corrigido um detalhe ao marcar `@todos` nas conversas da comunidade, que antes ficava com duas arrobas (`@@todos`). Agora a marcação aparece certinho como `@todos`, tanto nas novas mensagens quanto nas que já tinham sido enviadas.
- **Horário Preferencial no Agendamento em Sequência:** Corrigido um problema em que a busca sugeria o primeiro horário do dia (por exemplo, 09:00) em vez do horário preferencial que você informou, mesmo com ele livre na agenda. Isso acontecia principalmente nas segundas-feiras e depois de dias sem vaga. Agora o SAO procura o horário preferencial em cada dia da sequência. Quando o dia não tem esse horário livre, ele mantém o dia, sugere o horário livre mais próximo e marca a sessão como "Fora do horário preferencial", para você conferir antes de confirmar.
- **Autocompletar de Emojis no ComuChat!:** Ao digitar palavras-chave iniciadas por dois pontos (como `:ok`), você pode navegar pelas sugestões com as setas do teclado e apertar `Enter` ou `Tab` para colocar o emoji escolhido no campo de texto, enviando a mensagem apenas quando apertar `Enter` novamente.
- **Notificações do ComuChat! que Sumiam Sozinhas:** Corrigido um problema em que o aviso de mensagem nova (no sininho, no ícone e no atalho) piscava e desaparecia sem você ter visto a mensagem. Isso acontecia quando a aba do ComuChat! ficava aberta em segundo plano na conversa de quem escreveu. Agora a mensagem só é marcada como lida quando a conversa está de fato na sua tela.
- **Aviso de Mensagem Nova ao Reler a Conversa:** Se você estiver rolando para cima para reler mensagens antigas e chegar uma nova na mesma conversa, o SAO agora avisa normalmente. Antes ela era dada como lida mesmo sem aparecer na sua tela. O aviso some assim que você volta ao fim da conversa.
- **Permissões e Privilégios nas Agendas de Setor:** Corrigido um problema em que administradores, gerentes e usuários seniores não conseguiam criar ou gerenciar agendamentos nas agendas de setor. Nas **Configurações da Agenda**, agora é possível ajustar normalmente os privilégios individuais de cada colaborador e salvar preferências visuais sem mensagens de erro indevidas.
- **Rolagem na Janela de Trocar Horário:** Corrigido um problema em que a rolagem do mouse não funcionava na lista de vagas livres do dia, ao trocar o horário de uma sessão no agendamento em sequência. A barrinha de rolagem aparecia, mas a lista não se movia. Agora a rolagem funciona normalmente com o mouse ou o toque.

## [0.9.2] - 11 de Novembro de 2026

"Build de Melhoria e Correção"

### O que há de novo

- **Barra de Acesso Rápido na Lateral:** Agora você pode fixar os módulos que mais usa na barra lateral esquerda (pela estrela nos cartões da tela inicial, pelo menu direito das abas ou na nova aba **Favoritos** das Configurações) e reordená-los como preferir arrastando com o mouse. Clique no ícone para abrir ou voltar direto à aba já aberta sem duplicar, feche rapidamente com o botão do meio do mouse ou clique com o botão direito para desacoplar em outra janela — com indicadores visuais de uso e salvamento automático na sua conta.
- **Botão de Tema Claro e Escuro no Topo:** O botão para alternar entre o modo claro e o modo escuro (ícone de Sol e Lua) agora fica sempre à mão no cabeçalho superior, ao lado da busca (`Ctrl + K`), substituindo a antiga aba Aparência nas Configurações.
- **Edição Avançada de Tabelas no Editor de Texto:** Agora você pode ajustar livremente a altura das linhas e a largura das colunas arrastando as bordas com o mouse ou informando medidas exatas. Também é possível mesclar ou dividir células, distribuir linhas e colunas igualmente, escolher o alinhamento vertical e personalizar cores e estilos das bordas pela barra de tabela, pelo menu de contexto ou pela janela de propriedades.

### Melhorias e Correções

- **Novo Visual nas Chamadas de Voz:** O palco das chamadas de voz do ComuChat foi redesenhado para ficar mais limpo e elegante, exibindo ondas animadas ao lado do nome de quem está falando e o tempo de duração ao vivo no cabeçalho. Também corrigimos o recorte no contorno verde de destaque dos participantes ao falar.
- **Visualização de Mídias nas Solicitações:** Imagens, vídeos e áudios anexados às solicitações agora são exibidos diretamente no SAO, sem precisar baixar o arquivo. As imagens podem ser ampliadas com um clique, com zoom e arraste para ver os detalhes.
- **Anexos Mais Leves:** Imagens coladas com `Ctrl + V` ou anexadas ao abrir uma solicitação agora são otimizadas automaticamente, ocupando bem menos espaço sem perder a nitidez.
- **Fonte Padrão do Editor de Texto**: O Editor de Texto agora utiliza a fonte Calibri como padrão ao digitar e ao exportar documentos, mantendo as demais opções disponíveis na barra de ferramentas.
- **Solicitações do Discord agora no SAO:** Todas as solicitações abertas no antigo fórum do Discord foram trazidas para a Central de Reportes, com a data original, os prints e vídeos e o histórico da conversa. Você encontra as suas em "Meus Reportes" e pode acompanhar e conversar sobre elas direto pelo SAO.
- **Solicitações sem Duplicidade:** Corrigido um problema que, com vários SAOs abertos ao mesmo tempo, podia registrar a mesma solicitação mais de uma vez. Agora cada solicitação é enviada uma única vez, inclusive ao usar o botão "Reenviar".
- **Botões e Interruptores Padronizados:** Os interruptores de liga/desliga das Configurações e da Agenda agora têm o mesmo tamanho e a mesma aparência em todo o SAO: preenchidos com a cor do módulo quando ligados e apenas contornados quando desligados, fáceis de distinguir em qualquer tema, e também podem ser acionados pelo teclado. Os botões passaram a seguir um padrão único de altura, de acordo com o lugar onde aparecem.
- **Visual Mais Consistente e Legível:** Os botões principais, como Salvar, Novo e Entrar, agora aparecem na cor do módulo em que você está, tanto no tema claro quanto no escuro. As cores foram ajustadas para garantir uma leitura confortável em qualquer tema (os textos brancos sobre o verde-água da Agenda, por exemplo, agora ficam bem legíveis), e o tema escuro ganhou tons de grafite mais uniformes em menus e listas. Os módulos Gerar Tópicos, Gestão Organizacional e Senhas ganharam cores novas (esmeralda, ameixa e ouro), para que os botões de salvar não se confundam mais com o vermelho dos botões de exclusão.
- **Dicas da Agenda Visíveis no Tema Claro:** O nome e o tipo de cada agenda, exibidos ao passar o mouse sobre a barra lateral, ficavam invisíveis no tema claro e agora aparecem com boa leitura, assim como os rótulos "Detalhes" e "Responsáveis" dos eventos.

## [0.9.1] - 09 de Novembro de 2026

"Build de Melhoria e Correção"

### Melhorias e Correções

- **Painel de Abertura de Solicitações:** Corrigido um pequeno bug que impedia a abertura de solicitação através do painel.
- **Sincronização Painel de Aberutra de SOlicitações:** Otimizada a comunicação entre o Painel de Abertura de Solicitações e o Notion (utilizado para gestão das solicitações).
- **Adicionado mensageria de resposta às Solicitações:** Criado um campo para exibição das avaliações das solicitações diretamente no SAO com apoio de notificação e mensageria.

## [0.9.0] - 09 de Novembro de 2026

"Um passo mais próximo da versão de lançamento 1.0.0"

### O que há de novo

- **Atalho Rápido (Ctrl + K)**: Pressione `Ctrl + K` em qualquer tela para abrir uma busca unificada e encontrar ferramentas, conversas do _ComuChat!_, compromissos da Agenda e mais em um instante.
- **Tutorial Guiado**: Adicionei um tutorial guiado para ajudar você a se familiarizar com o sistema e seus módulos.
- **Notas de Release**: Adicionado esse painel que você lê! Todas as novidades e atualizações serão publicadas aqui.
- **Painel para abertura de solicitação**: Agora o SAO conta com um painel interno para abertura de solicitação de melhoria (feat) e correção (bug). Basta clicar no botão no cabeçalho superior e preencher o formulário. As solicitação são organizadas por prioriedade e viabilidade e permitem adição de vários de tipos de mídia para exemplificação.

### Melhorias e Correções

- **Chamadas de Video Salvas no ComuChat!**: Aperfeiçoei as chamadas de video do ComuChat, de modo que sejam salvas no histórico mesmo em caso de queda de conexão.
- **Configurações de Notificações aprimorada**: Agora é possível configurar todas as notificações de forma independente dando total autonomia e controle. Além disso, foi corrigido um bug que fazia com que algumas notificações fossem exibidas com erro.

## [0.8.x] - Outubro de 2026

"Busca Rápida em Qualquer Lugar e Câmera com Qualidade de Estúdio"

### Busca Global Instantânea (Ctrl + K)

- **Pesquisa de Contatos e Chat**: Digite `@` para procurar colegas de equipe ou `#` para encontrar canais e comunidades com indicador de status em tempo real.
- **Consulta de Compromissos**: Pesquise compromissos da sua Agenda rapidamente pelo nome do cliente ou assunto sem sair da tela atual.
- **Ações Rápidas do Sistema**: Alterne entre tema claro e escuro, verifique atualizações, abra configurações ou reporte sugestões diretamente pela busca.
- **Histórico Inteligente**: O sistema memoriza seus acessos mais frequentes para você reabrir suas ferramentas favoritas com um clique.

### Câmera e Chamadas de Vídeo

- **Efeitos de Fundo Naturais**: O desfoque de fundo e os cenários virtuais nas chamadas de vídeo do ComuChat agora recortam com muito mais precisão o cabelo e os ombros, sem tremores nem bordas borradas.
- **Ajuste Automático de Desempenho**: O sistema adapta a qualidade do efeito automaticamente para garantir que a chamada continue fluida mesmo em computadores mais modestos.
- **Seletor de Qualidade**: Você pode escolher entre modo Automático, Ultra (máxima qualidade), Equilibrado ou Econômico (baixo consumo).

---

## [0.7.9] - Setembro de 2026

"Agenda Mais Prática: Novo Seletor de Clientes, Repetição de Compromissos e Visual Espaçoso"

### 📅 Agenda de Atendimentos

- **Busca Rápida de Clientes (CLC)**: Encontre clientes e cartórios pesquisando por código, nome, cidade ou estado. Ao selecionar, o título e o telefone de contato são preenchidos automaticamente.
- **Repetição Inteligente de Compromissos**: Crie facilmente rotinas periódicas (diárias, dias úteis, semanais, quinzenais ou mensais), com datas e regras claras no padrão do Google Calendar.
- **Tela Ampla e Organizada**: O formulário de agendamento agora abre em formato confortável de tela inteira, destacando o cliente e os participantes.
- **Separação entre Rotinas e Horários Livres**: Visual mais claro para diferenciar suas tarefas diárias dos blocos de vagas livres abertos para atendimentos futuros.
- **Gestão Flexível de Vagas**: Ao editar um horário livre, você pode mantê-lo como vaga disponível, convertê-lo em agendamento padrão ou cancelar com segurança.
- **Barras de Rolagem Discretas**: As barras de rolagem agora ficam invisíveis em repouso e surgem suavemente apenas quando você rola a página, igual ao padrão moderno do celular e do macOS.

### 💬 ComuChat

- **Notificações em Segundo Plano**: Sons e alertas visuais continuam funcionando mesmo quando o chat estiver fechado ou você estiver navegando em outros módulos.
- **Áudio de Notificação Confiável**: Alertas sonoros locais integrados ao sistema que não dependem de internet externa para tocar.
- **Conversas com Rolagem Leve**: O histórico de mensagens ficou ultra-rápido, rolando com máxima fluidez mesmo em conversas longas e cheias de fotos.
- **Rascunhos Salvos**: Se você começar a digitar uma mensagem e mudar de canal, o texto continuará salvo esperando por você.

### 🌐 Módulos Web (SAC e Intranet)

- **Navegação Fluida entre Abas**: Fim da tela branca ao alternar entre o SAC, Intranet e outros módulos.

### 📎 Mídias e Comentários

- **Fotos, Áudios e Arquivos nos Agendamentos**: Agora você pode gravar recados de voz pelo microfone, enviar fotos com zoom em tela cheia e anexar documentos diretamente nos comentários da Agenda.

---

## [0.7.8] - Setembro de 2026

"Nova Visão de Programação na Agenda e Cores Mais Confortáveis"

### 📅 Agenda

- **Nova Visão em Programação**: Veja todos os compromissos do mês organizados em uma linha do tempo contínua, rolando automaticamente para o dia atual.
- **Leitura Confortável e Alto Contraste**: As cores dos eventos agora ajustam automaticamente o texto para claro ou escuro, garantindo leitura perfeita em qualquer monitor.
- **Destaque para Cancelamentos**: Compromissos cancelados agora exibem aviso visual nítido com motivo e solicitante, sem depender apenas da cor.
- **Horários Lado a Lado**: Atendimentos no mesmo horário agora ficam organizados lado a lado, sem tampar as informações um do outro.
- **Foco no Presente**: Compromissos que já passaram ganham um tom suave e discreto para destacar o que ainda vai acontecer no dia.

---

## [0.7.7] - Setembro de 2026

"Privacidade Reforçada nas Mensagens Diretas e Maior Segurança"

### 💬 ComuChat

- **Privacidade Garantida nas DMs**: Notificações de conversas particulares agora chegam exclusivamente para quem participa da conversa.
- **Controle Rigoroso de Acesso**: Apenas membros autorizados têm acesso às mensagens de canais e comunidades do seu setor.
- **Atualizações Mais Rápidas**: Novidades e recados chegam de forma mais rápida e direta para cada usuário.

---

## [0.7.1] - Setembro de 2026

"Edição Mais Rápida de Agendamentos e Horários Livres"

### 📅 Agenda

- **Edição Direta e Sem Duplicações**: Corrigido o fluxo de edição para atualizar o compromisso correto com um clique, sem abrir novos formulários por cima.
- **Exclusão Simples de Vagas**: Botão direto para excluir horários livres sem gerar cancelamentos falsos nos relatórios.
- **Transformação Automática de Vagas**: Vincule um cliente a um horário disponível para transformá-lo imediatamente em um atendimento confirmado.

---

## [0.7.0] - Setembro de 2026

"Relatórios de Cancelamento (BI) e Navegação sem Perder Informações"

### 📊 Relatórios e Indicadores

- **Painel de Cancelamentos (BI)**: Gráficos e indicadores em tempo real para acompanhar taxas de cancelamento, motivos mais frequentes e distribuição por cliente ou equipe.
- **Cadastro de Motivos Personalizados**: Gestores podem criar e organizar os motivos de cancelamento específicos para o seu setor.
- **Botão Ocultar Cancelados**: Limpe a visualização da agenda com um clique, mantendo o histórico guardado nos relatórios.
- **Diferença Clara entre Cancelar e Excluir**: Opções separadas para cancelar com registro formal ou excluir definitivamente com confirmação.

### 🔄 Navegação Contínua

- **Telas Abertas Preservadas**: Clicar em links de tarefas da Intranet ou ordens do SAC dentro de um agendamento não fecha mais o que você estava fazendo.
- **Resultados de Pesquisa Mantidos**: Ao voltar de um atendimento, seus filtros e lista de pesquisa continuam no mesmo lugar.

---

## [0.6.9] - Setembro de 2026

"Busca Avançada por Clientes na Agenda e Links Mais Inteligentes"

### 📅 Agenda

- **Busca Específica de Clientes**: Encontre compromissos selecionando o cliente ou digitando livremente parte do nome ou código.
- **Cliente no Resumo**: O código e o nome do cliente aparecem logo no resumo dos resultados para facilitar a identificação imediata.
- **Links de Tarefas Clicáveis**: Links da Intranet e do SAC abrem diretamente no sistema com um clique.

---

## [0.6.8] - Setembro de 2026

"Sugestões Rápidas de Títulos e Visão Semanal Mais Espaçosa"

### 📅 Agenda

- **Sugestões Automáticas de Títulos**: Conforme você digita, o sistema sugere os assuntos mais comuns do seu setor para você preencher com um clique.
- **Cadastro de Títulos Frequentes**: Gestores podem cadastrar uma lista de títulos recomendados para agilizar o atendimento da equipe.
- **Ocultar Finais de Semana**: Opção para esconder sábado e domingo na visão semanal, deixando os dias úteis mais largos e fáceis de ler.

---

## [0.6.7] - Setembro de 2026

"Balões de Conversa Mais Bonitos e Compromissos Recorrentes"

### 📅 Agenda

- **Repetição em Séries**: Agende atendimentos recorrentes (semanais, quinzenais ou mensais) definindo data final ou total de encontros.
- **Comentários Mais Legíveis**: Balões de comentários com contraste melhorado e visual elegante no modo escuro.

---

## [0.6.6] - Setembro de 2026

"Ajuste na Execução de Scripts"

### 🔧 Correções

- **Controle de Scripts**: Ajuste no arquivo de execução unificada para garantir que os scripts rodem sem interrupções.

---

## [0.6.5] - Setembro de 2026

"Novo Módulo de Controle de Scripts SQL e Execução Direta"

### 🗄️ Banco de Dados e Scripts

- **Execução Direta no Banco**: Conecte-se facilmente aos bancos de dados locais e execute scripts de atualização sem ferramentas externas.
- **Acompanhamento com Terminal ao Vivo**: Visualize o progresso de cada atualização passo a passo com mensagens claras de sucesso ou aviso.
- **Busca no Conteúdo de Scripts**: Encontre comandos e alterações pesquisando dentro dos próprios arquivos de atualização.

---

## [0.6.0] - Agosto de 2026

"Novas Ferramentas: Cofre de Senhas, SenhaDB, Licenças Temporárias e Arrastar na Agenda"

### 🔐 Segurança e Senhas

- **Cofre de Senhas**: Guarde suas credenciais em cofres pessoais ou compartilhe acessos com o seu setor de forma organizada e segura.
- **Bloqueio Automático por Inatividade**: O cofre bloqueia sozinho após 5 minutos sem uso para proteger seus dados contra olhares curiosos.
- **Importação Fácil**: Traga suas senhas de outros gerenciadores via planilha CSV sem complicações.
- **Módulo SenhaDB**: Extraia senhas de arquivos INFO.001 com segurança arrastando o arquivo para a tela.
- **Licenças Temporárias**: Gere contra-senhas do DOC-Windows em segundos escolhendo dias, meses ou a data final no calendário.

### 📅 Agenda

- **Arrastar e Soltar Compromissos**: Mude o dia ou o horário de um agendamento simplesmente arrastando-o pelo calendário.
- **Ajuste de Duração com o Mouse**: Puxe a borda inferior do evento para aumentar ou diminuir a duração do compromisso com facilidade.
- **Identificação com Nomes Reais**: Os cartões de agendamento agora priorizam o nome de exibição dos colaboradores.

---

## [0.5.2] - Agosto de 2026

"Abas Internas no SAC e Intranet e Suporte a Múltiplos Monitores"

### 🌐 Navegação e Telas

- **Abas Internas nos Módulos Web**: Links abertos em nova guia agora aparecem como abas organizadas na barra do próprio módulo.
- **Estabilidade com Múltiplos Monitores**: As janelas desacopladas agora funcionam sem falhas ao serem movidas entre monitores com resoluções diferentes.

---

## [0.5.1] - Agosto de 2026

"Janelas Desacopladas para Vários Monitores e Integração com Clientes"

### 🪟 Produtividade e Janelas

- **Desacoplar Módulos em Janelas Separadas**: Arraste uma aba para fora para transformá-la em uma janela independente do Windows, ideal para usar dois monitores simultaneamente.

### 📅 Agenda

- **Vínculo com Clientes do CLC**: Pesquise clientes por código e nome em qualquer tipo de agendamento de forma instantânea.
- **Mais Espaço e Horários Bem Posicionados**: Visão diária e semanal com linhas mais espaçosas e rolagem inicial focada a partir das 08:00h.
- **Visualização de Dias Cheios**: Quando um dia tiver muitos compromissos, clique no botão "Mais" para abrir a lista completa de atendimentos sem desorganizar o mês.

---

## [0.5.0] - Agosto de 2026

"Novo Módulo CLC de Clientes, Mini Editor Aprimorado e Salvamento de Senhas"

### 🏢 Clientes e Licenças (CLC)

- **Central Unificada de Clientes**: Encontre qualquer cliente em milissegundos buscando por nome, código, CPF ou CNPJ.
- **Cópia Rápida de Módulos**: Copie códigos de módulos contratados com 1 clique para colar no WhatsApp ou no SAC.
- **Sincronização Automática**: Os dados de clientes se atualizam em segundo plano para manter as informações sempre em dia.

### ✍️ Mini Editor de Textos

- **Menu Flutuante de Formatação**: Selecione qualquer texto para abrir opções rápidas de negrito, itálico e destaque.
- **Formatação de Códigos**: Botão dedicado para destacar comandos e caminhos de arquivos.

### 🌐 Módulos Web

- **Lembrar Senhas com Segurança**: O sistema memoriza seus logins nos módulos web com proteção criptografada para você não precisar redigitar toda vez.

---

## [0.4.16] - Agosto de 2026

"Visualizador de Imagens Mais Rápido no Editor de Texto"

### 🖼️ Editor de Texto

- **Abertura Imediata de Imagens**: Clique em fotos e prints colados no documento para visualizá-los em tamanho ampliado sem telas em branco.
- **Navegação com Zoom**: Controles de zoom nativos para conferir detalhes de fotos e diagramas em alta resolução.

---

## [0.4.15] - Agosto de 2026

"Novo Editor de Texto na Nuvem, ComuChat Turbinado e Atualizações Automáticas"

### 📝 Editor de Texto

- **Salvamento Automático na Nuvem**: Seus textos agora são salvos com segurança no servidor. Se formatar ou trocar de computador, seus documentos continuam disponíveis.
- **Proteção e Privacidade**: Todos os documentos salvos contam com criptografia avançada.

### 💬 ComuChat

- **Menções Inteligentes (@)**: Chame a atenção de pessoas, setores ou cargos usando @ para falar diretamente com quem precisa.
- **Mensagens Fixadas**: Fixe avisos e mensagens importantes no topo do canal para ninguém perder.
- **Formatação Rica e Emojis**: Digite com emojis, links interativos e blocos destacados de texto.

### 🔔 Notificações

- **Controle de Alertas por Status**: Escolha como receber notificações (som, aviso na tela ou silêncio) para quando você estiver Disponível, Ocupado ou Ausente.
- **Avisos Sonoros Suaves**: Toques delicados ao término de intervalos e pausas.

### ⚡ Sistema e Atualizações

- **Atualizações Silenciosas**: O SAO baixa novas versões automaticamente em segundo plano para você se manter sempre atualizado sem esforço.
- **Navegação em Abas**: Abra múltiplos módulos ao mesmo tempo e alterne facilmente entre eles pela barra superior.
