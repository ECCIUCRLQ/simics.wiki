
Registros

Objeto que usualmente contiene un valor entero que puede usar para ejecutar distintas funciones. Es necesario especificar el tamaño del registro mediante el parámetro size. Se utilizan para comunicación a través de E / S mapeadas en memoria, almacenando el estado del dispositivo de forma natural. - Solo pueden aparecer como parte de un banco, o indirectamente como parte de un grupo que es (directamente o indirectamente) una parte de un banco. - El valor del registro puede ser accesado directamente haciendo referencia al objeto...por ejemplo: log info: "el valor del registro r1 es% d", r1; o r1 + = 1;
Para mapear una dirección al registro se utiliza un offset + a donde se quiere llegar
El parámetro byte_order controla la traducción del espacio de direcciones del banco al actual valor del registro.
Para mapear índices a los registros, se pueden utilizar los parámetros register_view y register_view_read_only, asimismo se puede ver la información de um registro utilizando la función register_info.
Cabe destacar que para cada registro, se agrega automáticamente un atributo de tipo entero a la clase de configuración de Simics generada a partir del modelo de dispositivo.
También existen divisiones de un registro en campos o fields a nivel de bits. (por ejemplo: los tres bits más bajos podrían ser un código de estado, los siguientes seis bits podrían ser un conjunto de banderas, y el resto de los bits está reservado) o se puede acceder por separado, tanto para lectura como para escritura; similarmente los campos de un registro no pueden superponerse y solo puede aparecer como parte de un registro. Cada campo está definido para corresponder a un rango de bits del registro contenedor. El valor de un campo se almacena en los bits correspondientes del registro contenedor almacenamiento y para acceder al valor de un registro o campo se deben utilizar métodos setters y getters. El comportamiento de lectura y escritura se controla mediante la creación de instancias de plantillas. Cabe aclarar que si un registro con campos crea una instancia de una plantilla de lectura o escritura, entonces el registro usa ese comportamiento en lugar de descender a los campos.

Banco de registros

Se entiende como una abstracción utilizada para agrupar registros y hacer que estos conjuntos sean más accesibles colocándolos en un espacio de direcciones. También se puede utilizar como un puerto de interfaz, normalmente para la comunicación mapeada en memoria a través de interfaces io_memory. Para que un banco de registros se asigne a un espacio de memoria de Simics, debe tener un nombre o el parámetro de función debe establecerse en un número entero no negativo que sea único dentro del dispositivo. 
Los bancos implementan las interfaces register_view y register_view_read_only que permiten acceso indexado a registros. Es posible definir matrices de bancos para modelar una fila de similares pero externamente serían diferentes bancos mapeados, los elementos de estas matrices normalmente se mapean en la memoria de Simics y los espacios por sus nombres (puertos) e índices. La clase de banco es una subclase de grupo y solo puede aparecer como parte de un dispositivo. Por ejemplo:

![](https://github.com/ECCIUCRLQ/simics/blob/main/Captura%20de%20pantalla%202021-07-27%20182130.png)

Hecho por Jorim Wilson.