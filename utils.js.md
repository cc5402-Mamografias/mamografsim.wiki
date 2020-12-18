Archivo con código que es usado por el simulador y no merece un archivo propio.

**Problablemente se puede mover código de otros archivos a este**

## __Clase ClickeableObject__

Clase que modela el comportamiento de un elemento interactivo del simulador. Usado actualmente para modelar los [pedales](pedal.js) y las perillas.

Se instancia con una posición, un par ancho-alto y una función. Cada vez que se detecta un click en la zona definida por la posición y las dimensiones, se comienza a llamar a la función entregada de forma periódica.