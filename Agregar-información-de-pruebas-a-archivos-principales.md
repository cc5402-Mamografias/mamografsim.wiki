El cuarto paso corresponde a agregar la información de la nueva prueba a los archivos principales del simulador, que corresponden a `main.js` y `maquina.js`.

Para ello se deben editar ambos archivos, y además se deben definir en la clase `valor-errores.js`

***

### main.js

Primero, si la nueva prueba tiene errores incluidos, estos se deben inicializar en el constructor de la clase 'Main', escribiendo una línea adicional de código de la siguiente forma:

`$errors.nombreerror = getError("nombreerrorenvalor-errores.js", errors.nombreerror);`

![imgerrores](https://i.imgur.com/9ieoC0a.png)

**Recuerde** que todos los cambios relacionados a las pruebas agregadas, también deben realizarse en la clase `main-aux.js`.

### maquina.js

Los errores nuevos se deben agregar al constructor de la clase 'Maquina' de la siguiente manera:

`this.nombre_error_en_clase = errors["nombre_error_en_base_de_datos"][0];`

![imgerrores2](https://i.imgur.com/lPwNjRG.png)



