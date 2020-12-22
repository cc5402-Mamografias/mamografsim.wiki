Una nueva prueba puede necesitar herramientas que no se encuentran actualmente en el simulador. Para agregar una nueva herramienta, se deben realizar los siguientes pasos.

### 1. Crear clase

En el archivo [herramientas](herramientas.js) se debe crear una clase que herede de `AbstractTool` e implemente sus métodos. El método **actualizar** define como la herramienta reacciona a los cambios del mamógrafo y **getResultado** entrega lo que se muestra en la sección [Resultados](Simulador#resultados).

Finalmente se debe agregar a la lista de clases exportadas, que se encuentra al final del archivo.

### 2. Importar en main

Para que la herramienta se pueda seleccionar debe ser cargada al iniciar el simulador. Para esto, se debe agregar a la lista de imports de herramientas al inicio del archivo [main](main.js). También se debe agregar a la lista de herramientas seleccionables, que se encuentra bajo el comentario `// Instanciar Herramientas`.

### 3. Agregar imagenes

Cada herramienta debe tener un icono. Este se indica en el atributo `icon` de la clase y se debe encontrar en el directorio **icons** en formato PNG. Si se quiere agregar una imagen para dibujar la herramienta en el mamógrafo, ver como referencia la clase `Slab_20mm`.