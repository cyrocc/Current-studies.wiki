Sistema Operacional:
Linux Ubuntu - Servidor virtual HD 40GB Memória 12GB rodando em uma DMZ.

Objetivo:
Fazer o Thingsboard Community Edition (https://thingsboard.io/) receber e enviar mensagens através de diversos tópicos usando um broker MQTT (Mosquito).

Introdução:
O Thingsboard Community Edition, puro, sem nenhum adendo, trabalha usando um único tópico para receber telemetria e atributos de dispositivos. Em um ambiente simples, aonde a comunicação é apenas cliente-servidor, esse tipo de solução já possibilita
a obtenção de dados, criação de alarmes e Dashboards. Para trabalhar com dispositivos de forma bilateral, a única possível, ainda sem instalar adendo nenhum é o RPC (Remote Procedure Call), o problema é que muitos dispositivos não trabalham com esse tipo de comando. A solução encontrada foi através da instalação de do Broker Mosquitto (https://github.com/eclipse/mosquitto) e do também gratuíto Thingsboard IOT Gateway (https://thingsboard.io/docs/iot-gateway/what-is-iot-gateway).

Instalando e configurando o Broker Mosquitto:

~$sudo apt update 
~$sudo apt install -y mosquitto mosquitto-clients
~$sudo nano /etc/mosquitto/mosquitto.conf
- Adicione as linhas abaixo no arquivo mosquitto.conf:
port 2883
allow_anonymous true
- Salve e reinicie o Mosquitto
~$sudo systemctl restart mosquitto
- Observações: A porta padrão é a 1883, mas como instalei no mesmo servidor do Thingsboard CE, mudei para 2883. É possível se configurar usuário e senha para se comunicar com o Broker Mosquitto, é fácil achar como fazer com uma rápida pesquisa.

- Habilitando o Thingsboard CE de fazer subscribe em diversos tópicos:

A) Instale o Thingsboard IOT Gateway:

Acesse: https://thingsboard.io/docs/iot-gateway/install/deb-installation/

Siga passo a passo o que é descrito na página.

B) Configure o Thingsboard IOT Gateway:

Após a instalação, uma nova opção de widget chamada “Gateway widgets” aparece como opção para ser usada em dashboards.

![Gateway Widgets](https://github.com/cyrocc/Current-studies/blob/main/Fig1.png)

Dentro de Gateway Connectors é a opção Gateway Connectors que é necessária:

![Gateway Connectors](https://github.com/cyrocc/Current-studies/blob/main/Fig2.png)

