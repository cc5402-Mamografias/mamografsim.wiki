Archivo encargado de representar los valores y acciones que puede realizar el mamografo. A continuación se describen los elementos más importantes de este archivo.

## Clase Maquina
Clase encargada de representar al mamografo. Al inicializarse, recibe una lista de las magnitudes de los errores que pueden ocurrir en las distintas pruebas del mamografo, y un contexto de canvas para que este pueda ser dibujado con las funciones del archivo [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js). Ademas contiene valores que representan el estado actual de la maquina, como por ejemplo la altura máxima y actual del compresor, la fuerza ejercida por este, la velocidad con la que sube y baja, kilovoltaje y miliamperios, entre otros. También incluya la herramienta principal que se utiliza dentro del mamografo. A continuación, se describen las funciones más importantes de la clase.

* **construirEstado(bool):**
A partir de los valores del objeto mamografo, esta funcion entrega un diccionario con las variables que componen el estado actual del mamografo. Estos incluyen los valores de altura y fuerza del compresor, valores del panel de control y los errores ingresados en el constructor. Recibe un valor booleano que indica si se trata de un estado activo (cuando se realiza el disparo para tomar la imagen del mamografo) o inactivo.



* **valoresMedidos():**
Usando los datos de altura y compresion, genera valores de altura y fuerza que posteriormente se dibujaran dentro del canvas del mamografo, especificamente en el visor superior gracias a la funcion drawMam de [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js).

* **actualizar(bool):**
Actualiza los valores de la herramienta a partir del estado que construye la maquina. Recibe un booleano que indica si se trata de un estado activo o inactivo.

* **setearParams(int, int, str, str, str):**
Actualiza los valores de kilovoltaja, miliamperios, modo de disparo, filtro y anodo usando los valores ingresados en el panel de control.

* **setearHerramienta(herramienta, bool):**
Cambia la herramienta principal utilizada en el mamografo, primero revisando si se puede utilizar. Esto va a depender de la altura en la que se encuentra el compresor del mamografo. Tambien se ingresa un valor booleano para indicar si se trata de una herramienta secundaria o no.

* **activar():**
Equivalente a actualizar(_true_).

* **subirCompresor():**
Realiza la acciòn de subir el compresor del mamografo cuando se presiona el pedal izquierdo.

* **bajarCompresor():**
Realiza la acciòn de bajar el compresor del mamografo cuando se presiona el pedal derecho.

* **subirCompresorPerilla():**
Realiza la acciòn de subir el compresor del mamografo cuando se presiona la perilla izquierdo.

* **bajarCompresorPerilla():**
Realiza la acciòn de bajar el compresor del mamografo cuando se presiona la perilla derecho.