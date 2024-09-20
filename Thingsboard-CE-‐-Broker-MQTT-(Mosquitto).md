Em elaboração, ainda não terminado.

# Cenário:

Linux Ubuntu

Thingsboard Community Edition 3.7

Servidor virtual HD 40GB Memória 12GB rodando em uma DMZ.

# Pré-requisitos:

Conhecer o básico no uso da interface gráfica do Thingsboard Community Edition;

Trabalhar com comandos básicos de shell em Linux.

# Objetivo:

Fazer o Thingsboard Community Edition (https://thingsboard.io/) receber e enviar mensagens via diversos tópicos usando um broker MQTT (Mosquito).

# Introdução:

O Thingsboard Community Edition, puro, sem nenhum add-on, trabalha usando um único tópico para receber telemetria e atributos de dispositivos. Em um ambiente simples, aonde a comunicação é unilateral cliente -> servidor, esse tipo de solução já possibilita
a obtenção de dados, criação de alarmes e Dashboards. 

Para trabalhar com dispositivos e ter condição de enviar comandos do Thingsboard para o Cliente, sem instalar nenhum add-on, é com o uso do RPC (Remote Procedure Call), o problema é que muitos dispositivos não trabalham / respondem a esse tipo de comando. 

Para se resolver essa limitação, a estratégia escolhida foi a de utilizar um Broker MQTT Mosquitto (https://github.com/eclipse/mosquitto) em conjunto com o Thingsboard IOT Gateway (https://thingsboard.io/docs/iot-gateway/what-is-iot-gateway).

## Parte 1 - Instalações

### A) Instalando e configurando o Broker Mosquitto:

~$sudo apt update 

~$sudo apt install -y mosquitto mosquitto-clients

~$sudo nano /etc/mosquitto/mosquitto.conf

- Adicione as linhas abaixo no arquivo mosquitto.conf:

_port 2883_

_allow_anonymous true_

- Salve e reinicie o Mosquitto

~$sudo systemctl restart mosquitto

- Observações: A porta padrão é a 1883, mas como instalei no mesmo servidor do Thingsboard CE (que já usa 1883), mudei para 2883. É possível se configurar usuário e senha para se comunicar com o Broker Mosquitto, não abordo essa parte neste documento.

### B) Instale o Thingsboard IOT Gateway:

Acesse: https://thingsboard.io/docs/iot-gateway/install/deb-installation/

Siga o passo a passo que é descrito na página.

### C) Habilite o MQTT Connector:

Acesse via ssh o servidor do ThingsBoard e edite o arquivo tb_gateway.json que se encontra em /etc/thingsboard-gateway/config/.

Neste arquivo garanta que o host e a porta estejam configurados corretamente. 

Adicione no arquivo, caso já não exista a parte "connetors" conforme exemplificado na figura abaixo. 

![tb_gateway.json](https://github.com/cyrocc/Current-studies/blob/main/Fig8.png)

Após isso, reinicie o serviço thingsboard-gateway

~$sudo systemctl restart thingsboard-gateway

Confira se tudo está correto com o serviço.

~$sudo systemctl status thingsboard-gateway



## Parte 2 - Configurando o Thingsboard CE para trabalhar com tópicos usando o Broker MQTT.

### A) Crie um novo dispositivo do tipo gateway.

Crie um novo dispositivo, defina um nome e marque a opção "é gateway". Neste exemplo usei o nome IOT_GATEWAY.

![IOT-Gateway](https://github.com/cyrocc/Current-studies/blob/main/Fig3.png)

### B) Crie uma Dashboard com o Widget Gateway Connectors:

Neste ponto, de volta ao painel do Thingsboard, desde o momento em que o Thingsboard IOT Gateway foi instalado, uma nova opção de widget chamada “Gateway widgets” está disponível como opção para ser usada em um dashboard.

Adicione uma nova Dashboard e procure Gateway widgets.

![Gateway Widgets](https://github.com/cyrocc/Current-studies/blob/main/Fig1.png)

Dentro de Gateway widgets, é a opção Gateway Connectors que será necessária, Adicione-a em seu Dashboard.

![Gateway Connectors](https://github.com/cyrocc/Current-studies/blob/main/Fig2.png)

### C) Configurando o Gateway Connectors

Conforme figura abaixo, configure o tipo como dispositivo e selecione o dispositivo definido como gateway na etapa A da parte 2, no meu exemplo usei o dispositivo IOT-GATEWAY.

![Gateway Connector](https://github.com/cyrocc/Current-studies/blob/main/Fig4.png)

Redimensione o widget do tamanho da tela e salve o dashboard. Clique no "+" a direita de Configuração de conectores.

![Configuração de Conectores 2](https://github.com/cyrocc/Current-studies/blob/main/Fig5.png)

Na janela que se abriu, em "Type" escolha MQTT, em seguida dê um nome, neste exemplo usei o nome "MQTT Broker Connector" e clique em Adicionar.

![Configuração de Conectores 2](https://github.com/cyrocc/Current-studies/blob/main/Fig6.png)

Neste ponto, algo semelhante com a abaixo deve ser visível.

![IOT Gateway](https://github.com/cyrocc/Current-studies/blob/main/Fig7.png)

Na parte direita, em "MQTT Configuration" selecione a aba Connection to broker* e preencha os dados de Host e Port. Também selecione Anonymous como Security e clique em Salvar.

![Connection to broker](https://github.com/cyrocc/Current-studies/blob/main/Fig9.png)
 
Na aba Data mapping* é o local aonde são configurados todos os tópicos que o Thingsboard CE irá se inscrever (subscribe). Quando inscrito, tudo o que é publicado por qualquer dispositivo em um tópico, pode ser filtrado e informações de telemetria e atributos podem ser recolhidas e armazenadas.

![Data Mapping](https://github.com/cyrocc/Current-studies/blob/main/Fig10.png)

Clique no "+" à direita de Data mapping para adicionar um novo tópico.

Neste exemplo, configurei a inserção do tópico /devices/extractvaluefromtopic

![inserTopic](https://github.com/cyrocc/Current-studies/blob/main/Fig11A.png)

Nesta mesma janela aonde foi configurado o tópico, mais para baixo, é preciso configurar o "Name" (que será o nome do dispositivo), para exemplificar, deixe o Source como "Extract from message" e o Name coloque $(PARAM1} (este nome é só para facilitar a explicação mais abaixo), no "Profile name" o "Source" será Constant e o valor será default.

![inserTopic](https://github.com/cyrocc/Current-studies/blob/main/Fig12.png)



