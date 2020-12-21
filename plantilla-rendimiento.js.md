Archivo con funciones que se ejecutan al utilizar la plantilla de resultados de la prueba **Rendimiento: Repetibilidad y Linealidad**, para que esta tenga un aspecto y funcionalidad similar a una planilla de cálculo.
- `actualizarFunciones(selectedObject)`: Actualiza los valores que se calculan automáticamente al editar o ingresar un valor de mAs utilizado.
- `calcularFunciones(selectedObject)`: Calcula y muestra los valores para promedio, desviación estándar, repetibilidad y rendimiento al ingresar o editar una nueva lectura. También actualiza los valores de linealidad (L1 y L2) y rendimiento normalizado en la plantilla.
- `linealidad(r1,r2)`: Calcula la linealidad de dos rendimientos (r1 y r2).
- `rendimientoNormalizado(r1,r2,r3)`: Calcula el rendimiento normalizado, dados tres valores de rendimiento (r2, r2 y r3).
Las fórmulas que se utilizan para el cálculo de rendimiento, repetibilidad, linealidad y rendimiento normalizado se detallan a continuación:
