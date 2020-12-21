## Descripción General:

Este módulo controla el visor de una imagen "tomada" por el mamógrafo. Se relaciona con la herramienta Fantoma y el Panel de Resultados. Este método utiliza la librería Konva.js para un manejo avanzado de canvas. 

Este módulo se construye como una única clase ES6.

## Clase VisorImagen:

### método constructor(mamografos, actualizar):
Este método inicializa los atributos de la clase, se obtiene el visor de imagen del DOM y se setea el botón para cerrar este panel. 
Recibe como argumento la función actualizar, esta función corresponde a la función actualizar del estado general del simulador (método de la clase principal Main.js) 

*Nota: Este constructor recibe un argumento mamógrafo que no se está actualizando por lo que se debe borrar.*

### método show():
Este método se utiliza para mostrar el panel. 

### método hide():
Este método se utiliza para ocultar el panel y actualiza el estado del mamografo.
Al actualizar el estado del mamografo, la herramienta fantoma tomará las mediciones tomadas por los círculos y las mostrará en el panel de resultados.  

### método load_image(img):
Este método se utiliza para setear la imagen a visualizar. Recibe la imagen como argumento. 

### método reset():
Este método se utiliza para devolver los atributos a su valor por defecto. 

### método get_results():
Este método se utiliza para obtener los valores de promedio y desviación estándar que están midiendo en este momento los "circulos".

### método get_mean_std(x, y):

Este método corresponde a una función auxiliar para calcular el promedio y desviación estándar del área encerrada por los círculos.
Dado un punto x,y (argumentos de la función) obtiene los pixeles de la imagen original que se encuentren encerrados bajo un cuadrado de alto 20 y ancho 20 con centro en x,y. Luego sobre estos pixeles se calcula el valor promedio y la desviación estándar. 

**USO**: Esta función se invoca como callback cada vez que se mueven los círculos, recalcula el valor de promedio y std, y actualiza el atributo de la clase correspondiente a estos valores. 


### método init():

Este método inicializa el visor como un canvas. 
- Aca se utiliza la librería Konva.js para crear un canvas que contiene la imagen tomada por el mamógrafo (y previamente seteada con load_img(img)). 
- Se añaden dos círculos, de colores rojo y azul, los cuales se pueden arrastrar, a estos círculos se le añade un callback para cada vez que se muevan se actualice el valor de promedio y stdev de los pixeles encerrados por estos. 
- Se añaden dos cuadros de texto, que muestran los valores de promedio y stdev medidos por cada círculo. 


## Uso de este Módulo: 

Esta clase se importa e inicializa en el loop principal, en el archivo Main.js, Luego se le entrega como parámetro y es manipulada por la herramienta Fantoma, que se encuentra en el módulo herramientas.js.  

La herramienta fantoma es la que se encarga de tomar la imagen y añadirla a este visor. Además mostrará una previsualización de la imagen en el panel de resultados, al hacer click en esa previsualización se activará este panel. Al cerrar este panel, será la herramienta fantoma la encargada de recoger los resultados de este y mostrarlos en el panel de resultados. 


