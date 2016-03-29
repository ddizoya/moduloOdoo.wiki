###[Modulo Odoo 9.](https://www.odoo.com/documentation/9.0/howtos/backend.html)
    Pasos realizados por mí, siguiendo el tutorial.
    Cada paso detallado a continuación, se corresponde a un commit hecho. 
    Para más información, ver los commits del proyecto.

##Introducción.
Para conectarme a Odoo, básicamente, ya con la MV instalada _(omito la explicación de la instalación)_, simplemente debemos desde NetBeans crear un proyecto en PHP, y configurar la opción de poder acceder a la MV por SFTP/SSH _(Properties > Run Configuration)_.

En esas opciones, simplemente tenemos que agregar la dirección de nuestra máquina, el puerto empleado (por defecto, el 22), y la carpeta de destino en la que se alojará nuestro módulo (/opt/odoo/addons).

De esta manera podemos hacer Upload y Download de los archivos que vamos modificando, y testeándolo una vez tenemos Odoo en ejecución (ejecutando `./odoo.py`).

En mi caso, el proyecto lo cree con el comando `./odoo.py scaffold openacademy addons`, que genera automáticamente toda la estructura del módulo, modificándola a mi antojo con la parte previa hecha por Damián.
##Pasos realizados.
* Continuamos desde el modelo trabajado por Damián.
* Creamos partner.xml, y lo agregamos a __ openerp __.py, y creamos partner.py, y lo importamos en __ init __.py
* Siguiendo el tutorial, damos forma a partner.xml y partner.py.
* Modificamos modelos.py para que instructor tenga un dominio, y que se muestren los que son instructores.
* Añadimos las categorías a la clase partner.py y a su xml.
* Hecha la parte de las dependencias donde se comprueban el % de asientos cogidos.
* Con la librería api, empleamos el api.onchange para interactuar con el user sobre posibles errores
* Añadida la parte de constrains para avisar al user de un error en el campo introducido ANTES de ser añadido a la base.
* Añadimos una SQL constraint para revisar que el nombre del curso sea único, y que título y descripción son diferentes.
* Creamos un método que permite cambiar el nombre del curso en caso de duplicados, pasando a llamarse "Copy of (nombre del curso original)".