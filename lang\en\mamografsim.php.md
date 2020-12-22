Este archivo contiene las strings que son usadas por el plugin de moodle y es un requisito para su funcionamiento normal. Entre las strings se incluye el nombre del plugin que se muestra al agregar la actividad y las lineas de texto en el formulario de configuración.

Una string se define de la siguiente forma:
```
$string['nombre_string'] = 'Texto';
```
Y se puede obtener de otro archivo php de con la siguiente función:
```
get_string('nombre_string', 'mod_mamografsim');
```