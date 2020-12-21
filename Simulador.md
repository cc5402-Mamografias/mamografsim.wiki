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
- **Ayuda**: Ver material guía para usar el simulador (actualmente no implementado).
- **Ver más Herramientas**: Despliega el conjunto completo de herramientas disponibles.
- **Hoja de Resultados**: Abrir la plantilla para ingresar los resultados obtenidos.

***

### Pasos de la prueba

Esta sección describe los pasos que debe seguir el usuario para completar la prueba. Notar que estos pasos están adaptados al simulador respecto a los pasos originales que un/una profesional debe seguir en un contexto real.

Bajo el texto, se encuentran dos botones que permiten avanzar y retroceder en los pasos libremente. Además, permite realizar *scroll* para bajar o subir dentro de la sección si es que el texto que describe el paso es muy extenso.

![Pasos de la Prueba](https://user-images.githubusercontent.com/21973732/102796556-37c46680-438d-11eb-9c59-230d5317780f.png)

***

### Panel de Control del Mamógrafo

Esta sección permite manipular los parámetros principales del mamógrafo, y realizar el disparo de radiación. Estos parámetros son importantes tanto para la prueba de Rendimiento (cálculo del Kerma), como para la de calidad de imagen, y en general, para cualquier prueba que requiera que el mamógrafo emita radiación. 


![Panel de control](https://user-images.githubusercontent.com/21973732/102798476-ed90b480-438f-11eb-88a3-ecff0f60d606.png)

Desglosando los parámetros de la imagen en orden:
- **kV**: *kilo Volt*. Rango: entre 22 y 35.
- **mAs**: *mili Ampere segundo*. Rango: entre 10 y 200.
- **Mode**: Determina el modo o configuración del disparo. Actualmente, no tienen mayor funcionalidad, salvo el modo *Auto Time* que deshabilita el input de **mAs** y le asigna un valor por defecto.
- **Filter y Anode**: Permite seleccionar el filtro y ánodo a usar. Importante para el cálculo del kerma en la prueba de Rendimiento.

***

### Vista del Mamógrafo

![Mamografo](https://user-images.githubusercontent.com/21973732/102802294-3008c000-4395-11eb-8433-fb5c0df4eeb7.png)

***

### Herramientas

***

### Resultados