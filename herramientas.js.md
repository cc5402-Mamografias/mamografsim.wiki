## Descripción General
Archivo con las clases que representan las distintas herramientas que se pueden utilizar en el mamógrafo. A continuación se detallan algunas clases que merecen mención.

## Clase AbstractTool
Es la base para el resto de herramientas (clases que se describen en este archivo) y define los métodos que estas poseen. La interfaz definida por esta clase se detalla a continuación.

### actualizar(estado): 
Recibe el estado del [mamógrafo](maquina.js) y hace los cambios correspondientes en la herramienta (ej: guardar fuerza ejercida).

### dibujar(): 
Dibuja la herramienta en la vista del mamógrafo.

### getResultado(): 
Entrega la información a mostrar en el recuadro de resultados del simulador.

### getTipo(): 
Entrega un _string_ que identifica la clase.

### getAltura(): 
Entrega la altura que ocupa la herramienta en el mamógrafo.

## Clase BaseNula
Representa la ausencia de herramienta en el mamógrafo.

## Clase Balanza
Representa a la herramienta balanza y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**.


## Clase Toalla
Representa a la herramienta toalla y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**.

## Clase Slab_20mm
Representa a la herramienta Slabs de 20mm y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**.

## Clase Slab_45mm
Representa a la herramienta Slabs de 45mm y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**.

## Clase Slab_70mm
Representa a la herramienta Slabs de 70mm y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**.

## Clase DetectRad

Detector de radiación para la prueba de rendimiento y linealidad.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener el valor del kerma en el aire. El request se hace a la dirección que indica la variable `pykerma_server`.

## Clase Termometro


## Clase Barometro


## Clase Fantoma

Representa a un Fantoma con objeto de contraste para realizar la prueba de imagen.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener una imagen del objeto de contraste. El request se hace a la dirección que indica la variable `pykerma_server`.


