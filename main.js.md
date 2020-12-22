Archivo principal del simulador encargado de iniciar y operar el simulador.

## __Clase Main__

Clase que actúa de controlador del simulador. Contiene el [mamógrafo](maquina.js), las [herramientas](herramientas.js) y los [elementos interactivos](utils.js) del mamógrafo. Además se encarga de crear los botones de selección para cada herramienta.

Actúa como intermediario entre las acciones del usuario y el mamógrafo.

### Método constructor

Recibe los errores con los que se ha configurado el simulador y crea el mamógrafo con los valores adecuados. Para traducir los errores en valores, se  utiliza `getError` del archivo [valor-errores](valor-errores.js). También instancia las clases de herramientas, crea un par de [pedales](pedal.js) y un par de [perillas](utils.js). Por último, crea los botones necesarios para seleccionar las herramientas.

### Método actualizar

Se llama cuando hay un cambio en el mamógrafo. Redibuja la vista del mamógrafo, actualiza la posición de las perillas y los resultados que entrega la herramienta.

## __Otras funciones__

Otro código que es necesario para iniciar el simulador.

### Función init

Instancia la clase Main y preconfigura elementos del HTML para que llamen a las funciones apropiadas.

### Función selector

Crea la selección de prueba, interfaz que se muestra antes de iniciar el simulador, que cargará y mostrará la plantilla de resultados y los pasos que correspondan.

### Función show_mesa

Muestra la mesa del mamógrafo. Esto es necesario para colocar elementos en la posición adecuada en las pruebas de rendimiento y de imagen.

### Función crearHerramButton

Función auxiliar para crear y agregar un botón de selección de herramienta a la [sección correspondiente de la interfaz](Simulador#herramientas).

### Función cargarPrueba

Carga la plantilla de resultados y los pasos de la prueba seleccionada.