## Descripción General

En esta carpeta se alojan las plantillas de los pasos de las diferentes pruebas. Todas las plantillas de pasos tienen un formato común (/pasos/pasos_prueba_*.html)

### Formato: 

Poseen un título en un div con clases 'titulo-panel' y 'titulo-seccion'. Por ejemplo:

```
 <div class="titulo-panel titulo-seccion"> Nueva Prueba </div>
```

Todos los pasos van en una lista html de clase 'pasos-lista', luego cada paso corresponde a un elemento de la lista con clase paso, además el primer elemento debe tener clase paso-activo.


```
<ul class="pasos-lista">
  <li class="paso paso-activo">
      Primer Paso
  </li>
  <li class="paso">
      Segundo y último paso
  </li>
</ul>
```

Finalmente hay un div que se rellena con los botones de pasos.

```
<div class="pasos-botones"></div>
```


### botones-pasos.js

Esta interfaz es controlada con [botones-pasos.js](botones-pasos.js)