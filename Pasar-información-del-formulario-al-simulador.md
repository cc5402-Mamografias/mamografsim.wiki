El tercer paso para crear una prueba es pasar la información del formulario al simulador. Esto incluye saber si el simulador debe mostrar la prueba en el seleccionador de pruebas y si tendrá errores relacionados a ella.

Para ello se debe editar el archivo `view.php` presente en la raíz del proyecto.

***

El archivo `view.php` se encarga de administrar lo que Moodle muestra al cargar el modulo, en este caso se muestra el html del simulador, `interfaces.html`.

Además este archivo se encarga de inicializar los archivos js necesarios. Esto incluye el archivo `main.js`. Este archivo es el encargado de inicializar el simulador y es el archivo al que hay que pasar la información del formulario.


***
La información que se debe pasar de forma obligatoria es si la prueba fue seleccionada en el formulario o no y el label de la prueba.
![pruebas](https://user-images.githubusercontent.com/30818940/102931780-c44e5200-447d-11eb-8669-af496da995b7.png)

Como se muestra en la imagen, la forma de hacer esto es primero guardando la información en variables.

Si la prueba fue seleccionada se obtiene de la siguiente forma:

`$nombre_de_la_prueba = $moduleinstance->nombre_de_la_prueba;`

El label de la prueba se obtiene de la siguiente forma:

`$nombre_de_la_prueba_label = $moduleinstance->nombre_de_la_prueba_label;`

De la misma forma, se puede obtener información extra sobre la prueba que se haya agregado al formulario. Por ejemplo, para obtener los errores de las pruebas:

