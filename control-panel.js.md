## Descripción General:

Archivo encargado de manejar las interacciones con el panel de control.
Si se hace algún cambio en los parámetros de disparo, se actualiza el [mamógrafo](maquina.js) con los valores correspondientes.

### función menos1(elemento):
Se encarga de ir disminuyendo los valores numéricos del elemento de entrada. Se usa para disminuir **kV** y **mAs**.

### función mas1(elemento):
Se encarga de ir aumentando los valores numéricos del elemento de entrada. Se usa para aumentar **kV** y **mAs**.

### función getValorActivoRadioButtons(valores):
Sirve para obtener el elemento seleccionado de un conjunto de elementos dispuestos como *radio buttons* en el panel de control. Estos conjuntos pueden ser el modo de disparo, el filtro, y el ánodo del mamógrafo.

### función refreshMAS():


