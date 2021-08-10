## Conectar Dispositivo

Para conectar el dispositivo con la máquina de **Simics** basta seguir los siguientes pasos:

1. Ejecutar _Simics_.

`./simics targets/qsp-x86/firststeps.simics`

2. Cargar el módulo de componentes.

`load-module sample-components`

3. Crear el dispositivo.

`create-sample-pci-card name="Test_Card" integer-attribute = 14`

4. Instanciar los componentes.

`instantiate-components`

5. Conectarlo al equipo de Simics.

`connect "board.mb.sb.pci_slot[0]" Test_Card.pci_bus`

Estos pasos deben de verse de la siguiente manera:

![ConnectDevice](https://github.com/ECCIUCRLQ/simics/blob/main/img/Conectar_Device/ConectarDevice.png)


---
## Revisar Conexión

Una vez se haya conectado el device, se puede validar que dicha conexión se haya logrado de manera satisfactoria de las siguientes maneras:

* Mapeando el _address config_.

`board.mb.sb.ext_conf.map`

![CheckDevice](https://github.com/ECCIUCRLQ/simics/blob/main/img/Conectar_Device/ConectarDevice.png)


* Creando un [Hola Mundo](https://github.com/ECCIUCRLQ/simics/wiki/DML---Hola-Mundo).

![CheckDeviceHW](https://github.com/ECCIUCRLQ/simics/blob/main/img/Conectar_Device/RevisarConexion.png)


**Nota:** Para los ejemplos anteriores se utilizó el [target](https://github.com/ECCIUCRLQ/simics/wiki/Targets) **firststeps.simics**, el módulo **sample-components** y el archivo **sample-pci-card**.