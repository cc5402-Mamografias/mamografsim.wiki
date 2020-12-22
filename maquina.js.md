## Descripción General

Modulo encargado de representar los valores y acciones que puede realizar el mamógrafo. Se relaciona tanto con la vista del simulador como con las herramientas utilizadas. A continuación se describen los elementos más importantes de este archivo. Ademas contiene valores que representan el estado actual de la maquina, como por ejemplo la altura máxima y actual del compresor, la fuerza ejercida por este, la velocidad con la que sube y baja, kilovoltaje y miliamperios, entre otros. También incluya la herramienta principal que se utiliza dentro del mamógrafo. A continuación, se describen las funciones más importantes de la clase

## Clase Maquina

### método constructor(errors, ctx):
Al inicializarse, recibe una lista de las magnitudes de los errores que pueden ocurrir en las distintas pruebas del mamógrafo, y un contexto de canvas para que este pueda ser dibujado con las funciones del archivo [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js).

### método construirEstado(isActivo):
A partir de los valores del objeto mamógrafo, esta función entrega un diccionario con las variables que componen el estado actual del mamógrafo. Estos incluyen los valores de altura y fuerza del compresor, valores del panel de control y los errores ingresados en el constructor. Recibe un valor booleano que indica si se trata de un estado activo (cuando se realiza el disparo para tomar la imagen del mamógrafo) o inactivo.



### método valoresMedidos():
Usando los datos de altura y compresión, genera valores de altura y fuerza que posteriormente se dibujaran dentro del canvas del mamógrafo, específicamente en el visor superior gracias a la función drawMam de [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js).

### método actualizar(activo = false):
Actualiza los valores de la herramienta a partir del estado que construye la maquina. Recibe un booleano que indica si se trata de un estado activo o inactivo.

### método dibujar(ctx):
Ejecuta el método drawMam del modulo [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js).

### setearParams(kv, ma, md, fltr, anod):
Actualiza los valores de kilovoltaja, miliamperios, modo de disparo, filtro y ánodo usando los valores ingresados en el panel de control.

### setearHerramienta(herram, addon = false):
Cambia la herramienta principal utilizada en el mamógrafo, primero revisando si se puede utilizar. Esto va a depender de la altura en la que se encuentra el compresor del mamógrafo. También se ingresa un valor booleano para indicar si se trata de una herramienta secundaria o no.

### activar():
Equivalente a actualizar(_true_).

### subirCompresor():
Realiza la acción de subir el compresor del mamógrafo cuando se presiona el pedal izquierdo.

### bajarCompresor():
Realiza la acción de bajar el compresor del mamógrafo cuando se presiona el pedal derecho.

### subirCompresorPerilla():
Realiza la acción de subir el compresor del mamógrafo cuando se presiona la perilla izquierdo.

### bajarCompresorPerilla():
Realiza la acción de bajar el compresor del mamógrafo cuando se presiona la perilla derecho.

## Uso de este Módulo: 

Esta clase se importa e inicializa en el loop principal, en el archivo Main.js, donde recibe los valores de errores que modificaran parametros tanto de la misma clase como la de las herramientas que se utilicen. 

La herramienta fantoma es la que se encarga de tomar la imagen y añadirla a este visor. Además mostrará una previsualización de la imagen en el panel de resultados, al hacer click en esa previsualización se activará este panel. Al cerrar este panel, será la herramienta fantoma la encargada de recoger los resultados de este y mostrarlos en el panel de resultados. 