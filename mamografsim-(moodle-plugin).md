El proyecto fue desarrollado como un plugin de moodle y como tal sigue las guidelines y restricciones del desarrollo de uno, en esta sección se explicará la estructura de mamografsim como plugin de moodle. 


## Links a Documentación de Moodle: 

- Tutorial para el desarrollo de un plugin [https://docs.moodle.org/dev/Tutorial](https://docs.moodle.org/dev/Tutorial#)
- Estructura de archivos: [https://docs.moodle.org/dev/Plugin_files](https://docs.moodle.org/dev/Plugin_files#)
- Desarollo de módulos Javascript: [https://docs.moodle.org/dev/Javascript_Modules](https://docs.moodle.org/dev/Javascript_Modules)

## Estructura de archivos: 

A continuación se explicará superficialmente la estructura de archivos del plugin, para más detalle sobre los archivos de moodle revise los link de la documentación y para más detalle sobre el código del simulador (JS) revise la documentación de los módulos.


- **amd/src/** : En esta carpeta se encuentran los módulos javascript ES6. El módulo principal es main.js (este es importado en view.php)
- **db/** : Carpeta para la configuración de la base de datos del plugin. *access.php* es el archivo principal. 
- **icons/**: Acá se encuentran todos los iconos del plugin, los que se utilizan en los diferentes botones.
- **img/**: Acá se encuentran las imágenes utilizadas en el plugin (assets).
- **lang/en/mamografsim.php**: Archivo con traducciones de las palabras claves del plugin (requisito de moodle, quizás falta un archivo para es).
- **pasos/**: En esta carpeta se encuentran las plantillas html para los pasos de las pruebas (instrucciones).
- **pix/icon.svg**: Icono principal del plugin, se muestra en el resto del sistema.
- **plantillas/**: En esta carpeta se encuentran las plantillas html para las plantillas de las pruebas (fichas).
- **grade.php**: Archivo de notas de moodle, *no se utiliza en este proyecto*.
- **interfaces.html**: Archivo html principal del plugin. 
- **lib.php**: Archivo de moodle, comunicación con db (creación, actualización y eliminación de instancias del plugin). *Se utiliza uno por defecto*
- **mod_form.php**: Archivo de configuración del formulario de creación de una instancia del plugin. Se utiliza para setear los parámetros de las pruebas (*(Ver Crear Pruebas)[Crear-pruebas]*)
- **style.css**: En este archivo deben ir todos los estilos del módulo. 
- **version.php**: Archivo de versión del plugin (archivo de moodle). 
- **view.php**: Archivo principal, renderiza lo que muestra el plugin. Junta interfaces.html, main.js y control-panel.js
