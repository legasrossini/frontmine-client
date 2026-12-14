# Histórico do cliente

## 0.10.48 · Platform 0.10.48

### Novidades

- Em Rádio → Veículos, Ejetar passageiros ordena o salto dos seus passageiros com paraquedas na mochila. O piloto fica a bordo e o Rádio informa o resultado por integrante.

### Melhorias

- A pilotagem dos mercenários usa alvos de velocidade maiores em voo, mantém avanço em curvas comuns e ajusta a frenagem e a descida no retorno para pouso.

### Correções

- O piloto tenta outro ponto de patrulha quando o trajeto falha. Ao apoiar um atirador, procura um ângulo lateral e limita o tempo da tentativa antes de retomar a rota.

### Limitações conhecidas

- O salto exige altura livre e paraquedas utilizável. Salto coletivo, curvas e pouso ainda precisam de homologação em jogo por modelo de aeronave.


## 0.10.47 · Platform 0.10.47

### Novidades

- O Recrutador oferece o Especialista por 60.000 FM$, com Combate e Resistência 120, 50 HP, mochila de 36 espaços, duas skins de terno e escalada animada de até dois blocos em bordas compatíveis.
- Configure Lutar ou Fugir quando faltar munição. Ao lutar, o mercenário procura uma arma disponível, depois uma arma corpo a corpo e, por último, combate desarmado.

### Melhorias

- As quatro categorias têm velocidades, dano desarmado, percepção, alcance de tiro e tempos de reação próprios. A ficha do Recrutador mostra avistamento, alcance, escalada e dano. O dano elegível considera o Combate fixo pelo MMO.
- O Especialista procura outra linha para contatos confirmados e pode mudar de posto agachado durante o alerta, com validação da cobertura ao longo da rota.
- Mercenários a pé usam cobertura e postura baixa conforme o terreno, reagem a fogo cruzado e compartilham avistamentos confirmados na equipe.
- O esquadrão conserva apoio durante o flanco, mantém memória do último contato e procura aberturas diferentes quando uma rota falha.
- Resposta de curvas e retorno por categoria de veículo, com manobras de ré quando aplicável, navegação de barcos e ajustes de voo, pouso e armas em assentos compatíveis.

### Correções

- Aproximação e embarque de mercenários consideram a água e as bordas do cais. Aeronaves ajustam a lógica de pista e de abortar decolagem, e a ejeção usa o paraquedas quando equipado.
- Mercenários a pé conseguem seguir por escadas estreitas em rotas alcançáveis.
- Ao editar o nome de um esquadrão no rádio, confirmar e excluir têm controles separados.
- A área protegida do porta-aviões bloqueia colocar blocos, além de quebrá-los, enquanto a proteção de construção estiver ligada.

### Limitações conhecidas

- O primeiro avistamento ainda varia com a geometria do abrigo. As rodadas locais não demonstram superioridade universal da IA.
- Decolagem e pouso de asa fixa dependem de pista e do modelo. A cobertura por modelo de veículo não foi exaustiva nesta prévia.


## 0.10.46 · Platform 0.10.46

### Novidades

- Nas Ordens do mercenário, o dono pode alternar os modos nativos da arma equipada. No Embarque do Rádio, uma seleção em grupo pode definir a mesma altura de cruzeiro para pilotos compatíveis.
- Durante Patrulhar, pilotos agressivos de helicóptero ou Ovelha Voadora podem aproximar a tripulação armada de um monstro autorizado dentro do perímetro e depois retomar o circuito. Seguir continua priorizando o proprietário.
- A-10A e J-16 oferecem um voo reto experimental pela ordem Patrulhar. Cada voo exige pista validada para decolagem e pouso e termina com o avião parado.

### Melhorias

