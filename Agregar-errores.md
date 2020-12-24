Un paso opcional es agregar errores si la prueba los necesita.

Para ello se tienen que agregar primero al formulario de creación/configuración del módulo como se habló en la sección [Agregar prueba al formulario](Agregar-prueba-al-formulario).

Se pueden agregar errores de cualquier forma que lo permita Moodle (por ejemplo, una lista, checkbox, radio buttons, etc).
Lo importante es que al agregar el error, los valores que puede este puede tomar estén en el archivo `valor-errores.js` presente en `amd/src`.

Para facilitar el entendimiento, se usará el error de compresión máxima de la prueba de compresión como ejemplo.


El error se obtiene en el formulario de la siguiente forma:

`$mform->addElement('select', 'errorvis', "Error indicador fuerza compresión", array('Aleatorio'=>'Aleatorio','Ninguno'=>'Ninguno (El visor muestra la misma fuerza que la balanza)','Bajo'=>'Bajo (El visor presenta un error dentro de valores de tolerancia)','Alto'=>'Alto (El visor presenta un error mayor a los valores de tolerancia)'));`

El primer valor de `addElement` corresponde al tipo de elemento de formulario que se usa para obtener la información. En este caso `'select'` corresponde a una lista vertical con todas las opciones disponibles.

El segundo valor, `'errorvis` corresponde al nombre del error que se guardará en la base de datos. Este es el nombre que se usa al [Pasar información del formulario al simulador](Pasar-información-del-formulario-al-simulador). 

El tercer valor corresponde al label
