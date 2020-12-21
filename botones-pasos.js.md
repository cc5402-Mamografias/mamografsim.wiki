Este módulo se encarga de controlar el panel de pasos de la interfaz. 

Consta de 3 funciones:

## inicializarPasos()

Inicializa el panel de pasos, le añade al panel 2 botones para controlar el flujo de pasos: el botón para el siguiente paso y para el anterior, para el primero se setea como 'onclick' la función nextPaso y para el segundo la función prevPaso. El botón para el paso previo se inicializa deshabilitado, dado que no hay un paso previo al primero. 

**USO:** Esta función es invocada cada vez que hay un cambio de prueba, al cambiar una prueba se carga la plantilla de pasos,a esto último se la añade está función como callback para ejecutarse una vez que se carga la plantilla de pasos.

## prevPaso()

Función para regresar al paso anterior de la plantilla de pasos. Desactiva el botón prevPaso si el paso al que se transiciona corresponde al 
primer paso. 

**USO** Esta función se aplica en el botón para paso previo en la interfaz de pasos.

## nextPaso()

Función para mostrar el siguiente paso de la plantilla de pasos. Desactiva el botón nextPaso si el paso al que se transiciona corresponde al último paso. 

**USO** Esta función se aplica en el botón para siguiente paso en la interfaz de pasos.

