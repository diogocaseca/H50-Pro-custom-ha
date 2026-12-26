# Changelog

## 0.6.4

- Início: a seta dos botões de limpeza personalizada fica no centro do botão em qualquer computador ou celular.
- Painel do fork em `24b752f`.

## 0.6.3

- Novo sensor **Login da Xiaomi vencido** no Home Assistant: liga quando a Xiaomi encerra o login do painel e desliga
  quando você entra de novo com o QR code. O DOCS traz uma automação pronta para avisar no celular.

## 0.6.2

- Com a bateria cheia, o painel não mostra mais "Carregando" ao lado da porcentagem, e o sensor **Carregando** do HA
  fica desligado. O robô informa "carregando" enquanto está na base, mesmo com a carga completa.
- Painel do fork em `d634292`.

## 0.6.1

- **Login da Xiaomi vencido:** o painel agora percebe (a Xiaomi passou a responder com o erro 426, que ele não
  reconhecia), avisa no alto de todas as telas e oferece o QR code no Início. Antes ele seguia mostrando "Conectado",
  com um mapa antigo.
- **Trajeto das limpezas:** se o download falhar no fim da limpeza, o painel tenta de novo até a próxima começar, e na
  hora em que o login for refeito.
- A sincronização do histórico de hora em hora volta a rodar: qualquer novidade do robô reiniciava a contagem.
- Histórico: a fonte "app" agora se chama "painel", para não confundir com o app Xiaomi Home.
- Início: a porcentagem da bateria, em cima do mapa, agora vem com o nome ("Bateria: 95 %").
- Painel do fork em `c45842d`.

## 0.6.0

- **Rotinas personalizadas rodam como no app Xiaomi Home.** O ▶ da rotina (e o botão dela no HA) pede ao robô que rode
  a rotina sozinho: ele usa os modos e as etapas configurados nela, como água, sucção e modos diferentes por cômodo.
  Antes o painel imitava a rotina limpando os cômodos ou zonas com as configurações gerais do robô.
- Todas as rotinas podem ser iniciadas pelo painel e ganham botão no HA, inclusive as com modos diferentes por cômodo e
  as por zonas que ainda não rodaram pelo app Xiaomi Home.
- Removido o teste temporário da partida nativa em Diagnóstico (patch 0007). O log temporário das limpezas continua
  até a confirmação de uma rotina de duas etapas iniciada pelo painel.
- Painel do fork em `fa66190`.

## 0.5.12

- **Modos em uso** durante a limpeza: um chip no Início (ex.: "Aspirando e esfregando · Sucção: Intenso · Água: Nível
  2"), uma linha em Diagnóstico e o sensor **Modos em uso** no Home Assistant, com os detalhes como atributos (rotina,
  cômodos ou zonas, tipo, sucção, água, passadas, rota). Numa limpeza personalizada, valem os modos da etapa atual da
  rotina; nas outras limpezas, as configurações gerais do robô. Fora de limpeza, o sensor mostra "Sem limpeza".
- Em Diagnóstico, a linha **Limpando agora** de uma rotina por cômodos mostra os cômodos da etapa, e não "N zonas".
- Painel do fork em `5ba5d14`.

## 0.5.11

- **Temporário:** teste da **partida nativa** de uma limpeza personalizada em Diagnóstico (só administrador). Manda o
  robô iniciar a rotina sozinho (ação 2/42), como o app Xiaomi Home faz, e mostra por 1 minuto se ele iniciou a rotina
  escolhida. O robô sai da base; nada é gravado nele. Sai depois do teste.

## 0.5.10

- Limpeza personalizada por zonas: embaixo do nome aparece só a quantidade de zonas ("1 zona"), sem o "aprendida(s) do
  app". Enquanto as zonas não forem aprendidas, continua o aviso para rodar a rotina uma vez pelo app Xiaomi Home.

## 0.5.9

- **Temporário:** botão **Baixar log das limpezas** em Diagnóstico (só administrador). Gera um arquivo com as limpezas
  do período (7, 30 ou 90 dias) e tudo o que o robô informou durante cada uma, com os valores completos, para estudar as
  rotinas com modos diferentes por cômodo. Só lê o que o painel já guardou; não manda nada ao robô. Sai quando essa
  tarefa terminar.

## 0.5.8

- Removida a opção **Laboratório: permitir escrita no robô** (`lab_write`). Os testes mostraram que não dá para criar
  limpezas personalizadas pelo painel: o robô aceita os comandos, mas não cria a rotina, e o de modificar chegou a
  apagar uma. O Laboratório volta a ser só leitura.

