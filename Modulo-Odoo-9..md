###[Modulo Odoo 9.](https://www.odoo.com/documentation/9.0/howtos/backend.html)
    Pasos realizados por mí, siguiendo el tutorial.
    Cada paso detallado a continuación, se corresponde a un commit hecho. 
    Para más información, ver los commits del proyecto.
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
