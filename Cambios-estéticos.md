Al realizar pruebas de usuario se llegó a la conclusión de que un cambio estético a 4 componentes mejoraría la usabilidad de este simulador. Estos se detallan a continuación:

### 1. Vista Top-down del receptor de imagen
Al seleccionar una herramienta posicionable (detector de raciación o fantoma), el simulador permite observar el mamógrafo desde otra perspectiva. La imagen que se utiliza actualmente para representar el receptor del mamógrafo, no le permite al usuario saber con completa claridad cuál es la pared torácica. Es por esto que se propone generar una nueva imagen donde esto sea más evidente o añadir una pequeña imagen de un mamógrafo y en esta se indique cual es la perspectiva que representa esta vista.

### 2. Planilla de Resultados en prueba Rendimiento: Repetibilidad y Linealidad
En esta planilla se calculan diferentes valores: promedio, desviación estándar, repetibilidad, rendimiento y linealidad. Mejoraría la comprensión de la prueba si en la planilla estuvieran de forma explícita las fórmulas que se utilizan para calcular estos valores, dichas formulas se detallan a continuación:
- ![equation](https://latex.codecogs.com/gif.latex?Repetibilidad%20%3D%20100%20%5Ccdot%20%5Cfrac%7Bdesviacion%20estandar%7D%7Bpromedio%7D)

- ![equation](https://latex.codecogs.com/gif.latex?Rendimiento%20%3D%20%5Cfrac%7Bpromedio%7D%7BmAs%7D)

- ![equation](https://latex.codecogs.com/gif.latex?Linealidad%20%3D%20%5Cfrac%7B100%5Ccdot%20%7Crendimiento2%20-%20rendimiento1%7C%7D%7Brendimiento1%20&plus;%20rendimiento2%7D)

- ![equation](https://latex.codecogs.com/gif.latex?Rendimiento%20normalizado%20%3D%20%5Cfrac%7Bpromedio%28rendimiento1%2C%20rendimiento2%2C%20rendimiento3%29%7D%7B0.6%7D)

Además se podría utilizar una notación diferente para mostrar el resultado de los dos valores de linealidad calculados (L1 y L2), pues se confunde con la notación utilizada para las lecturas.