## 0.5.7

- Nova opção **Laboratório: permitir escrita no robô** (`lab_write`, desligada por padrão). Libera, só para
  administradores, as ações e a gravação de propriedades da aba Laboratório, para experimentos como criar uma limpeza
  personalizada pelo painel. Algumas ações alteram ou apagam configurações salvas no robô: deixe desligada no uso
  normal.

## 0.5.6

- Correção: ao interromper a secagem dos mops (por exemplo, mandando limpar), o sensor **Secagem em andamento**
  continuava ligado e a **Secagem restante** mostrava os minutos de antes. O robô sai do modo "secando" mas não zera os
  minutos restantes; agora vale o modo da base.
- A porcentagem da secagem (painel e sensor **Progresso da secagem**) passa a ser a que o próprio robô informa.

## 0.5.5

- Sem internet, o robô responde vazio nas rotinas, cômodos, agendamentos e mapas e põe todos os consumíveis em 100 %.
  O painel passa a manter os últimos valores conhecidos nesses casos: as rotinas (e os botões delas no HA) não somem
  mais quando a internet cai, e a previsão dos consumíveis não é estragada. O log avisa o que foi mantido e quando o
  valor real volta.
- Sem internet, os "erro no ciclo do poller" saem do log: a falha da nuvem é tratada como robô sem resposta e a leitura
  volta para a rede local assim que ela responder.
- Laboratório → Mudanças: janelas de 3 e 7 dias, e as mudanças antigas da janela não somem mais atrás do que muda
  sozinho (progresso da secagem, bateria).

## 0.5.4

- Sensor **Limpeza em andamento** (MQTT): continua ligado enquanto o robô volta para a base no fim da limpeza e só
  desliga quando ele chega, mesmo que a base comece a lavar o mop logo em seguida. Antes desligava no momento em que
  ele começava a voltar. Mandar voltar com o robô parado fora da base não liga o sensor.

## 0.5.3

