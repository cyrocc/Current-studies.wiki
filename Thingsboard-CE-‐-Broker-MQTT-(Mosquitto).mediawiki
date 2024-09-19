Em elaboração, ainda não terminado.

# Cenário:
Linux Ubuntu
Thingsboard Community Edition 3.7
Servidor virtual HD 40GB Memória 12GB rodando em uma DMZ.

# Objetivo:
Fazer o Thingsboard Community Edition (https://thingsboard.io/) receber e enviar mensagens via diversos tópicos usando um broker MQTT (Mosquito).

# Introdução:
O Thingsboard Community Edition, puro, sem nenhum add-on, trabalha usando um único tópico para receber telemetria e atributos de dispositivos. Em um ambiente simples, aonde a comunicação é apenas cliente-servidor, esse tipo de solução já possibilita
a obtenção de dados, criação de alarmes e Dashboards. 

Para trabalhar com dispositivos bilateralmente, a única possível, ainda sem instalar add-on, é o RPC (Remote Procedure Call), o problema é que muitos dispositivos não trabalham com esse tipo de comando. A solução encontrada foi através da instalação do Broker Mosquitto (https://github.com/eclipse/mosquitto) e do Thingsboard IOT Gateway (https://thingsboard.io/docs/iot-gateway/what-is-iot-gateway).

## Instalações

### A) Instalando e configurando o Broker Mosquitto:

~$sudo apt update 

~$sudo apt install -y mosquitto mosquitto-clients

~$sudo nano /etc/mosquitto/mosquitto.conf

- Adicione as linhas abaixo no arquivo mosquitto.conf:

_port 2883_

_allow_anonymous true_

- Salve e reinicie o Mosquitto

~$sudo systemctl restart mosquitto

- Observações: A porta padrão é a 1883, mas como instalei no mesmo servidor do Thingsboard CE, mudei para 2883. É possível se configurar usuário e senha para se comunicar com o Broker Mosquitto, é fácil achar como fazer com uma rápida pesquisa.

### B) Instale o Thingsboard IOT Gateway:

Acesse: https://thingsboard.io/docs/iot-gateway/install/deb-installation/

Siga o passo a passo que é descrito na página.

### C) Habilite o MQTT Connector:

Acesse via ssh o servidor do ThingsBoard e edite o arquivo tb_gateway.json que se encontra em /etc/thingsboard-gateway/config/.

Neste arquivo garanta que o host e a porta estejam configurados corretamente.

_{_

  "thingsboard": {

    "host": "yourthingsboardserver.com",

    "port": 1883,

Logo após grpc, adicione a parte de connectors caso não exista.

 _ "grpc": {_

   _....._

  _},_

  _"connectors": 
_[_
    _{_


      _"type": "mqtt",_

      _"name": "MQTT Broker Connector",_

      _"configuration": "mqttBrokerConnector.json"_

    _}_
  _]_

Após isso, reinicie o serviço thingsboard-gateway

~$sudo systemctl restart thingsboard-gateway

Confira se tudo está correto com o serviço

~$sudo systemctl status thingsboard-gateway

D) Crie um novo dispositivo, nomeie-o como preferir e marque a opção é gateway.

![IOT-Gateway](https://github.com/cyrocc/Current-studies/blob/main/Fig3.png)

- Habilitando o Thingsboard CE fazer subscribe em diversos tópicos:

Neste ponto, de volta ao painel do Thingsboard, desde o momento em que o Thingsboard IOT Gateway foi instalado, uma nova opção de widget chamada “Gateway widgets” está disponível como opção para ser usada em dashboards.

E) Crie uma Dashboard com o Widget Gateway Connectors:

Adicione uma nova Dashboard e procure Gateway widgets.

![Gateway Widgets](https://github.com/cyrocc/Current-studies/blob/main/Fig1.png)

Dentro de Gateway widgets, é a opção Gateway Connectors que será necessária, Adicione-a em seu Dashboard.

![Gateway Connectors](https://github.com/cyrocc/Current-studies/blob/main/Fig2.png)

F) Configurando o Gateway Connectors

Conforme figura abaixo, configure o tipo como dispositivo e selecione o dispositivo definido como gateway na etapa D, no meu exemplo usei o dispositivo IOT-GATEWAY.

![Gateway Connector](https://github.com/cyrocc/Current-studies/blob/main/Fig4.png)

Redimensione o widget do tamanho da tela e salve o dashboard. Clique no "+" a direita de Configuração de conectores.

![![Configuração de Conectores 2](https://github.com/cyrocc/Current-studies/blob/main/Fig5.png)

Na janela que se abriu, em "Type" escolha MQTT, em seguida dê um nome, neste exemplo usei o nome "MQTT Broker Connector" e clique em Adicionar.

![![Configuração de Conectores 2](https://github.com/cyrocc/Current-studies/blob/main/Fig6.png)]

Neste ponto, algo semelhante com a abaixo deve ser visível.

![IOT Gateway](https://github.com/cyrocc/Current-studies/blob/main/Fig7.png)







