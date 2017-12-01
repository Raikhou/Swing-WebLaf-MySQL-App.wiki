# Welcome to the Swing-WebLaf-MySQL-App wiki!

Este proyecto usa código java "puro" utilizando Swing, la única librería usada es WebLaf https://github.com/mgarin/weblaf - http://weblookandfeel.com/

### 1. Configurar proyecto con MySQL o MariaDB:

* El archivo de BackUp se hizo con la herramienta HeidiSQL, ejecutar el archivo **bgestor.sql** para restaurar la base de datos. Enlace: https://mega.nz/#!JgFhRBhb!us7nOzyMaXRlh4DB-nJLn8hUAicyvPlxiW4IyLIfUBY
* Ubicar el archivo de conexión en el **src** del proyecto: **src/conexion/clsConexionDS.java**
* Edite o configure los datos de conexión.

![](http://i65.tinypic.com/k36otd.png)

### 2. Información por defecto:

* Las tablas necesarias para trabajar con el sistema son: **metodologia, entregable, etapa, solicitud** y usuario; el sistema no hace mantenimiento a estas, solo las consulta, estas tablas ya cuentan con información por defecto.

![](http://i67.tinypic.com/k19rp1.png)

### 2. Estructura del proyecto:

Se trató de crear una estructura organizada con paquetes nombrados de acuerdo al tipo de archivos que contendrán. Si usted tiene alguna sugerencia como el uso de estándares como Maven, Gradle etc. U otros personales, Bienvenidos sean.

También se hizo en la mayoría de lo posible, usar una estandarización del código manteniendo un orden para que sea legible de forma sencilla. 

Así tenemos a los siguientes paquetes: _(Item descriptions coming soon :v)_

* accesodatos (Data Access Object)
* conexion
* global
* principal
* recursos
* reportes
* transferenciacontroles
* transferenciadatos (Data Transfer Object)
* vistacontrol