- Carros e tanques procuram um desvio que permita voltar ao trecho de patrulha e desaceleram nas curvas. O mercenário pode recorrer à bateria da mochila quando a estação fica inacessível ou a carga restante não cobre a viagem. O Elite masculino usa o corpo Slim.
- Se uma interação ou quebra de bloco for bloqueada antes da escolha de facção, o jogo orienta a procurar o líder Capitalista ou Comunista no porta-aviões.
- Metralhadoras usam a cadência do modo nativo do TaCZ. A ordem Seguir preserva a formação mesmo com postura Agressiva. Em contato, o mercenário pode sacar uma arma corpo a corpo da mochila e depois reequipar o fuzil, ou recuar para recuperar uma linha de tiro. Mercenários a pé tratam ferimentos com kits médicos do LR Tactical disponíveis na mochila.
- A lista do Rádio mostra o nome do veículo e a distância dos mercenários embarcados. Nomes abreviados aparecem por inteiro na dica.
- Ordens tem rolagem e uma seção própria de Modos de tiro. Os mercenários podem seguir o dono a até 160 blocos em terreno carregado e indicam Impedido quando a rota fica bloqueada. Embarque oferece Segurar decolagem, para aguardar os passageiros com a aeronave no chão.
- O Rádio explica como fazer o piloto pousar na posição do jogador. A arma pessoal disponível aparece em verde no cartão de Embarque.
- As rotas terrestres consideram a altura de degrau permitida pelo veículo, o piso e a folga acima do casco. A condução aproveita trechos retos e livres para acelerar.
- Helicópteros podem voar mais rápido em cruzeiro e continuam a reduzir a velocidade na aproximação de pouso e nos limites de patrulha.
- Ao inverter o sentido em Seguir, tanques freiam com o controle nativo antes de girar. O planejamento de degraus mede a altura a partir do piso e distingue uma parede alta.
- Elites podem engajar a até 112 blocos em distância tridimensional. O disparo de TaCZ a pé ou embarcado verifica o trajeto até a posição atual do alvo, inclusive durante uma rajada.
- A condução mantém o freio do tanque enquanto a rota está bloqueada e pode retomar a patrulha depois de contornar obstáculos. Pilotos usam a arma da cabine compatível com munição da mochila e aguardam uma trajetória livre. A-10A e J-16 aceitam um novo destino de pouso em voo dentro da pista validada. Bandidos revidam contra o mob que os feriu.

### Correções

- Os avisos de abertura de conta e de resultado das operações do Banco ficam centralizados com os ícones. Se o depósito informado exceder o dinheiro em mãos, o Banco deposita o valor disponível.
- Fixar aqui registra a posição do jogador como ponto de retorno. Mercenários a pé podem voltar por etapas se o caminho direto ultrapassar o alcance da busca local.
- O copiloto prepara uma arma pessoal autorizada da mão secundária com munição real. O Embarque indica se faltam munição ou requisitos de equipamento ou se a linha de tiro está bloqueada. O TaCZ verifica a trajetória pela origem nativa do disparo.
- O mercenário pode atirar de um assento compatível mesmo quando o próprio casco está na linha de tiro. O veículo de origem é protegido do disparo. O arco do assento, os obstáculos e os aliados continuam sendo verificados.
- O paraquedas nativo fica visível para os jogadores enquanto o mercenário está descendo com ele aberto.
- Mercenários podem atirar a curta distância quando a trajetória está livre. Uma arma branca ou o recuo servem para os casos em que a sobreposição ou uma obstrução impede o disparo.

### Limitações conhecidas

- Asa fixa experimental exige pista reta de 330 blocos. O redirecionamento em voo foi verificado no A-10A. O TOM-6 e as demais aeronaves ainda precisam de validação por modelo.


## 0.10.45 · Platform 0.10.45

### Novidades

- O dono pode ajustar a altura de cruzeiro do helicóptero de 6 a 40 blocos em Embarque, com 10 por padrão.
- Tripulantes com paraquedas na mochila podem saltar em uma emergência aérea e planam na direção do ponto fixo quando o caminho permite.
- Mercenários podem embarcar e conduzir a Ovelha Voadora. O assento aberto do piloto aceita a arma pessoal durante voo estável.

### Melhorias

- O Recrutador, a ficha do mercenário e o Rádio receberam ajustes de leitura e alinhamento. O Elite tem novas skins masculina e feminina. O dono pode marcar pontos de abastecimento e habilitar a recarga automática para o motorista ou piloto.
- Sem uma estação disponível, o condutor pode usar a carga dos pacotes de bateria na mochila. O helicóptero reduz a deriva em curvas e o passageiro com arma pessoal também procura alvos abaixo da aeronave.
- Carros e tanques podem combinar ré e direção quando há espaço para o casco. O piloto do helicóptero amortece a deriva lateral durante a aproximação e perto do limite de patrulha.

