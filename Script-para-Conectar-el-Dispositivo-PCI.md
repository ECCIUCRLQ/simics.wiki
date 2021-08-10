# Definición
Un script, en nuestro contexto, es un archivo que contiene una secuencia de comandos que se ejecutarán automáticamente. Los scripts se utilizan para automatizar tareas e incluso crear programas o cálculos simples. En linux se pueden crear scripts que automaticen comandos del Sistema Operativo los cuales tienen extensión .sh. Si desea conocer más del uso de Scripts en Linux utilice el siguiente enlace: [https://computernewage.com/2018/09/16/scripting-linux-introduccion/#](https://computernewage.com/2018/09/16/scripting-linux-introduccion/#)
# Scripts en Simics
Simics tiene su propia forma de ejecutar Scripts que automatizan tareas, por ejemplo, los siguientes son los comandos necesarios para conectar una tarjeta pci a la consola de Simics: 

`./simics targets/qsp-x86/firsteps.simics`

`load-module sample-components`

`create-sample-pci-card name = "My_pci_card" integer_attribute = 13`

`connect "board.mb.sb.pci_slot[0]" My_pci_card.pci_bus`

`instantiate-components`

Ejecutar estos comandos cada vez que iniciamos Simics se puede convertir en una tarea tediosa, por lo que se creará un Script para automatizarlos.

Si desea entender mejor la función de estos comandos puede visitar la siguiente entrada: [Conectar Dispositivo](https://github.com/ECCIUCRLQ/simics/wiki/Conectar-Dispositivo)

# Creando un Script en Simics
Se seguirán los siguientes pasos
* Se creará un archivo con extensión .simics en este caso se le pondrá de nombre mi_primer_script.simics

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Imagenes%20Scripts%20Simics/Imagen1.png)

* Dentro del archivo escribimos los comandos que queremos que se ejecuten, en este caso los necesarios para conectar una sample-pci-card

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Imagenes%20Scripts%20Simics/Imagen2.png)

* Se debe sustituir el primer comando (el que ejecuta simics) ya que estos no son reconocidos por el script, se sustituye el `./simics` por `run-command-file` y el resto se coloca entre " "

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Imagenes%20Scripts%20Simics/Imagen3.png)

* ¡El script está listo para utilizarse! Para ejecutarlo corremos Simics y como argumento enviaremos nuestro script. Lo recomendado es que se encuentre en el workspace, sin embargo, si desea utilizar el script en otra ubicación debe especificar la ruta.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Imagenes%20Scripts%20Simics/Imagen4.png)

* Se puede observar que únicamente ejecutando el script tenemos una pci-card conectada en nuestra consola de Simics, por lo tanto, el script automatizó la tarea.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Imagenes%20Scripts%20Simics/Imagen5.png)

# Otro ejemplo de Script
Un ejemplo de Script útil es el [Driver Steps](https://github.com/ECCIUCRLQ/simics/wiki/Explicacion-del-Driver-Steps-y-Craff), este Script utiliza tanto comandos en la consola de Simics como en la consola virtualizada de Linux y tiene como función enviar el driver creado en nuestro sistema al linux virtualizado de Simics. Para más información de este Script puede visitar la siguiente entrada: [Explicacion del Driver Steps y Craff](https://github.com/ECCIUCRLQ/simics/wiki/Explicacion-del-Driver-Steps-y-Craff)
