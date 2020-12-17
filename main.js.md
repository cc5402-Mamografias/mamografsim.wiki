Archivo principal del simulador encargado de iniciar y operar el simulador. A continuación se mencionan elementos importantes de este archivo.

### Clase Main

Contiene el [mamógrafo](maquina.js), las [herramientas](herramientas.js) y los [elementos interactivos](Pedales%20y%20Perillas) del mamógrafo. Además se encarga de crear los botones de selección para cada herramienta.

Actúa como intermediario entre las acciones del usuario y el mamógrafo.

### Función selector

Crea la selección de prueba, necesaria para saber que plantilla de resultados y que pasos se deben cargar y mostrar.

### Función cargarPrueba

Carga la plantilla de resultados y los pasos de la prueba seleccionada.