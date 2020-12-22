El tercer paso para crear una prueba es pasar la información del formulario al simulador. Esto incluye saber si el simulador debe mostrar la prueba en el seleccionador de pruebas y si tendrá errores relacionados a ella.

Para ello se debe editar el archivo `view.php` presente en la raíz del proyecto.

***

El archivo `view.php` se encarga de administrar lo que Moodle muestra al cargar el modulo, en este caso se muestra el html del simulador, `interfaces.html`.

Además este archivo se encarga de inicializar los archivos js necesarios. Esto incluye el archivo `main.js`. Este archivo es el encargado de inicializar el simulador y es el archivo al que hay que pasar la información del formulario.


***
La información que se debe pasar de forma obligatoria es si la prueba fue seleccionada en el formulario o no y el label de la prueba.
### Obtener información obligatoria sobre las pruebas
![pruebas](https://user-images.githubusercontent.com/30818940/102931780-c44e5200-447d-11eb-8669-af496da995b7.png)

Como se muestra en la imagen, la forma de hacer esto es primero guardando la información en variables.

Si la prueba fue seleccionada se obtiene de la siguiente forma:

`$nombre_de_la_prueba = $moduleinstance->nombre_de_la_prueba;`

El label de la prueba se obtiene de la siguiente forma:

`$nombre_de_la_prueba_label = $moduleinstance->nombre_de_la_prueba_label;`
### Obtener información extra
De la misma forma, se puede obtener información extra sobre la prueba que se haya agregado al formulario. Por ejemplo, para obtener los errores de las pruebas:

![errores](https://user-images.githubusercontent.com/30818940/102934242-856ecb00-4482-11eb-9fca-7d40f3ec38f0.png)

El nombre de cada error se [configura en el formulario](Agregar-prueba-al-formulario).
### Inicializar simulador

Una vez obtenida toda la información necesaria, guardada en variables. Se debe inicializar el simulador con ellas.

![init](https://user-images.githubusercontent.com/30818940/102937693-7fc8b380-4489-11eb-8e02-279073f7e791.png)

Esto se hace con la función `$PAGE->requires->js_call_amd('archivo_js','función',args);`.
La función recibe el archivo a cargar, la función que llama y un arreglo de argumentos con los que la llama. En este caso cargamos el archivo `main.js`, llamamos a la función `init` y le damos un arreglo con la siguiente estructura:

`array(arreglo_info_extra, arreglo_info_obligatoria);`.

En el arreglo de información extra se guardan arreglos con dos valores. El primero corresponde al nombre de la variable con la que se accede al valor en Javascript. El segundo es la variable que contiene la información deseada.

El arreglo de información obligatoria también contiene arreglos con dos valores. El primero corresponde ala variable que dice si la prueba se muestra en el simulador (debería llamarse igual que la prueba). El segundo contiene la variable que contiene al label de la prueba (debería llamarse igual que la prueba + `_label`.

Con esto el simulador ya tiene la información obtenida del formulario sobre la nueva prueba.