- O código do painel agora vem do fork [diogocaseca/H50-Pro-custom](https://github.com/diogocaseca/H50-Pro-custom),
  baseado no original de Nathan Dame Abreu. As melhorias que valem para qualquer instalação (antigos patches 0004 e
  0007 a 0019) viraram commits do fork; aqui ficam só os 5 patches do Home Assistant. O painel instalado é o mesmo da
  0.5.2: nada muda no uso.

## 0.5.2

- O mapa do Início agora é baixado quando o robô envia um mapa novo para a nuvem (cerca de 1 vez por minuto durante a
  limpeza): o painel lê o aviso de mapa novo a cada 5 s pela rede local e baixa na hora. O mapa aparece uns 5 s depois
  do envio do robô.
- O mapa continua atualizando na volta para a base, até o fim da limpeza.
- Se o robô ficar 45 s sem enviar mapa novo durante a limpeza, o painel baixa assim mesmo. Volta o intervalo de 45 s
  no lugar dos 15 s da 0.5.1.

## 0.5.1

- Correção: durante a limpeza o mapa do Início podia ficar parado. Agora ele é atualizado a cada 15 s enquanto o robô
  limpa, com o mapa que o app já baixa para gravar o percurso (antes a cada 45 s). Vale com a conta Xiaomi
  conectada, e a tela não precisa estar aberta desde o início da limpeza.

## 0.5.0

- Zonas no mapa do Início: o modo **Desenhar zona** deu lugar ao botão **+ Zona**, que põe um retângulo de
  1,5 × 1,5 m no meio da parte visível do mapa. Arraste a zona para movê-la e um canto para mudar o tamanho.
- Com zoom, arrastar fora das zonas move o mapa (antes, no modo desenho, todo arrasto virava uma zona nova).
- Com zonas na seleção, tocar num cômodo não desfaz mais as zonas sem querer.
- Zona salva aparece só para ver: não dá para mover nem redimensionar.

## 0.4.9

- Correção: o percurso do robô no mapa (Início e Histórico) aparecia cortado, só com as curvas. O H50 Pro grava só os
  pontos onde muda de direção, e o painel não ligava pontos a mais de 1 m um do outro, então as faixas retas da limpeza
  sumiam. Agora os pontos de limpeza são sempre ligados; a regra de 1 m vale só para o deslocamento (o salto da base
  até a área continua sem linha).

## 0.4.8

- Correção: a conexão local caía para a nuvem a cada poucos minutos. Bastava uma resposta perdida do robô (normal no
  Wi-Fi, mesmo com sinal cheio) para o painel passar 60 s na nuvem, e um comando nessa janela podia ser aceito pela
  nuvem sem chegar ao robô. Agora a leitura tenta de novo pela rede local antes de ir para a nuvem.
- Antes de cada comando, o painel testa a rede local, mesmo dentro da janela da nuvem; só manda pela nuvem se ela não
  responder.
- Depois de um comando de limpeza, o painel confere se o robô saiu da base. Se não sair em 1 minuto, mostra um aviso
  ("aceitou o comando mas não saiu da base") e grava no Registro do app.
- Diagnóstico → Comandos enviados: colunas **Via** (rede local ou nuvem) e **Confirmado**.

## 0.4.7

- Painel: a linha **Progresso da secagem** do Estado do robô e o aviso **Secando** do Início mostram a porcentagem
  calculada pela duração e pelos minutos restantes, como o sensor do MQTT (antes ficavam em 0 %).

## 0.4.6

- Correção: o sensor **Progresso da secagem** ficava em 0 %. O H50 Pro não preenche a porcentagem da secagem (2/88);
  agora ela é calculada pela **Duração da secagem** (2 h, 3 h ou 4 h) e pelos **minutos restantes**. Se o robô
  passar a informar a porcentagem, vale a dele.

## 0.4.5

- MQTT: sensor binário **Secagem em andamento**, ligado enquanto a base seca os mops e desligado quando a secagem
  termina ou é parada. Bom para automações de "começou a secar" e "terminou de secar".

## 0.4.4

- O limite de zonas desenhadas saiu do cartão próprio e foi para a **tabela de ajustes** da aba Configurações, grupo
  **Sistema** (item "Limite de zonas desenhadas por limpeza"). O valor salvo continua valendo.

## 0.4.3

- O **limite de zonas desenhadas** saiu da configuração do app e foi para a aba **Configurações** do painel, cartão
  **Limpeza por zona** (padrão 3, de 1 a 10, só o administrador muda). A opção `zone_limit` do app deixa de existir.

## 0.4.2

- Nova opção **`zone_limit`** (padrão 3, de 1 a 10): quantas zonas dá para desenhar no mapa por limpeza e salvar
  numa zona com nome (patch 0011). Também vale para o `clean_zones` do MQTT com coordenadas. Rotinas do app Xiaomi
  Home e zonas já salvas não são afetadas.

## 0.4.1

- **Zoom no mapa do Início** (patch 0010): botões **+**, **−** e **⟲** sobre o mapa, pinça com dois dedos no celular e
  **Ctrl + rodinha** no computador, até 5×. Com zoom, arrastar move o mapa; no modo "Desenhar zona", um dedo desenha e
  dois movem e ampliam.

## 0.4.0

- **Limpeza por zona** (patch 0009): **Desenhar zona** no mapa do Início (até 10 retângulos por limpeza) e **zonas com
  nome** no menu Área (só o administrador salva e apaga; o nome não pode repetir o de outra zona nem o de uma rotina).
- Rotinas por zonas rodam pelo painel: as zonas são aprendidas quando a rotina roda pelo app Xiaomi Home. Rotina que o
  painel não consegue rodar fica com o ▶ desabilitado e o motivo embaixo do nome.
- MQTT: botões **Rotina: …** e **Zona: …** no dispositivo, e o comando `clean_zones` (`zone` ou `zones`).
- Sai o cartão **Teste: limpeza por zona** (o comando foi confirmado no H50 Pro).

## 0.3.9

- MQTT: sensor **Secagem restante** (minutos que faltam para terminar a secagem dos mops).

## 0.3.8

- MQTT: sensor **Progresso da secagem** (% da secagem dos mops na base).

## 0.3.7

- Teste: cartão **Teste: limpeza por zona** no Início (administrador e operador). Lista as zonas das últimas limpezas
  por zona feitas pelo app Xiaomi Home e manda o robô limpar uma delas pela rede local, para descobrir se o H50 Pro
  aceita o comando de zona (patch 0008). Só com o robô na base.

## 0.3.6

- MQTT: sensor binário **Limpeza em andamento**, ligado do início ao fim da limpeza. Pausas e idas à base no meio da
  limpeza (lavar o mop, recarregar para continuar) não o desligam; desliga quando o robô volta à base no fim. Bom para
  automações de "começou" e "terminou". O log do app registra "limpeza começou/terminou".

## 0.3.5

- Correção: ao executar uma rotina pelo painel (▶ no Início) ou pelo MQTT (`custom`), o robô usava o **modo de
  limpeza atual** em vez do modo da rotina. Uma rotina "só aspirar" podia sair com pano e voltar à base para lavar
  os mops. Agora o modo da rotina é ajustado antes de limpar (patch 0007).
- Rotina com modos diferentes por cômodo (aspira uns, passa pano em outros) é recusada com uma mensagem: rode-a pelo
  app Xiaomi Home.

## 0.3.4

- MQTT: sai o sensor **Detergente** (o H50 Pro não tem reservatório de detergente). A entidade é removida do HA na
  atualização.

## 0.3.3

- MQTT: seletores **Caminho** (Rápido, Padrão, Profunda) e **Tempos de limpeza** (Uma vez, Duas vezes) nas
  configurações do dispositivo, como na tela "Selecionar modo" do painel.

## 0.3.2

- MQTT: seletor **Potência de sucção** (Silencioso, Padrão, Intenso, Turbo) nas configurações do dispositivo, ao lado
  de Modo de limpeza e Nível de água do mop. A potência continua também no próprio aspirador.

## 0.3.1

- MQTT: opções `mqtt_user`, `mqtt_password`, `mqtt_port` (padrão 1883) e `mqtt_host` (vazio = Mosquitto do HA).
- Correção: com a rede do host, o app não resolve o nome `core-mosquitto` que o Supervisor informa; agora usa
  `127.0.0.1` nesse caso. Falhas de conexão com o broker (host, porta, usuário/senha) passam a aparecer no Registro.

## 0.3.0

- O painel aparece para **todos** os usuários do Home Assistant (`panel_admin: false`), com perfil pelo usuário do HA:
  administradores do HA e os logins da nova opção `admins` entram como administrador; os demais, como **operador**
  (comanda o robô e escolhe os modos da limpeza, sem mexer em configurações) ou somente leitura (opção `others`).
- **Atenção ao atualizar:** se o seu Supervisor ainda não informa o grupo do usuário, você entra como operador até
  colocar o seu login em `admins` (aba Configuração do app). O Registro do app mostra o login de quem abriu o painel.
- Patch `0006`: perfil operador e perfis pelo usuário do Ingress (`H50_INGRESS_ADMINS`, `H50_INGRESS_OTHERS`), com testes.

## 0.2.0

- Integração MQTT (opção `mqtt`, desligada por padrão): cada robô vira um dispositivo do Home Assistant por MQTT
  discovery, com aspirador (inclusive limpeza por cômodo), bateria, status, progresso, área, tempo, falha,
  consumíveis, tanques, carregando, conectividade, modo de limpeza, nível de água e botões da base. Usa o broker do
  app Mosquitto (dados vindos do Supervisor) e continua 100% local.
- Patch `0005`: `H50_API_TOKEN` no painel (token de administrador aceito só de `127.0.0.1`), com testes.
- `run.py` carrega as variáveis do container (s6-overlay) e não grava `__pycache__` em `/data`.

## 0.1.2

- Opção `cloud_region` (servidor da nuvem Xiaomi: `auto`, `us`, `de`, `sg`, `cn`, `ru`, `i2`) para contas com aparelhos
  em servidores diferentes: com o servidor do robô fixo, o mapa e o cadastro pela conta voltam a funcionar.
- Patch `0004`: `H50_CLOUD_COUNTRY` no painel (vazio ou `auto` = comportamento original), com testes.

## 0.1.1

- Watchdog do Supervisor: checagem TCP da porta 8050; com o interruptor **Watchdog** ligado, o HA reinicia o app se o
  painel parar de aceitar conexões (o reinício quando o processo cai já funcionava).

## 0.1.0

- Primeira versão como app do Home Assistant: painel na barra lateral via Ingress (login e HTTPS do HA),
  rede do host para falar com o robô em UDP 54321, dados em `/data` (incluídos no backup do HA).
- Opções: senha e senha somente leitura do acesso direto, acesso direto pela porta 8050 (desligado por padrão), nível de log.
- Código: [nathanabreu/H50-Pro-custom@b982e72](https://github.com/nathanabreu/H50-Pro-custom/commit/b982e7294ce5e546d5ec67c17bc3d97902365864)
  com os patches:
  - `0001` front com caminhos relativos (funciona atrás de um prefixo, como o do Ingress);
  - `0002` redirecionamento relativo para o login;
  - `0003` modo Ingress opt-in (`H50_INGRESS`, `H50_INGRESS_ONLY`) e `H50_LOG_LEVEL`, com testes.
