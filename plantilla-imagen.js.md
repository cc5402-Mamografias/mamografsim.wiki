## Descripción General

Archivo con funciones que se ejecutan al utilizar la plantilla de resultados de la prueba **Control de Calidad de un Objeto de Prueba y Artefactos en el Receptor de Imagen**, para que esta tenga un aspecto y funcionalidad similar a una planilla de cálculo.

## Funciones  

### actualizar_funciones(SelectedObject): 
Se llama cuando se modifica el valor de A, B o C dentro de la plantilla de resultados de la prueba de imagen. Actualiza el valor que se muestra en la casilla de SDNR.

### calcular_SDNR(SelectedObject):
Calcula SDNR según los valores de A, B y C ingresados en la plantilla de resultados de la prueba de imagen.

## Fórmula 
Siendo A el VPM del disco, B el VPM del fondo y C la desviación estándar del fondo, se calcula SDNR como |B-A|/C.