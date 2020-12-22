## Descripción General

Este módulo contiene la clase Habitacion que se utiliza para modelar la habitación física en la que se encuentra el mamógrafo. La habitación posee dos atributos importantes: la presión atmosférica y la temperatura. Además puede contener las herramientas: 
[Termómetro](herramientas.js#clase-termometro) y [Barómetro](herramientas.js#clase-barometro) (una a la vez).


## Clase Habitacion

### Método constructor(presion, temperatura)

Este método instancia la habitación y setea sus atributos, recibe como parámetros la temperatura y la presión, por defecto corresponden 20 y 1 respectivamente. Fija la herramienta actual como la [Base Nula](herramientas.js#clase-basenula).


### Método actualizar()

Este método se utiliza para actualizar el estado de la herramienta. 

**USO** Notar que este método es llamado por el loop principal en el módulo Main, cuando se actualiza todo el sistema en una llamada al método actualizar. 


### Método setHerramienta(herram)

Este método se utiliza para setear la herramienta contenida en la habitación, recibe como parámetro la herramienta a utilizar ([Termómetro](herramientas.js#clase-termometro) o [Barómetro](herramientas.js#clase-barometro)) También se utiliza para deseleccionar la herramienta seleccionada actualmente. 

**USO** Este método está atado a los botones para seleccionar las herramientas.

### Método dibujar(ctx)

Este método ejecuta el proceso de dibujar la habitación. Invoca la función [drawHab](vista.js#función-drawhabctx-herram) del módulo vista.js para dibujar.


### Método getHerramienta()
Retorna la herramienta activa de la habitación. 


## Uso de este Módulo:

Este módulo es instanciado en el constructor del módulo main, en este se crea una habitación y se fijan los callbacks para utilizar las herramientas. El loop principal es el encargado de actualizar este módulo, cada vez que se invoca la función actualizar. 
