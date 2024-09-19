Em elaboração, ainda não terminado.

Cenário:
Linux Ubuntu
Thingsboard Community Edition 3.7
Servidor virtual HD 40GB Memória 12GB rodando em uma DMZ.

Objetivo:
Fazer o Thingsboard Community Edition (https://thingsboard.io/) receber e enviar mensagens via diversos tópicos usando um broker MQTT (Mosquito).

Introdução:
O Thingsboard Community Edition, puro, sem nenhum add-on, trabalha usando um único tópico para receber telemetria e atributos de dispositivos. Em um ambiente simples, aonde a comunicação é apenas cliente-servidor, esse tipo de solução já possibilita
a obtenção de dados, criação de alarmes e Dashboards. 
Para trabalhar com dispositivos bilateralmente, a única possível, ainda sem instalar add-on, é o RPC (Remote Procedure Call), o problema é que muitos dispositivos não trabalham com esse tipo de comando. A solução encontrada foi através da instalação do Broker Mosquitto (https://github.com/eclipse/mosquitto) e do Thingsboard IOT Gateway (https://thingsboard.io/docs/iot-gateway/what-is-iot-gateway).

Instalações

A) Instalando e configurando o Broker Mosquitto:

~$sudo apt update 
~$sudo apt install -y mosquitto mosquitto-clients
~$sudo nano /etc/mosquitto/mosquitto.conf

- Adicione as linhas abaixo no arquivo mosquitto.conf:
port 2883
allow_anonymous true

- Salve e reinicie o Mosquitto
~$sudo systemctl restart mosquitto

- Observações: A porta padrão é a 1883, mas como instalei no mesmo servidor do Thingsboard CE, mudei para 2883. É possível se configurar usuário e senha para se comunicar com o Broker Mosquitto, é fácil achar como fazer com uma rápida pesquisa.

B) Instale o Thingsboard IOT Gateway:

Acesse: https://thingsboard.io/docs/iot-gateway/install/deb-installation/

Siga o passo a passo que é descrito na página.

C) Habilite o MQTT Connector:

Acesse via ssh o servidor do ThingsBoard e edite o arquivo tb_gateway.json que se encontra em /etc/thingsboard-gateway/config/.

Neste arquivo garanta que o host e a porta estejam configurados corretamente.

{
  "thingsboard": {
    "host": "yourthingsboardserver.com",
    "port": 1883,

Logo após grpc, adicione a parte de connectors caso não exista.

  "grpc": {
   .....
  },
  "connectors": [
    {
      "type": "mqtt",
      "name": "MQTT Broker Connector",
      "configuration": "mqttBrokerConnector.json"
    }
  ]

Após isso, reinicie o serviço thingsboard-gateway

~$sudo systemctl restart thingsboard-gateway

Confira se tudo está correto com o serviço

~$sudo systemctl status thingsboard-gateway

C) Crie um novo dispositivo, nomeie-o como preferir e marque a opção é gateway.

![IOT-Gateway](https://github.com/cyrocc/Current-studies/blob/main/Fig3.png)

- Habilitando o Thingsboard CE de fazer subscribe em diversos tópicos:



Após a instalação, uma nova opção de widget chamada “Gateway widgets” aparece como opção para ser usada em dashboards.

D) Crie uma Dashboard com o Widget Gateway Connectors:

Adicione uma nova Dashboard e procure Gateway Widgets.

![Gateway Widgets](https://github.com/cyrocc/Current-studies/blob/main/Fig1.png)

Dentro de Gateway Connectors é a opção Gateway Connectors que será necessária.

![Gateway Connectors](https://github.com/cyrocc/Current-studies/blob/main/Fig2.png)

C) Configurando o Gateway Connectors


