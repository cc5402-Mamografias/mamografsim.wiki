Archivo principal del simulador encargado de iniciar y operar el simulador.

## __Clase Main__

Clase que actúa de controlador del simulador. Contiene el [mamógrafo](maquina.js), las [herramientas](herramientas.js) y los [elementos interactivos](utils.js) del mamógrafo. Además se encarga de crear los botones de selección para cada herramienta.

Actúa como intermediario entre las acciones del usuario y el mamógrafo.

### Método constructor

Recibe los errores con los que se ha configurado el simulador y crea el mamógrafo con los valores adecuados. Para traducir los errores en valores, se  utiliza `getError` del archivo [valor-errores](valor-errores.js). También instancia las clases de herramientas, crea un par de [pedales](pedal.js) y un par de [perillas](utils.js). Por último, crea los botones necesarios para seleccionar las herramientas.

### Método actualizar

Se llama cuando hay un cambio en el mamógrafo. Redibuja la vista del mamógrafo, actualiza la posición de las perillas y los resultados que entrega la herramienta.

### Método getMamografo

Retorna el mamógrafo (maquina) definido en el constructor.

### Método onClickTool

Asocia el botón de la herramienta, creado mediante el método [crearHerramButton](#Función-crearHerramButton), con la función de asignar la herramienta respectiva al mamógrafo o la habitación, usando el método [setHerramienta](https://github.com/cc5402-Mamografias/mamografsim/wiki/maquina.js#setherramientaherram-addon--false) de [maquina.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/maquina.js). 

### Método onCanvasClick

Se ejecuta cada vez que hay un click en el canvas, para asegurar de que efectivamente se realizó el click. También se encarga de llamar a la función *on_click()* del elemento clickeado si es que corresponde. 

### Método onMouseMove

Modifica el cursor del mouse para desplegar un ícono distinto al puntero, sobre aquellos elementos del mamógrafo con los que se puede interactuar. 

### Método releaseCanvasClick

Se ejecuta al liberar el click dentro del canvas. También se encarga de llamar a la función *on_release()* del elemento desclickeado si es que corresponde, actualizando el mamógrafo. 

## Inicializador

### Función init

Instancia la clase Main y preconfigura elementos del HTML para que llamen a las funciones apropiadas.

### Función selector

Crea la selección de prueba, interfaz que se muestra antes de iniciar el simulador, que cargará y mostrará la plantilla de resultados y los pasos que correspondan.

## __Otras funciones__

Otro código que es necesario para ejecutar el simulador. Algunas de estas funciones perfectamente pueden moverse a otros archivos para no sobrecargar de funciones el archivo main.js.

### Funciones show_h, hide_h

Modifica el estilo del elemento html *herrams*, para mostrarlo u ocultarlo respectivamente. 

### Funciones show_p, hide_p

Modifica el estilo del elemento html *plantilla*, para mostrarlo u ocultarlo respectivamente. 

### Función show_mesa

Muestra la mesa del mamógrafo. Esto es necesario para colocar elementos en la posición adecuada en las pruebas de rendimiento y de imagen.

### Funciones show_mesa_camara, show_mesa_fantoma

Estas funciones se encargan de mostrar la interfaz de la vista superior del plato receptor del mamógrafo, para que el usuario pueda realizar el posicionamiento del detector de radiación y del objeto de contraste del fantoma respectivamente.

### Función crearHerramButton

Función auxiliar para crear y agregar un botón de selección de herramienta a la [sección correspondiente de la interfaz](Simulador#herramientas).

### Función cargarPrueba

Carga la plantilla de resultados y los pasos de la prueba seleccionada.

## Funciones exportadas

Estas funciones son utilizadas en distintos componentes del simulador.

### setear_params

Dado un conjunto de parámetros **(kV, mAs, modo, filtro, anodo)**, modifica al mamógrafo con estos. 

### disparo

Activa el mamógrafo, realizando un disparo de radiación, y luego actualiza el mamógrafo. 