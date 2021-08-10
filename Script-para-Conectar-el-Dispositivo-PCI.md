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

# Creando un Script en Simics
Se seguirán los siguientes pasos
* Se creará un archivo con extensión .simics en este caso se le pondrá de nombre mi_primer_script.simics

/*Imagen 1*/
* Dentro del archivo escribimos los comandos que queremos que se ejecuten, en este caso los necesarios para conectar una sample-pci-card

/*Imagen 2*/
* Se debe sustituir el primer comando (el que ejecuta simics) ya que estos no son reconocidos por el script, se sustituye el `./simics` por `run-command-file` y el resto se coloca entre " "

/*Imagen 3*/
* ¡El script está listo para utilizarse! Para ejecutarlo corremos Simics y como argumento enviaremos nuestro script. Lo recomendado es que se encuentre en el workspace, sin embargo, si desea utilizar el script en otra ubicación debe especificar la ruta.

/*Imagen 4*/
* Se puede observar que únicamente ejecutando el script tenemos una pci-card conectada en nuestra consola de Simics, por lo tanto, el script automatizó la tarea.

/*Imagen 5*/

# Otro ejemplo de Script
El siguiente script puede resultar útil para automatizar la tarea de subir el driver al linux de Simics.

/*Imagen 6*/

El comando $disk0_image = "qsp.craff" específica la imagen de linux que se utilizará en la simulación

/*Imagen 7*/

Este Script además de automatizar tareas dentro de la consola de Simics lo hace dentro del linux de Simics. Por ejemplo, este Script crea un directorio llamado demo dentro del linux de Simics (línea #30) y además mueve de nuestro Sistema a la simulación los archivos Makefile y my_driver.c que se encuentran en las carpetas /src/driver_src a la carpeta demo con el comando matic0.upload (Líneas 38 y 39).
Finalmente, instala el driver en el linux virtualizado por Simics.

Puede probar también estos comandos en la consola de Simics y su Linux y verá que tienen el mismo efecto que utilizarlos como Script.
