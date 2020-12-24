El simulador de mamógrafos es una forma de realizar pruebas de calidad sobre equipos defectuosos o en buen estado sin la necesidad de requerir varios ejemplares con las fallas a evaluar.

La primera interfaz que se muestra al ejecutar una instancia del plugin, es la del selector de pruebas. En esta, el usuario puede revisar las distintas pruebas disponibles en el simulador al hacer click en los botones anterior y siguiente. Para seleccionar una prueba, debe hacer click en el cuadro que contiene el nombre:

![Simulador de Pruebas](https://user-images.githubusercontent.com/21973732/102793014-0301e080-4388-11eb-9ae3-b37604179c34.png)

 A continuación, se muestra cómo se ve una instancia del simulador:

![Imagen del Simulador](https://user-images.githubusercontent.com/21973732/102795485-a3a5cf80-438b-11eb-88db-1e3bc7a4d66f.png)

Se puede observar que la interfaz se divide en 5 secciones:
- [**Pasos de la Prueba**](#pasos-de-la-prueba) 
- [**Panel de Control del Mamógrafo**](#panel-de-control-del-mamógrafo)
- [**Vista del mamógrafo**](#vista-del-mamógrafo)
- [**Herramientas**](#herramientas)
- [**Resultados**](#resultados)

Además, existen botones que abren otras interfaces y/o no corresponden a las secciones anteriores:
- **Volver**: Regresar a la selección de pruebas.
- **Ver más Herramientas**: Despliega el conjunto completo de herramientas disponibles.
- **Hoja de Resultados**: Abrir la plantilla para ingresar los resultados obtenidos.
- [**Vista Superior Receptor de Mama**](#Vista-Superior-Receptor-de-Mama): Permite posicionar ciertas herramientas sobre el plato receptor.

***

## __Secciones__

### Pasos de la prueba

Esta sección describe los pasos que debe seguir el usuario para completar la prueba. Notar que estos pasos están adaptados al simulador respecto a los pasos originales que un/una profesional debe seguir en un contexto real.

Bajo el texto, se encuentran dos botones que permiten avanzar y retroceder en los pasos libremente. Además, permite realizar *scroll* para bajar o subir dentro de la sección si es que el texto que describe el paso es muy extenso.

![Pasos de la Prueba](https://user-images.githubusercontent.com/21973732/102796556-37c46680-438d-11eb-9c59-230d5317780f.png)

### Panel de Control del Mamógrafo

Esta sección permite manipular los parámetros principales del mamógrafo, y realizar el disparo de radiación. Estos parámetros son importantes tanto para la prueba de Rendimiento (cálculo del Kerma), como para la de calidad de imagen, y en general, para cualquier prueba que requiera que el mamógrafo emita radiación. 


![Panel de control](https://user-images.githubusercontent.com/21973732/102798476-ed90b480-438f-11eb-88a3-ecff0f60d606.png)

Desglosando los parámetros de la imagen en orden:
- **kV**: *kilo Volt*. Rango: entre 22 y 35.
- **mAs**: *mili Ampere segundo*. Rango: entre 10 y 200.
- **Mode**: Determina el modo o configuración del disparo. Actualmente, no tienen mayor funcionalidad, salvo el modo *Auto Time* que deshabilita el input de **mAs** y le asigna un valor por defecto.
- **Filter y Anode**: Permite seleccionar el filtro y ánodo a usar. Importante para el cálculo del kerma en la prueba de Rendimiento.

### Vista del Mamógrafo

Está vista muestra el mamógrafo en su estado actual. Si hay alguna herramienta en uso, esta se muestra aquí. En el visor de la máquina se puede observar la fuerza ejercida y la altura del compresor. Estos valores son los medidos por el equipo y no son necesariamente los valores reales.

![Mamografo](https://user-images.githubusercontent.com/21973732/102802294-3008c000-4395-11eb-8433-fb5c0df4eeb7.png)

Hay dos elementos que son interactivos en la vista: los pedales que se ven en la parte inferior y las perillas que se resaltan en la siguiente imagen.

![Perillas](https://user-images.githubusercontent.com/22508602/102816611-17a49f80-43ad-11eb-8c5d-74f2a42f0682.png)

Ambos sirven para subir o bajar el compresor. Los pedales corresponden al movimiento automático y las perillas al movimiento manual.

### Herramientas

Aquí es donde se seleccionan las herramientas a usar sobre el mamógrafo. Al hacer click en un botón, la herramienta correspondiente se coloca en el lugar adecuado.

![Herramientas](https://user-images.githubusercontent.com/22508602/102821154-5a6a7580-43b5-11eb-9279-6afb576627a5.png)

El botón **Ver más herramientas** abre una interfaz de herramientas expandida, para poder ver todas las herramientas disponibles en una vista más grande.

![Herramientas expandidas](https://user-images.githubusercontent.com/22508602/102827092-b25aa980-43c0-11eb-865c-ec87858a37b0.jpg)

Notar que algunas herramientas requieren ser posicionadas de manera particular; estas, modificarán la vista del mamógrafo, incluyendo un botón adicional con nombre "Ver Mesa" que permitirá posicionar la herramienta de forma adecuada en otra [interfaz](#Vista-Superior-Receptor-de-Mama). 

![Botón Ver Mesa](https://user-images.githubusercontent.com/21973732/102896330-f8f1e780-4444-11eb-9eaa-1c0998b10bcb.jpg)

### Resultados

En esta sección se muestran los resultados de las distintas interacciones del mamógrafo y sus herramientas Por ejemplo, la balanza mostrará la fuerza de compresión que se mide.

![Resultados](https://user-images.githubusercontent.com/22508602/103091261-5f584080-45d2-11eb-83cc-ce2915061953.png)

El botón **Hoja de Resultados** muestra la plantilla de resultados que se debe rellenar con los valores obtenidos al ir realizando la prueba. Se puede leer más en profundidad sobre esta [aquí](Plantilla-de-resultados)

![Plantilla Resultados](https://user-images.githubusercontent.com/22508602/102828519-b805be80-43c3-11eb-82b2-620f2462b461.jpg)

***

## __Vistas contextuales__

###  Vista Superior Receptor de Mama

Esta interfaz solo se encuentra disponible para ciertas interacciones de herramientas-mamógrafo. Aquí, el usuario debe arrastrar el objeto dispuesto al costado derecho, a alguna de las posiciones delimitadas.

![Vista top fantoma](https://user-images.githubusercontent.com/21973732/102897403-b29d8800-4446-11eb-9c2b-c588ceba264d.png)

![Vista top detector](https://user-images.githubusercontent.com/21973732/102897451-c6e18500-4446-11eb-884d-bcdb8fbb262f.png)

La herramienta solo se puede usar correctamente si la posición escogida es la correcta, según los pasos indicados en la sección de Pasos de la prueba. Esto puede comprobarse presionando el botón "Verificar Posición". A continuación, se pueden ver los mensajes asociados.

![correcta](https://user-images.githubusercontent.com/21973732/102899462-abc44480-4449-11eb-8874-99d27a4e5862.png)

![incorrecta](https://user-images.githubusercontent.com/21973732/102899500-c26a9b80-4449-11eb-9575-57d6dac2dc03.png)