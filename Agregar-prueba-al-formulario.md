El segundo paso para crear una prueba nueva es agregarla al formulario de creación o configuración del simulador en Moodle.
Para ello se debe editar el archivo "mod_form.php" que se encuentra en la raíz del proyecto.

El primero paso que se debe hacer de forma obligatoria es agregar la prueba a la lista de pruebas disponibles en el formulario.
![pruebas disponibles](https://user-images.githubusercontent.com/30818940/102820049-5d646680-43b3-11eb-898a-276792489c0f.png)

Para ello se debe agregar la prueba al arreglo "$pruebas2". Este arreglo consiste en pares x => y. "x" es el nombre de la prueba (debe ser el mismo usado para [agregar la prueba a la base de datos](Agregar-prueba-a-la-base-de-datos))