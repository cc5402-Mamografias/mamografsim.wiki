Cada prueba dentro del simulador tendrá un archivo html que contendrá los [pasos de la prueba](html-pasos), y otro archivo con la [plantilla de la prueba](html-plantillas). Estos deben ser guardados con los nombres `pasos_prueba_*.html` dentro de la carpeta `pasos` y `plantilla_prueba_*.html` dentro de la carpeta `plantillas` respectivamente, donde * corresponde al nombre identificador de la prueba dentro de la base de datos. (ejemplo: para la prueba de rendimiento, el nombre de la prueba en la base de datos es `rendimiento`, por lo que los archivos relacionados se llamarían `pasos_prueba_rendimiento.html` y `plantilla_prueba_rendimiento.html`.

## Pasos

El método _cargarPrueba_ dentro de [main.js](main.js) se encarga de cargar los archivos html de la carpeta `pasos`.

## Plantilla

El método _cargarPrueba_ dentro de [main.js](main.js) se encarga de cargar los archivos html de la carpeta `plantillas`. 

Adicionalmente, se debe agregar una clase al archivo `plantillas.js` que herede de la clase PlantillaAbstracta, donde se deben setear las configuraciones deseadas de la plantilla. Esta clase debe generar un objeto en [main.js](main.js) dentro del metodo _selector_, que se debe guardar dentro del diccionario `plantilla_prueba`.

Si la plantilla requiere que incluya valores que se puedan calcular automáticamente de forma dinámica (como en la prueba de rendimiento), lo recomendable es crear un modulo `plantilla-*.js` que contenga los métodos que se deseen (ejemplo: `plantilla-rendimiento.js`).