### Correções

- A aproximação ao pouso desacelera com a distância. O retorno para abastecer espera o estacionamento ou o pouso antes de retomar a ordem anterior.
- Armas pessoais do Superb Warfare disparam a partir do assento do passageiro e respeitam a trajetória livre e os limites de mira do veículo.
- O piloto volta a usar a curva normal depois de reduzir a velocidade no ar.
- O motorista mantém o desvio escolhido até passar pelo obstáculo e retomar a rota.
- O sistema verifica a dispersão dos disparos perto de cada tripulante e impede o tiro quando alguém cruza a trajetória.
- A descida de paraquedas aplica uma deriva controlada na direção do ponto fixo quando há espaço livre.
- Na ejeção por trava de míssil, o mercenário tenta se afastar primeiro da aeronave antes de planar ao ponto fixo.
- O Embarque da Ovelha Voadora mostra as opções de altura e arma pessoal em linhas distintas.

### Limitações conhecidas

- Pré-release para teste em grupo pela Radmin VPN.
- Carros e tanques podem parar em curvas fechadas ou quando o desvio não encontra espaço para o casco. A pilotagem de asa fixa está em teste apenas no A-10A, em pista reta.


## 0.10.44 · Platform 0.10.44

### Melhorias

- Na nova cópia do mapa oficial, os blocos do porta-aviões vêm protegidos e monstros não surgem dentro da área. A proteção dos blocos pode ser pausada para editar a construção.

### Limitações conhecidas

- Pré-release para homologação em grupo.


## 0.10.43 · Platform 0.10.43

### Melhorias

- No mapa oficial, fale com um dos líderes no porta-aviões para escolher a facção. A profissão é escolhida em seguida.

### Correções

- A abertura de conta do Banqueiro tem texto centralizado. Na Loja do Comerciante, a busca usa a fonte da tela e a aba Minhas ordens aparece completa.

### Limitações conhecidas

- Pré-release para homologação em grupo.


## 0.10.42 · Platform 0.10.42

### Melhorias

- O Banco ganhou painel translúcido, confirmação de operações e extrato com detalhes.

### Limitações conhecidas

- Pré-release para jogar com o anfitrião e homologar as mudanças da série 0.10 em grupo.


## 0.9.0 · Platform 0.9.0

### Novidades

- Os líderes de facção abrem o próprio cartão e oferecem troca por 1.000.000 FM$ da conta pessoal. A troca de profissão custa 500.000 FM$ sem intervalo. As primeiras escolhas são gratuitas.

### Melhorias

- Banco, Recrutador e Comerciante ganharam painéis com a identidade do FrontMine, indicadores de saldo, seleção de mercenários e loja com busca e ordenação.
- As confirmações bancárias, contratações e compras mostram os valores e taxas do servidor em uma tela de revisão.
- Os títulos dos cartões de facção e profissão usam Inter, são maiores e ficam centralizados. Capitalistas ficam à esquerda.

### Correções

- Os líderes são imunes a dano. A invocação de NPC por jogador posiciona a entidade no bloco à frente, virada para o operador. A remoção exige operador e mira no NPC nesse bloco.
- O Bandido Armado tem pose de empunhadura própria para a UMP45. Bandidos e demais hostis se poupam mutuamente.

### Limitações conhecidas

- Pré-release para homologação. A empunhadura em combate e os cenários completos de gameplay seguem para os testes manuais.
- A operação veicular depende do modelo, do assento, da autorização e das configurações de Superb Warfare ou Pax Naval. O retorno do A-10A continua experimental.


## 0.8.0 · Platform 0.8.0

### Novidades

- Mathsuy é um NPC com modelo 3D de blazer preto e camiseta cinza-chumbo. Clique com o botão direito perto dele para iniciar a dança. Ele volta à pose inicial ao terminar.

### Limitações conhecidas

- O modelo e a animação usam GeckoLib, já incluída no manifesto do pack oficial.


