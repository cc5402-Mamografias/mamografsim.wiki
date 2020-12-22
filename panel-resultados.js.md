## Descripción General:

Módulo que se encarga de escribir los resultados entregados por la [herramienta](herramientas.js) en la interfaz.

Este módulo se construye como una única clase ES6.

## Clase PanelResultados

### método constructor():
Inicializa los atributos de la clase, tomando el *id* del objeto *html* (**#resultados-lista**), y creando un diccionario para ir almacenando los resultados.

### método registrarResultados(res):
Actualiza el diccionario, agregando los nuevos elementos.

### método escribirResultados():
Limpia el elemento *html*, y agrega cada elemento del diccionario como un elemento *div* al panel de resultados.

### método limpiarResultados():
Limpia el diccionario de resultados.

## Uso de este Módulo:
Esta clase se importa e inicializa en el loop principal en el archivo [main.js](https://github.com/cc5402-Mamografias/mamografsim/wiki/main.js).

Luego, cada vez que se actualiza el simulador, el panel de resultados se limpia y se registran los resultados de la herramienta que ha sido seleccionada, para finalmente escribir sus resultados en el panel. 