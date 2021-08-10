## Hola Mundo

El **Hola Mundo** es la función base de cualquier programa, esta consiste en lograr imprimir o mostrar la frase _Hola Mundo_. Para el caso de un archivo _DML_ se implementará en un  [registro](https://github.com/ECCIUCRLQ/simics/wiki/Registros), y se necesita saber que estos registros heredan dos funciones básicas, **Read & Write**.

Para el siguiente ejemplo, utilizaremos uno de los _registros_ por defecto que provee el archivo **sample-pci-device.dml**, específicamente en el _banco config_ y el _registro: device_id_, con la función _read_.

Para lograr el **Hola Mundo** basta con seguir los siguiente pasos:

1. Invocar el método heredado **is read**, con esto se podrá modificar la función _read_ que tiene el registro.
2. Declarar el método **read** para su modificación.
3. Realizar un **log info** con la frase _Hola Mundo_.
4. Opcionalmente, puede realizar un manejo de errores para el método.

Al realizar los pasos, el registro debe verse de la siguiente manera:

![HelloWorldRegister](https://github.com/ECCIUCRLQ/simics/blob/main/img/Hola_Mundo/HolaMundo3.PNG)

Y el _banco_ de esta manera:

![HelloWorldBank](https://github.com/ECCIUCRLQ/simics/blob/main/img/Hola_Mundo/HolaMundo1.PNG)


---
## Compilar los cambios

Una vez se haya realizado los cambios al código del _DML_, se necesita realizar una compilación de dicho archivo, esto hace que en la ejecucción se logren ver reflejados esos cambios.

El proceso de compilación es simple, únicamente hay que ubicarse en la carpeta raíz del proyecto y llamar la función **make** del Makefile ahí presente. Una vez realizado dicho proceso, se debe ver de la siguiente manera: 

![HelloWorldCompilation](https://github.com/ECCIUCRLQ/simics/blob/main/img/Hola_Mundo/HolaMundoCompilacion.PNG)


---
## Ejecutar el programa

En el momento en que se hayan realizado los cambios al código y la respectiva compilación, es cuando se puede probar ese _Hola Mundo_, para esto basta iniciar **Simics**, [conectar el dispositivo](https://github.com/ECCIUCRLQ/simics/wiki/Conectar-Dispositivo) y correrlo, al momento de la ejecucción cuando se vaya a leer el _registro_ que se haya utilizado para el Hola Mundo, se debe mostrar en consola las impresiones.

Esto debe verse de la siguiente manera:

![HelloWorldPrint](https://github.com/ECCIUCRLQ/simics/blob/main/img/Hola_Mundo/HolaMundo2.PNG)

Ya con esto se sabe con certeza que el **Hola Mundo** se realizó correctamente.
