El segundo paso para crear una prueba nueva es agregarla al formulario de creación o configuración del simulador en Moodle.
Para ello se debe editar el archivo "mod_form.php" que se encuentra en la raíz del proyecto.

El primero paso que se debe hacer de forma obligatoria es agregar la prueba a la lista de pruebas disponibles en el formulario.
![pruebas disponibles](https://user-images.githubusercontent.com/30818940/102820049-5d646680-43b3-11eb-898a-276792489c0f.png)

Para ello se debe agregar la prueba al arreglo `$pruebas2`. Este arreglo consiste en pares `x => y`. `x` es el nombre de la prueba (debe ser el mismo usado para [agregar la prueba a la base de datos](Agregar-prueba-a-la-base-de-datos)). `y` es el label que se muestra en el seleccionador de pruebas y en la sección de pruebas disponibles del formulario.

![pruebas2](https://user-images.githubusercontent.com/30818940/102821176-62c2b080-43b5-11eb-94c0-f370bb4b2cc1.png)

***

Opcionalmente, se pueden configurar cosas de la prueba en el formulario (como errores). Para ello se debe agregar una sección para las configuraciones de la prueba.

![Configs](https://user-images.githubusercontent.com/30818940/102826162-e1701b80-43be-11eb-9f81-75582e2a6a29.png)

Para el header de la sección se debe agregar lo siguiente:

`$mform->addElement('header', 'nombre_del_header', get_string('nombre_del_header', 'mod_mamografsim'));`

El texto del header es el obtenido con `get_string('nombre_del_header', 'mod_mamografsim')` (Ver [lang/en/mamografsim.php](lang\en\mamografsim.php))

Luego se deben agregar los elementos del formulario. (Ej. Select).
Para ello leer [Moodle form definition](https://docs.moodle.org/dev/lib/formslib.php_Form_Definition#Use_Fieldsets_to_group_Form_Elements).
Para más información sobre agregar errores leer [Agregar errores](Agregar-errores).