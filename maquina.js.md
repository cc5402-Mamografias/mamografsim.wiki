Archivo encargado de representar los valores y acciones que puede realizar el mamografo. A continuacion se describen los elementos mas importantes de este archivo.

## Clase Maquina
Clase encargada de representar al mamografo. Al inicialirse, recibe una lista de las magnitudes de los errores que pueden ocurrir en las distintas pruebas del mamografo, y un contexto de canvas para que este pueda ser dibujado con las funciones del archivo [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js). Ademas contiene valores que represetan el estado actual de la maquina, como por ejemplo la altura maxima y actual del compresor, la fuerza ejercida por este, la velocidad con la que sube y baja, kilovoltaje y miliamperios, entre otros. Tambien incluya la herramienta principal que se utiliza dentro del mamografo.

## Funcion construirEstado
A partir de los valores del objeto mamografo, esta funcion entrega un diccionario con las variables que componen el estado actual del mamografomo.Estos incluyen los valores de altura y fuerza del compresor, valores del panel de control y los errores ingresados en el constructor.


## Funcion valoresMedidos
Usando los datos de altura y compresion, genera valores de altura y fuerza que posteriormente se dibujaran dentro del canvas del mamografo, especificamente en el visor superior gracias a la funcion drawMam de [vista.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/vista.js).

## Funcion actualizar
Actualiza los valores de la herramienta a partir del estado que construye la maquina.

## Funcion setearParams
Actualiza los valores de kilovoltaja, miliamperios, modo de disparo, filtro y anodo usando los valores ingresados en el panel de control.

## Funcion setHerramienta
Cambia la herramienta principal utilizada en el mamografo, primero revisando si se puede utilizar. Esto va a depender de la altura en la que se encuentra el compresor del mamografo.

## Funcion activar
Realiza lo mismo que actualizar, pero en "modo activo".

# todavia faltan funciones