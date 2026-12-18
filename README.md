# Manual_Instalacion_Wazuh_2027
Guia de instalación

Fuente: https://documentation.wazuh.com/current/installation-guide/index.html

--Indice
0. ¿Que es? <br>
  Herramienta de monitorio de bulneravilidades

1.Vista rápida del entorno, en produccion

2.Entorno de laboratorio, maquina virtual en Linux

3.Instalacion del servidor
  Instalacion-admin
  Funcionamiento y entorno
  Accesos y creación de usuarios-bholgado
  Observar equipos he incidencias

4. Dashboard
  

4.Instalacion de los clientes <br>
  A.Despliegue del agente en windows. Descargamos el msi de la pagina de wazuh.
  <img width="435" height="220" alt="image" src="https://github.com/user-attachments/assets/d76c72b6-a245-4b98-96b8-fed61471f8c1" />

  B.En caso de Linux, es diferente, ya que mediante la terminal, debemos de escribir el siguiente condigo, segun la distribución. Vamos a ejecutar en la terminal, los siguientes comandos.
<br><br>
hostname <br>
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.7-1_amd64.deb && sudo WAZUH_MANAGER='192.168.1.27' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='SRVKALI' dpkg -i ./wazuh-agent_4.14.7-1_amd64.deb <br>
sudo systemctl daemon-reload <br>
sudo systemctl enable wazuh-agent <br>
sudo systemctl start wazuh-agent <br>
sudo systemctl stats wazuh-agent <br>
sudo systemctl status wazuh-agent <br>
<br><br>

5.Medidas de prevencion/backups
  Conexion SSH
