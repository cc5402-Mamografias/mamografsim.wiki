## Descripción General
Archivo con las clases que representan las distintas herramientas que se pueden utilizar en el mamógrafo. 
## Clase AbstractTool
Es la base para el resto de herramientas (clases que se describen en este archivo) y define los métodos que estas poseen. La interfaz definida por esta clase se detalla a continuación.

### actualizar(estado): 
Recibe el estado del [mamógrafo](maquina.js) y hace los cambios correspondientes en la herramienta (ej: guardar fuerza ejercida).

### dibujar(ctx): 
Dibuja la herramienta en la vista del mamógrafo. Necesita el contexto del canvas en el cual se va a dibujar la herramienta.

### getResultado(): 
Entrega la información a mostrar en el recuadro de resultados del simulador.

### getTipo(): 
Entrega un _string_ que identifica la clase.

### getAltura(): 
Entrega la altura que ocupa la herramienta en el mamógrafo.

## Clase BaseNula
Representa la ausencia de herramienta en el mamógrafo.

## Clase Balanza
Representa a la herramienta balanza y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**. Contiene una variable `this.toalla` que indica si se le añade la toalla encima.

## Clase Toalla
Representa a la herramienta toalla y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor**. Corresponde a una herramienta secundaria, y solo se puede seleccionar cuando la balanza esta seleccionada, para que esta cubra a la balanza.

## Clase PlacaExt
Representa a la placa de aluminio que se debe colocar en la mesa receptora en ciertas pruebas de radiación. A diferencia de otras herramientas principales, esta se puede colocar aparte de otras herramientas y no las reemplaza. 

## Clase FiltroAl_03
Representa a un filtro de aluminio de 0.3 [mm], y funciona como una herramienta secundaria. Solo se puede seleccionar cuando el detector de radiación esta seleccionado, para que cubra a este.

## Clase FiltroAl_04
Representa a un filtro de aluminio de 0.4 [mm], y funciona como una herramienta secundaria. Solo se puede seleccionar cuando el detector de radiación esta seleccionado, para que cubra a este.

## Clase Slab_20mm
Representa a la herramienta Slabs de 20mm y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor** y **Determinación del Kerma en Superficie de Entrada y Dosis Glandular Media**.

## Clase Slab_45mm
Representa a la herramienta Slabs de 45mm y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor** y **Determinación del Kerma en Superficie de Entrada y Dosis Glandular Media**.

## Clase Slab_70mm
Representa a la herramienta Slabs de 70mm y se utiliza para la prueba **Fuerza de Compresión y Precisión de Espesor** y **Determinación del Kerma en Superficie de Entrada y Dosis Glandular Media**.

## Clase DetectRad
Detector de radiación que se utiliza para varias pruebas.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener el valor del kerma en el aire. El request se hace a la dirección que indica la variable `pykerma_server`.

Contiene una variable `this.colocada` que indica si la herramienta se encuentra bien posicionada encima de la mesa [receptora](drag-drop-receptor.js).

También contiene otras variables de estado como `this.alturacorrecta` que indica que el compresor esta bien posicionado para la prueba de HVL, o `this.placa` para indicar que la placa de aluminio se encuentra en la mesa receptora.

### colocar(bool): 
Cambia el estado de la variable `this.colocada` dependiendo si la herramienta se coloca en una posición correcta o incorrecta.



## Clase Termometro
Representa la herramienta del termómetro. Actualmente no se utiliza para ninguna prueba.


## Clase Barometro
Representa la herramienta del barómetro. Actualmente no se utiliza para ninguna prueba.

## Clase CintaMetrica
Representa la herramienta de la cinta métrica, y actualmente se utiliza para la prueba **Filtración y Espesor Hemirreductor (EHR o AVL)** para situar el compresor a una altura adecuada.

## Clase Fantoma

Representa a un Fantoma con objeto de contraste para realizar la prueba de imagen.

En actualizar, si se está tomando una mamografía, se realiza un request a [pyKerma](pyKerma) para obtener una imagen del objeto de contraste. El request se hace a la dirección que indica la variable `pykerma_server`.

Contiene una variable `this.colocada` que indica si la herramienta se encuentra bien posicionada encima de la mesa [receptora](drag-drop-receptor.js). Además contiene una variable que indica si se esta presionando con una fuerza del rango correcto (`this.presionado`) y si el panel de control de la maquina tiene ingresados los parámetros correctos para el disparo de imagen (`this.parametros`).

### colocar(bool): 
Cambia el estado de la variable `this.colocada` dependiendo si la herramienta se coloca en una posición correcta o incorrecta.



