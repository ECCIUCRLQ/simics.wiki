# ¿Qué es el mapeo de direcciones?

Es la asignación de un offset a cada registro dentro de un banco, esto es necesario para poder acceder y mapear correctamente los campos, registros y bancos de un dispositivo a memoria principal cuando se inicializa y utiliza el dispositivo.

Si por ejemplo se tienen varios registros en un banco deberemos especificar el tamaño, ajustar y definir los offset según el tamaño en bytes del anterior registro. Lo anterior se puede ver como `offset siguiente = offset del registro anterior + tamaño en bytes - 1.`

# ¿Cómo se realiza el mapeo de direcciones a los registros?
El offset podemos especificarlo como un parámetro  del registro de la siguiente forma:

![](https://github.com/ECCIUCRLQ/simics/blob/main/Mapeo%20de%20direcciones%20a%20registros/Mapeado_B%C3%A1sico.PNG)

***

También se puede realizar con una sintaxis más corta de la siguiente manera, son equivalentes:

![](https://github.com/ECCIUCRLQ/simics/blob/main/Mapeo%20de%20direcciones%20a%20registros/Mapeado_Sint%C3%A1xisCorta.PNG)

***

Si el registro solo se utiliza para funciones de leer y escribir datos simples, solo es necesario incluir el tamaño deseado para dicho registro y su offset; un ejemplo genérico es el siguiente:


![](https://github.com/ECCIUCRLQ/simics/blob/main/Mapeo%20de%20direcciones%20a%20registros/Mapeo_Reg_Write-Read.PNG)


## Mapeado de un banco con varios registros

Para realizar el mapeo de las direcciones de un banco que contiene varios registros, todos del mismo tamaño, existe la posibilidad de realizar un mapeo del siguiente estilo:

![](https://github.com/ECCIUCRLQ/simics/blob/main/Mapeo%20de%20direcciones%20a%20registros/Mapeado_Banco.PNG)