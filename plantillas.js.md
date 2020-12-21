Archivo con las clases que representan a las diferentes plantillas existentes (una por prueba). El objetivo principal de estas clases es poder configurar el feedback que se le entregará al usuario dependiendo de lo que ingrese en la plantilla de resultados.
### PlantillaAbstracta
Es la base para el resto de plantillas y define los métodos que estas poseen. La interfaz definida por esta clase es la siguiente:
- `constructor(errors)`: recibe los errores del [mamógrafo](maquina.js). Los valores se cambian a los _strings_ "Sí" o "No", dependiendo de si el error es bajo como para pasar una prueba o no, respectivamente.
- `setFeedback()`: Configura