## 0.7.0 · Platform 0.7.0

### Novidades

- Os representantes Capitalista e Comunista têm modelos 3D próprios e abrem o cartão e a confirmação da sua facção. A escolha continua permanente e é validada pelo servidor.
- Os Hostiles ganham três perfis. O Bandit Gun usa UMP45 com reserva infinita e recarga normal. O Bandit Sword usa espada de netherita. O Bandit Bomb usa lenço vermelho, avisa com bipes mais rápidos na aproximação e detona as cargas do colete.

### Melhorias

- As telas de escolha de facção, escolha inicial de profissão e troca de profissão recebem a identidade visual do FrontMine, com tipografia, arte e confirmação redesenhadas. As regras e o custo da troca de profissão são preservados.
- A explosão do Bandit Bomb tem potência 6, o dobro de um Creeper comum. A destruição de blocos depende de mobGriefing e respeita as proteções territoriais e regionais.

### Limitações conhecidas

- Os visuais 3D dos Bandits usam GeckoLib. A M4A1, a AK-47 e a RPG-7 decorativas aparecem quando os respectivos recursos do TaCZ estão carregados no cliente. Em uma instalação sem a UMP45, o Bandit Gun usa espada de pedra.


## 0.6.2 · Platform 0.6.2

### Novidades

- O rádio passa a ter uma central com Visão geral, Mercenários, Esquadrões, Veículos, Favoritos, Busca global e Preferências. A visão geral mostra efetivo, sinal, feridos, veículos no alcance e atividade.
- A ficha presencial do mercenário tem Inventário, Comportamento, Habilidades e Embarque. O rádio consulta armas, armadura e mochila em modo somente leitura. Equipar e retirar itens exige interação presencial autorizada.
- A Frota mostra veículos por tipo, distância, assentos livres, ocupados ou reservados, funções disponíveis e telemetria quando a integração fornece os dados. O rádio permite embarcar, trocar assentos, desembarcar e enviar ordens à tripulação.
- O Military inclui 24 arquivos de voz em OGG para as variantes masculina e feminina. Eles cobrem ordens de deslocamento, embarque, desembarque e eventos de combate ou confirmação.

### Melhorias

- A central tem navegação recolhível, painéis redimensionáveis e rolagem interna. Busca contextual, filtros, agrupamento, ordenação, modos de lista e colunas são ajustáveis pelo mouse, com preferências persistentes.
- Favoritos podem ser fixados e reordenados. O favorito de um esquadrão acompanha sua identidade ao renomeá-lo.
- O rádio mantém a ordem vigente, o estado operacional e a fila em campos separados. Mostra o motivo do impedimento e o recibo das ordens, inclusive os resultados por mercenário.
- Nos esquadrões, é possível criar grupos, adicionar e remover integrantes e comandar todos juntos. Uma ordem aplicada depois substitui a anterior para os integrantes atendidos.
- A patrulha de esquadrão oferece Padrão, Coluna, Linha e Individual. O grupo reajusta posições e referências quando o guia muda ou um integrante precisa desviar.
- As autorizações de alvo podem ser ligadas e desligadas e a prioridade pode ser reordenada por arraste. O topo da lista tem maior prioridade. A mesma ordem vale para a aquisição de alvos nas funções compatíveis.
- A ficha presencial ganhou slider de raio, lápis para renomear, lista de veículos próximos e nomes amigáveis de dimensão. O rádio distingue carros, blindados, helicópteros, aviões, embarcações e postos fixos por ícone.
- Ficha e rádio usam os mesmos ícones cinza nos encaixes vazios. Os itens ocupados aparecem com seu ícone original. Os encaixes das duas mãos e da armadura ficam em linha, separados da mochila.
- Cabeça da skin, facção, posição, mochila, armadura, velocidade e níveis efetivos seguem os dados de cada mercenário. Habilidades usam nível inteiro, sem barra de XP. A ficha distingue capitalistas em azul e comunistas em vermelho.
- A consulta de equipamento mostra os dois encaixes de mão, munição carregada e reserva quando informadas, durabilidade e compatibilidade, além das dicas dos itens.
- Artilheiros podem operar postos fixos compatíveis do Superb Warfare, incluindo MK42 e TOW. Em assentos compatíveis, a opção de arma pessoal usa a arma e a munição do mercenário.
- Soldados podem repousar em regiões sem jogadores. A política do servidor controla os drops e a experiência quando criaturas são derrotadas exclusivamente por soldados.
- O servidor valida o alcance de interação direta. Administradores podem consultar a atividade do Military, os chunks carregados e ocorrências recentes de auditoria.
- O Server Pack apresenta padrões para AntiXray e âncoras do Mekanism. A validação dos pacotes confere conjuntos de dependências por lado, os seis módulos e os hashes de Client e Server.

