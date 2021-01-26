Una de las funcionalidades que posee el [simulador](Simulador) es permitirle a sus usuarios ingresar los resultados obtenidos al realizar una prueba de control de calidad en una planilla de resultados. 

Esta funcionalidad pretende imitar la práctica real de este tipo de procedimientos, dónde se debe dejar un registro de los resultados obtenidos. También se busca que los usuarios puedan sacar conclusiones a partir de los resultados obtenidos y deban responder preguntas con respecto al estado en que se encuentra el mamógrafo simulado. Finalmente, dadas las respuestas que ingresa el usuario, y el estado con el que se configuró el mamógrafo se le entrega una retroalimentación al usuario, para que pueda comprender de mejor forma como se realiza la prueba en cuestión.

Dado que cada prueba de control de calidad es diferente, se generó una planilla de resultados para cada una de las pruebas desarrolladas. La definición específica de cada una de estas se explica con mayor detalle [aquí](plantilla_prueba_*.html).

El manejo del contenido y las funcionalidades que posee cada planilla de resultados generada se especifican según prueba en los siguientes enlaces: [Rendimiento: Repetibilidad y Linealidad](plantilla-rendimiento.js) y [Control de Calidad de un Objeto de Prueba y Artefactos en el Receptor de Imagen](plantilla-imagen.js).

La generación de retroalimentación y las configuraciones necesarias para que esta se observe en pantalla se encuentran especificadas [aquí](plantillas.js).

Además, esta plantilla se puede desplegar en una ventana aparte del navegador, para facilitar la realización de las pruebas. Para ello, se debe clickear el botón verde de la esquina superior derecha con el texto "Desplegar plantilla".




