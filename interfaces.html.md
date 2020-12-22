## Descripción General:

Archivo html base del simulador. Contiene la gran mayoría de los elementos del simulador, incluyendo el menu principal, la vista principal del simulador, mensajes de advertencia. Todas las pruebas del simulador ocupan este archivo como base. Tiene algunos módulos vacíos, los cuales se rellenan en el inicio del módulo main.js (el controlador) o en otros módulos dependiendo de la interacción con el usuario, el cual selecciona los archivos correspondientes para rellenar las secciones de pasos y plantillas de resultados.

Además de este archivo base del simulador, se utilizan plantillas para componentes que dependen de la prueba que se este ejecutando como son la lista de pasos a realizar y la plantilla de resultados de la prueba. 

### Detalle drag-and-drop:
En este archivo también se encuentran las posiciones drag-and-drop para la vista superior del mamógrafo, donde se define aquí mismo cuales corresponderán a las posiciones correctas/incorrectas.