## Descripción General

Archivo con funciones que se ejecutan al utilizar la plantilla de resultados de la prueba **Rendimiento: Repetibilidad y Linealidad**, para que esta tenga un aspecto y funcionalidad similar a una planilla de cálculo.

## Funciones definidas 

### actualizarFunciones(selectedObject): 
Actualiza los valores que se calculan automáticamente (rendimiento y linealidad) al editar o ingresar un valor de mAs utilizado en la planilla de resultados de la prueba de rendimiento.

### calcularFunciones(selectedObject): 
Calcula y muestra los valores para promedio, desviación estándar, repetibilidad y rendimiento al ingresar o editar una nueva lectura. También actualiza los valores de linealidad (L1 y L2) y rendimiento normalizado en la plantilla de resultados de la prueba de compresión.

### linealidad(r1,r2): 
Calcula la linealidad para dos valores de rendimiento (r1 y r2).

### rendimientoNormalizado(r1,r2,r3): 
Calcula el rendimiento normalizado, dados tres valores de rendimiento (r2, r2 y r3).

## Fórmulas
Las fórmulas que se utilizan para el cálculo de rendimiento, repetibilidad, linealidad y rendimiento normalizado se detallan a continuación:
- ![equation](https://latex.codecogs.com/gif.latex?Repetibilidad%20%3D%20100%20%5Ccdot%20%5Cfrac%7Bdesviacion%20estandar%7D%7Bpromedio%7D)

- ![equation](https://latex.codecogs.com/gif.latex?Rendimiento%20%3D%20%5Cfrac%7Bpromedio%7D%7BmAs%7D)

- ![equation](https://latex.codecogs.com/gif.latex?Linealidad%20%3D%20%5Cfrac%7B100%5Ccdot%20%7Crendimiento2%20-%20rendimiento1%7C%7D%7Brendimiento1%20&plus;%20rendimiento2%7D)

- ![equation](https://latex.codecogs.com/gif.latex?Rendimiento%20normalizado%20%3D%20%5Cfrac%7Bpromedio%28rendimiento1%2C%20rendimiento2%2C%20rendimiento3%29%7D%7B0.6%7D)