### Correções

- O servidor valida dono, alcance e sessão para abrir ou editar a ficha presencial. Os canais do rádio verificam posse do aparelho, sessão e sequência dos pedidos.
- Na patrulha veicular, avanço e marcha à ré mantêm uma manobra por tempo suficiente. Se o veículo deixar de progredir, a IA tenta recuperar a rota, procura outro ponto e informa impedimentos.
- Durante o embarque, o mercenário pode contornar veículos e o casco antes de se aproximar do assento. As reservas são revalidadas e são liberadas quando deixam de ser válidas.
- Veículos terrestres e embarcações respeitam o espaço de giro, a folga para ré e a geometria do casco. Comboios de um esquadrão podem acompanhar um veículo de referência. Navios Pax Naval compatíveis revalidam autorização e saída segura.
- A tripulação aguarda pouso estável antes de se aproximar de aeronaves. Em avarias, a evacuação respeita a disponibilidade de uma saída segura.
- A primeira escolha de profissão é gratuita. Trocas pagas usam FM$ da conta pessoal do Economy e registram débito e profissão na mesma transação. O padrão é 64 FM$.
- Os efeitos de fome por frio e sede por calor do Legendary Survival Overhaul aplicam o ajuste de facção ao jogador atingido. O Economy registra pedidos recusados por excesso de operações da sessão sem repetir avisos a cada tentativa.

### Limitações conhecidas

- Helicópteros e navios Pax Naval compatíveis têm condução habilitada por padrão. A operação continua sujeita ao modelo, ao assento e à configuração.
- O retorno em asa fixa vem habilitado por padrão e continua experimental. A opção se limita ao A-10A com pista reta e área carregada. As rotas navais não atravessam trechos descarregados.
- O uso de armas e de estações embarcadas depende da autorização, da munição e das condições de disparo. O suporte descrito é para modelos e postos compatíveis.


## 0.6.1 · Platform 0.6.1

### Novidades

- O cliente inclui busca bilíngue no JEI e traduções de livros, itens e descrições. O CurseForge importa o Brazilian Localization Project e o complemento do FrontMine.

### Melhorias

- A escolha de facção recebeu novas artes com neve e brasas. Novos perfis começam em português do Brasil e com escala de interface 2×.
- M abre o mapa, F6 controla o microfone e F7 abre o mapa tático. A configuração de fair-play restringe o radar e a exibição de cavernas.
- Os comandos estão organizados por módulo, com área administrativa própria para NPCs, banco e eventos do mundo.

### Limitações conhecidas

- Pré-release para teste. A homologação pelos jogadores dos cartões, dos livros, das descrições e das buscas no pacote importado está pendente.
- A troca de idioma foi testada no perfil de homologação com 8 GB de memória para o jogo. Há uma pausa durante a recarga. A revisão humana integral das traduções está pendente.


## 0.1.0-beta.1 · Platform 0.6.0-platform.15

### Novidades

- O Recrutador vende o Rádio Militar por 100.000 FM$ na configuração padrão. Use o item para consultar seus mercenários e comandar esquadrões.

### Melhorias

- O menu recebeu nova arte, relâmpagos visuais, música e sons nos botões de entrada.
- Motoristas de veículos compatíveis executam Seguir, Aguardar, Patrulhar e Retornar.

### Correções

- Mercenários em assentos compatíveis passaram a disparar e recarregar armas pessoais. A tripulação pode reabastecer uma estação compatível usando a própria mochila.

### Limitações conhecidas

- Javelin e IGLA por mercenários e a navegação autônoma de grandes navios seguem pendentes.
