Archivo con las clases que representan las distintas herramientas que se pueden utilizar en el mamógrafo. A continuación se detallan algunas clases que merecen mención.

### AbstractTool

Es la base para el resto de herramientas y define los métodos que estas poseen.

INDICAR INTERFAZ DE HERRAMIENTA

### BaseNula

Representa la ausencia de herramienta en el mamógrafo.

### Fantoma

Fantoma con objeto de contraste para realizar la prueba de imagen.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener una imagen del objeto de contraste. El request se hace a la dirección que indica la variable `pykerma_server`.

### DetectRad

Detector de radiación para la prueba de rendimiento y linealidad.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener el valor del kerma en el aire. El request se hace a la dirección que indica la variable `pykerma_server`.
