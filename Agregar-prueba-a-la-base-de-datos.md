El primer paso para crear una prueba nueva es agregar los fields requeridos a la base de datos.
Para ello se debe editar el archivo install.xml localizado en la carpeta "db" que se encuentra en la raíz del proyecto.

Dentro del archivo install.xml se encontrará algo como esto:
![install.xml](https://user-images.githubusercontent.com/30818940/102544803-1b29e500-4094-11eb-8f5f-4f3100b38bbe.png)

Los nuevos field se deben agregar como un tag <FIELD {argumentos}/> dentro del tag \<FIELDS> \</FIELDS>.

***

## Fields requeridos y opcionales

### Requeridos
Se requieren dos fields, uno corresponde a la disponibilidad de la prueba y otro corresponde al label de la prueba.

* Field de disponibilidad:

    Este field permite agregar o no la prueba al mamógrafo desde el formulario de configuración de la actividad y es requerido para que el mamógrafo reconozca la nueva prueba de forma correcta.
Los argumentos que necesita este field son:
    * NAME: Corresponde al nombre de la prueba. Es importante recordar este nombre, ya que se debe utilizar en el archivo mod_form.php y main.js en otros pasos.
    * TYPE: Requiere ser "text". Esto por que el valor que se guarda en este field es el valor de NAME o "".
    * LENGTH: El largo máximo del string.
    * NOTNULL: Debe ser 


