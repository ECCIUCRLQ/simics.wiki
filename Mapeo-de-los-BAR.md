# ¿Por qué debemos mapear los BAR?
Es importante mapear los BAR que utilizaremos en nuestro dispositivo para que el driver entienda la dirección de memoria a la que se debe dirigir al realizar las acciones y poder tener control dentro de los elementos de nuestro dispositivo.
# Pasos para mapear los BAR
## Dentro del DML

### Definiendo los BAR
Dentro del banco `pci_config` tendremos un pram llamado base_adress_registers en el cual se deben escribir todos los BAR que se utilizarán en el dispositivo, para este ejemplo se definirán 5 BARS (del 0 al 4), sin embargo, usted debe definir únicamente los que se utilizará

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen1.png)

El formato para definirlo es el siguiente `base_adress_n` donde n es el número de BAR.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen2.png)

En el mismo banco `pci_config` se encuentran las definiciones a los registros BAR, que precisamente tienen (y deben) el mismo nombre que la definición que se acaba de realizar.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen3.png)

Para cada uno de los BAR actualmente tienen el argumento no_base_adress_32 que indican que son BAR no activos de 32 bits, así que se cambiarán los BAR que sí serán utilizados por memory_base_adress_32 para definir un BAR de Memoria de 32 bits.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen4.png)

También puede definir los siguientes tipos de BAR:
* memory_base_address_64: Define un BAR de Memoria de 64 bits
* io_base_address: Define un BAR de Entrada y Salida de 32 bits
* no_base_address_32: Define un BAR inactivo de 32 bits
* no_base_address_64: Define un BAR inactivo de 64 bits

Para más información consulte la sección 20.3.3 del Model Builder User´s Guide.

Una vez definidos los BAR se debe asignar el número de función para ello utilizamos la instucción `param map func = `, para este caso se asignará el mismo número de BAR como map_func, sin embargo, esto no es estrictamente necesario y puede utilizar cualquier valor

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen5.png)

### Asignando los BAR a los bancos de registros

Cada banco de registros debe tener un número de función único que debe coincidir con el parámetro map_func de los BAR. Este valor se define con la instrucción `param function =`

En el siguiente ejemplo se puede comprobar que en la línea 73 el banco de registros llamado reg se está asociando al número de función 1, que corresponde al map_func del BAR0, por lo tanto, este banco estará asociado al BAR0.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen6.png)

Como otro ejemplo, se tiene el siguiente banco de registros asociado al número de función 4 y, por lo tanto, al BAR4. Recuerde que este número de función puede tomar cualquier valor y no necesariamente el número del BAR. Lo único importante es que corresponda el `param map_func` del BAR con el `param function` del banco. 

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen7.png)

## Dentro del Driver

En la estructura del dispositivo pci creada en el driver se definen los BAR que se utilizarán de la siguiente forma:
`void __iomem *bar#_base_addr` donde el # es el número de bar definido, en estas variables será donde se almacene la dirección de memoria en la que se encuentran los BAR.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen8.png)

Finalmente, dentro del probe del driver se prepara al dispositivo para recibir los BAR con las siguientes instrucciones

`bar = pci_select_bars(pdev, IORESOURCE_MEM);`

`err = pci_enable_device_mem(pdev);`

`pci_set_master(pdev);`

`err = pci_request_regions(pdev, MY_DRIVER);`


Puede validar que estas instrucciones no generen errores con el valor retornado por bar y err.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen9.png)

Finalmente se mapean los bar utilizando la instrucción `pci_ioremap_bar`

El retorno de esta función se le asigna a las variables creadas en la estructura anteriormente. Se deben agregar dos argumentos, el primero será el dispositivo pci creado y el segundo el número de BAR que se está mapeando.

![](https://raw.githubusercontent.com/ECCIUCRLQ/simics/main/Mapeo%20de%20los%20BAR/Imagen10.png)

¡Ya se han mapeado los BAR! Ahora puede utilizar el valor dentro de las variables bar#_base_addr para referirse a la primera posición del banco al que está asociado el BAR, utilice offsets para recorrer todo el banco. Por ejemplo, para referirnos a la primera posición del banco asociado al BAR4 se utilizará la variable llamada `pci_device.bar4_base_addr`. Recuerde que el `pci_device.` es porque la variable se encuentra dentro de la estructura llamada `pci_device`.

Si desea conocer más del mapeo de BAR en el driver, puede observar el ejemplo brindado por Simics en el Simics training o visitar el blog de [Oleg Kutkov](https://olegkutkov.me/author/oleg_kutkov/) en el que realiza un ejemplo básico de driver PCI en Linux y mapea algunos BAR en el siguiente enlace: [https://olegkutkov.me/2021/01/07/writing-a-pci-device-driver-for-linux/](https://olegkutkov.me/2021/01/07/writing-a-pci-device-driver-for-linux/)


# Referencias
Kutkov, O. (7 de enero de 2021). Writing a PCI device driver for Linux. _Oleg Kutkov personal blog_. Recuperado de: [https://olegkutkov.me/2021/01/07/writing-a-pci-device-driver-for-linux/](https://olegkutkov.me/2021/01/07/writing-a-pci-device-driver-for-linux/)