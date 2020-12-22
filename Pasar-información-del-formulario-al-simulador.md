El tercer paso para crear una prueba es pasar la información del formulario al simulador. Esto incluye saber si el simulador debe mostrar la prueba en el seleccionador de pruebas y si tendrá errores relacionados a ella.

Para ello se debe editar el archivo `view.php` presente en la raíz del proyecto.

Este archivo se encarga de administrar lo que Moodle muestra al cargar el modulo, en este caso se muestra el html del simulador, `interfaces.html`.

Además este archivo se encarga de inicializar los archivos js necesarios. Esto incluye el archivo `main.js`. Este archivo es el encargado de inicializar el simulador y es el archivo al que hay que pasarle la información del formulario.

