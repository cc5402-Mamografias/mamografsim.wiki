En esta página se explica el funcionamiento general del simulador (en cuanto a sus componentes de javascript + html). 

Para entender el funcionamiento del código dividimos los módulos en 4 secciones principales.

- **El módulo principal** corresponde a un único módulo JS main.js. Este módulo inicializa el simulador completo, conecta todos los módulos y se encarga de controlar el flujo de acciones.
- **Módulos core:** Corresponden a los módulos que simulan alguna componente física del simulador.
- **Módulos de interfaz/layout:** Corresponden a módulos de creación y manejo de interfaces, manejan eventos e interacción con el usuario. 
- **Módulos Auxiliares.** 


A continuación se muestra un diagrama de los diferentes módulos y sus interacciones (imports).

![Diagrama General](https://user-images.githubusercontent.com/22508602/102940796-e51fa300-448f-11eb-896c-a7e59c3618f8.png)

### Módulo Main

El módulo main.js es el módulo principal, este es invocado al ingresar a una instancia del simulador, se encarga de inicializar todos los módulos, conectarlos y de manejar el flujo de control del simulador. 

El simulador no funciona con un loop periódico (como lo hacen generalmente los juegos), tiene un comportamiento completamente asincrónico basado en los eventos que genera la interacción con el usuario, esto se logra con un método principal en el módulo main *actualizar*, este método ordena la actualización de los diferentes módulos del sistema dado la interacción de un módulo. Por ejemplo: Al hacer click sobre un pedal del mamógrafo, este actualiza la altura del compresor, y luego se invoca actualizar para que actualice a las herramientas de la nueva altura (para que estás detecten si están siendo presionadas) y para que se dibuje el nuevo estado del mamógrafo en el canvas (a través de vista.js)

También es importante notar que hay componentes que determinan ciertas interacciones sin pasar por actualizar, por ejemplo en el selector de pruebas, o dentro de ciertas interfaces como el selector de plantillas, en general hay módulos que no requieren la actualización de todo el sistema y estos contienen un control propio. 

Para una descripción detallada ver la documentación del módulo y sus métodos [main.js](main.js)

### Componentes Core.

Consideramos componentes core a componentes que simulan un aspecto físico de un mamógrafo. Estos corresponde a: 
-  [maquina.js](maquina.js): Simula el mamógrafo propiamente tal.
-  [habitacion.js](habitacion.js): Simula la habitación en la que se encuentra el mamógrafo. 
-  [herramientas.js](herramientas.js): Simula las diferentes herramientas utilizadas en control de calidad. 
-  [pedal.js](pedal.js): Simula los pedales del mamógrafo.

### Componentes de Interfaz / Layout.

Consideramos componentes de interfaz a los componentes que interactúan con el usuario y/o manejan interfaces auxiliares a la vista principal. Estos módulos corresponden a: 

- [botones-pasos.js](botones-pasos.js): Funciones para controlar el panel de pasos.
- [control-panel.js](control-panel.js): Funciones para controlar el panel de control
- [drag-drop-receptor](drag-drop-receptor)(drag-drop-receptor.js): Funciones para el drag and drop en la vista top-down
- [panel-resultados.js](panel-resultados.js): Funciones para controlar el panel de resultados.
- [plantillas.js)](plantillas.js): Funciones para controlar las plantillas. 
- [visor-imagen.js](visor-imagen.js): Controla el visualizar una imagen tomada por el mamógrafo. 
- [vista-top-down](vista-top-down.js): Controla la vista desde arriba del plato del mamógrafo.
- [vista.js](vista.js): Funciones para dibujar la interfaz en el canvas.


### Componentes Auxiliares. 
- [valor-errores.js](valor-errores.js): Conecta los errores fijados para la instancia del simulador. 
- [utils.js](utils.js)


### Nota: 

Hay algunos refactor deseables que no se alcanzaron a aplicar, revisar en [Cambios propuestos](Bugs-conocidos-y-cambios-propuestos)