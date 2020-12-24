El proyecto fue desarrollado como un plugin de moodle y como tal sigue las guidelines y restricciones del desarrollo de uno, en esta sección se explicará la estructura de mamografsim como plugin de moodle. 


## Links a Documentación de Moodle: 

- Tutorial para el desarrollo de un plugin [https://docs.moodle.org/dev/Tutorial](https://docs.moodle.org/dev/Tutorial#)
- Estructura de archivos: [https://docs.moodle.org/dev/Plugin_files](https://docs.moodle.org/dev/Plugin_files#)
- Desarollo de módulos Javascript: [https://docs.moodle.org/dev/Javascript_Modules](https://docs.moodle.org/dev/Javascript_Modules)

## Arquitectura General

Como plugin moodle el proyecto debe ser alojado e instalado en un servidor de Moodle. Además el proyecto utiliza una API externa para obtención de datos y computo de funciones Python más complejas como la generación de imágenes del mamógrafo. La arquitectura de la solución de puede observar en la siguiente imagen:
<center>
![https://user-images.githubusercontent.com/20688987/102940273-b6ed9380-448e-11eb-8afe-92827b4ea3f7.png](https://user-images.githubusercontent.com/20688987/102940273-b6ed9380-448e-11eb-8afe-92827b4ea3f7.png)
</center>


## Estructura de archivos: 

A continuación se explicará superficialmente la estructura de archivos del plugin, para más detalle sobre los archivos de moodle revise los link de la documentación y para más detalle sobre el código del simulador (JS) revise la documentación de los módulos.




- **amd/src/** : En esta carpeta se encuentran los módulos javascript ES6. El módulo principal es [main.js](main.js) (este es importado en view.php).
- **db/** : Carpeta para la configuración de la base de datos del plugin. El archivo *access.php* es el principal.
- **icons/**: Acá se encuentran todos los iconos del plugin, los que se utilizan en los diferentes botones.
- **img/**: Acá se encuentran las imágenes utilizadas en el plugin (assets).
- **lang/en/mamografsim.php**: Archivo con traducciones de las palabras claves del plugin. Para más detalles, visitar [esta página](lang\en\mamografsim.php)
- **pasos/**: En esta carpeta se encuentran las plantillas html para los pasos de las pruebas (instrucciones).
- **pix/icon.svg**: Icono principal del plugin, se muestra en el resto del sistema.
- **plantillas/**: En esta carpeta se encuentran las plantillas html para las plantillas de las pruebas (fichas).
- **grade.php**: Archivo de notas de moodle, *no se utiliza en este proyecto*.
- **interfaces.html**: Archivo html con las interfaces principales del plugin. Para más detalles, visitar [esta página](Simulador#secciones)
- **lib.php**: Archivo de moodle, comunicación con db (creación, actualización y eliminación de instancias del plugin). *Se utiliza uno por defecto*
- **mod_form.php**: Archivo que define el formulario de creación y edición de una instancia del plugin. Se utiliza para ingresar y modificar los parámetros de las pruebas (*(Ver Crear Pruebas)[Crear-pruebas]*)
- **style.css**: En este archivo deben ir todos los estilos del módulo.
- **version.php**: Archivo con información acerca de la versión del plugin (requerido por moodle).
- **view.php**: Archivo principal que renderiza lo que muestra el plugin. Carga los archivos [interfaces.html](interfaces.html), [main.js](main.js) y [control-panel.js](control-panel.js).
