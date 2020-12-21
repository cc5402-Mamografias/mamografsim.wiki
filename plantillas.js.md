Archivo con las clases que representan a las diferentes plantillas existentes (una por prueba). El objetivo principal de estas clases es poder configurar el feedback que se le entregará al usuario dependiendo de lo que ingrese en la plantilla de resultados.
### PlantillaAbstracta
Es la base para el resto de plantillas y define los métodos que estas poseen. La interfaz definida por esta clase es la siguiente:
- `constructor(errors)`: recibe los errores del [mamógrafo](maquina.js). Los valores se cambian a los textos que indican el comportamiento esperado del mamógrafo en el feedback.
- `setFeedback()`: Configura el modal en el que se mostrará el feedback.


### PlantillaCompresion
Representa la plantilla de resultados para la prueba **Compresión y Precisión del Espesor**.

En setFeedback se configura el botón que permite la visualización del modal y se actualizan los valores esperados para los errores correspondientes (Error de fuerza, de visor y de altura) y el texto acorde a lo que ingresa el usuario en la planilla.
### PlantillaRendimiento
Representa la plantilla de resultados para la prueba  **Rendimiento: Repetibilidad y linealidad**.

En setFeedback se configura el botón que permite la visualización del modal y se actualizan los valores esperados para los errores correspondientes (Error de rendimiento, de mAs y de linealidad) y el texto acorde a lo que ingresa el usuario en la planilla.

### PlantillaImagen
Representa la plantilla de resultados para la prueba  **Control de Calidad de un Objeto de Prueba y Artefactos en el Receptor de Imagen**.

En setFeedback se configura el botón que permite la visualización del modal y se actualizan los valores esperados para los errores correspondientes (Cantidad de ruido y lineas) y el texto acorde a lo que ingresa el usuario en la planilla. Además se toman en cuenta los valores de mAs, SDNR y VPM ingresados por el usuario, para saber si estos se encuentran dentro del rango correspondiente (este rango se indica en la planilla de resultado dentro de las condiciones base).