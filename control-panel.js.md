## Descripción General:

Archivo encargado de manejar las interacciones con el panel de control. Se llama mediante *js_call_amd* de **php** justo despues de realizar el llamado al *init()* de [main](https://github.com/cc5402-Mamografias/mamografsim/wiki/main.js)
Si se hace algún cambio en los parámetros de disparo, se actualiza el [mamógrafo](https://github.com/cc5402-Mamografias/mamografsim/wiki/maquina.js) con los valores correspondientes.

Está compuesto por las siguientes funciones:

### menos1(elemento):
Se encarga de ir disminuyendo los valores numéricos del elemento de entrada. Se usa para disminuir **kV** y **mAs**.

### mas1(elemento):
Se encarga de ir aumentando los valores numéricos del elemento de entrada. Se usa para aumentar **kV** y **mAs**.

### getValorActivoRadioButtons(valores):
Sirve para obtener el elemento seleccionado de un conjunto de elementos dispuestos como *radio buttons* en el panel de control. Estos conjuntos pueden ser el modo de disparo, el filtro, y el ánodo del mamógrafo.

### refreshMAS():
Deshabilita/habilita el input del parámetro **mAs** en función de si está/no está seleccionado el modo de disparo *Auto Time*. 

### disparoMamografo():
Asegura que los parámetros han sido establecidos, y luego llama a la función *disparo* de [main.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/main.js).

### setearParamsMamografo():
Obtiene los parámetros desde el panel de control, y utilizando la función *setear_params* de [main.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/main.js), modifica internamente los valores del mamógrafo. 

### setearOnClick(id, fun):
Asigna la función *fun* al elemento *id*, de manera que al hacer click en este elemento se ejecute *fun*.

### setearOnClickandTempBlock(id, fun):
Realiza lo mismo que **setearOnClick** y además deshabilita el botón por un segundo.

### setearOnClickandHold(id, fun):
Realiza lo mismo que **setearOnClick** pero además permite que el botón se clickee múltiples veces consecutivas si se mantiene presionado por medio segundo.

### init():
Inicializa los botones del panel de control, utilizando la función *setearOnClick(id, fun)* para cada elemento pertinente del panel de control. 