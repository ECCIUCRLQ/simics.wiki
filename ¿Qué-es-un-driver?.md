# ¿Qué es un controlador?

Los controladores, también conocidos como drivers, son una "Caja Negra" distintivas del kernel; los drivers permiten que dispositivos específicos respondan a los llamados de un programa de interfaz bien definido, escondiendo al usuario los detalles de como funciona el dispositivo. En palabras simples, nos dan acceso limitado a funciones y contenidos de un dispositivo en particular que esté conectado a nuestra computadora.

Un controlador solo será compatible con el dispositivo para el cuál fue creado. También es importante destacar que, el controlador es dependiente del sistema operativo y del kernel para el cuál fue diseñado y desarrollado; un driver para Windows no será compatible y usable en Linux, tampoco puede usarse un controlador para una versión de kernel distinta y que haya implementado cambios importantes que creen alguna inestabilidad o conflicto con el código.

## ¿Qué función realiza un controlador?

El controlador, como el término sugiere, es quien controla las operaciones de comunicación entre el sistema operativo y el dispositivo. Es el que permite que el dispositivo sea correctamente detectado y que pueda ejecutar sus funciones con normalidad. Entre otras cosas que permite el controlador se encuentra: el mapeo en memoria de variables necesarias para la comunicación, el mapeo en memoria de los bancos y registros del dispositivo en la memoria principal, así como el flujo de llamados a métodos y sus retornos.

## ¿Qué riesgo hay al instalar un driver en mi computadora?

En Linux, los drivers se montan como módulos kernel, por lo que se pueden convertir en posibles entradas para hackers o software malintencionado. Es por ello que las empresas generan nuevas versiones para corregir problemas de seguridad, mejorar y agregar funcionalidades o para que el dispositivo siga teniendo compatibilidad con nuevas versiones de los Sistemas Operativos.

En la siguiente imagen, es posible apreciar la estructura de un kernel Linux, cómo es el flujo de llamados entre usuario, kernel y distintos devices; así como el manejo de los recursos por parte del kernel.

![](https://github.com/ECCIUCRLQ/simics/blob/main/Qu%C3%A9%20es%20un%20driver/linuxKernelDevices.png)

## Otra Información:

Hay distintas piezas de código que se pueden agregar (o quitar) en tiempo de ejecución al kernel, lo normal es que se necesiten permisos de super-usuario. En Linux tenemos los comandos insmod (install module) que permite montar un módulo al kernel, y rmmod (remove module) que permite desmontar; un ejemplo de uso de estos comandos es apreciable en _Makefile para el driver_.