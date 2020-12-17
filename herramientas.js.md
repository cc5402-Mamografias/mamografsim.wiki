Archivo con las clases que representan las distintas herramientas que se pueden utilizar en el mamógrafo. A continuación se detallan algunas clases que merecen mención.

### AbstractTool

Es la base para el resto de herramientas y define los métodos que estas poseen. La interfaz definida por esta clase es la siguiente:
- `actualizar(estado)`: recibe el estado del [mamógrafo](maquina.js) y hace los cambios correspondientes en la herramienta (ej: guardar fuerza ejercida).
- `dibujar()`: dibuja la herramienta en la vista del mamógrafo.
- `getResultado()`: entrega la información a mostrar en el recuadro de resultados del simulador.
- `getTipo()`: entrega un string que identifica la clase.
- `getAltura()`: entrega la altura que ocupa la herramienta en el mamógrafo.

### BaseNula

Representa la ausencia de herramienta en el mamógrafo.

### Fantoma

Fantoma con objeto de contraste para realizar la prueba de imagen.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener una imagen del objeto de contraste. El request se hace a la dirección que indica la variable `pykerma_server`.

### DetectRad

Detector de radiación para la prueba de rendimiento y linealidad.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener el valor del kerma en el aire. El request se hace a la dirección que indica la variable `pykerma_server`.
