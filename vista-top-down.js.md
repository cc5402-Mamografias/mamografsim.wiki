## Descripción General:

Este módulo contiene la clase MesaTopDown, la cual se encarga de la interacción del simulador en la ventana que representa a la vista superior mamógrafo, donde el usuario debe colocar herramientas en las posiciones correctas. Actualmente esta clase solo trabaja con las herramientas Detector de radiación y Fantoma.

## Clase MesaTopDown:

### método constructor(mamógrafo):
Este método inicializa los atributos de la clase, que corresponden a los "divs" ocultos que contienen los mensajes de feedback de las pruebas, el "div" correspondiente a la ventana de la vista superior, y por ultimo un objeto mamógrafo el cual recibe como parámetro.


### método change_divs():
Dependiendo de la herramienta principal del mamógrafo, se actualizan los divs de los mensajes de feedback.

### método check_pos():
Muestra un mensaje de feedback que confirma si la herramienta esta bien colocada en el mamógrafo, o no.

## Uso de este Módulo: 

Esta clase se importa e inicializa en el loop principal, en el archivo Main.js. Al momento de que este se inicialize, se asignan métodos de MesaTopDown a botones de la vista superior. Así, cada vez que el usuario hace click los botones de "Verificar Posición", se ejecutan métodos para ofrecer feedback al usuario. También, cada vez que se actualiza el mamógrafo, se checkea si se deben cambiar los "divs" de feedback ejecutando el método change_divs().
