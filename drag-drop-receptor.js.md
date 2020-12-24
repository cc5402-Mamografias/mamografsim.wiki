## Descripción General:

Contiene todos los métodos de JavaScript relacionados a la implementación drag-and-drop de la vista superior del mamógrafo, para que el usuario pueda arrastrar herramientas a ciertas posiciones. Es usado por las herramientas [fantoma](herramientas.js#clase-fantoma) y [detector](herramientas.js#clase-detectrad).

Actualmente estas funciones se encuentran duplicadas en [main](main.js) y desde ahí se ejecutan. En un futuro, se debe eliminar las funciones duplicadas de main y que se llamen las funciones importadas desde este archivo. Es esta la razón de que el diagrama en la [arquitectura del simulador](Simulador-(JS)) no incluya este archivo.