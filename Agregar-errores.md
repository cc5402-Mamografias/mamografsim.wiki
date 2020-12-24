Un paso opcional es agregar errores si la prueba los necesita.

Para ello se tienen que agregar primero al formulario de creación/configuración del módulo como se habló en la sección [Agregar prueba al formulario](Agregar-prueba-al-formulario).

Se pueden agregar errores de cualquier forma que lo permita Moodle (por ejemplo, una lista, checkbox, radio buttons, etc).
Lo importante es que al agregar el error, los valores que puede este puede tomar estén en el archivo `valor-errores.js` presente en `amd/src`.

Para facilitar el entendimiento, se usará el error de compresión máxima de la prueba de compresión como ejemplo.
![compresión](https://user-images.githubusercontent.com/30818940/103104710-939a2400-4607-11eb-8e25-842abff317ae.png)

El error se obtiene en el formulario de la siguiente forma:

`$mform->addElement('select', 'errorvis', "Error indicador fuerza compresión", array('Aleatorio'=>'Aleatorio','Ninguno'=>'Ninguno (El visor muestra la misma fuerza que la balanza)','Bajo'=>'Bajo (El visor presenta un error dentro de valores de tolerancia)','Alto'=>'Alto (El visor presenta un error mayor a los valores de tolerancia)'));`

El primer valor de `addElement` corresponde al tipo de elemento de formulario que se usa para obtener la información. En este caso `'select'` corresponde a una lista vertical con todas las opciones disponibles.

El segundo valor, `'errorvis` corresponde al nombre del error que se guardará en la base de datos. Este es el nombre que se usa al [Pasar información del formulario al simulador](Pasar-información-del-formulario-al-simulador). 

El tercer valor corresponde al label del error en el formulario. En este caso `'Error indicador fuerza compresión'`.

El cuarto y último valor corresponde a un arreglo con las distintas opciónes del selector. El arreglo contiene pares `x=>y` donde `x` corresponde al valor que se guarda en la base de datos al seleccionar esa opción e `y` corresponde al label de la opción.

Los labels de cada opción solo importan en el formulario, donde el usuario los vé. Idealmente son descriptivos de que significa cada opción y no solo contienen el valor (Ej. `Alto` vs `La fuerza de compresión máxima es mayor al valor limite`)

Cabe destacar que este es un ejemplo ilustrativo y otros tipos de elementos de formulario (radio buttons, checkbox, etc) pueden tener formas ligeramente distintas de escribirse (Leer [Moodle form definition](https://docs.moodle.org/dev/lib/formslib.php_Form_Definition#Use_Fieldsets_to_group_Form_Elements) para saber más)

Lo importante es que cada valor posible del error (los valores `x`) se encuentre bien definido en el archivo `valor-errores.js`.


***
## valor-errores.js

La información sobre este módulo se encuentra [acá](https://github.com/cc5402-Mamografias/mamografsim/wiki/valor-errores.js)