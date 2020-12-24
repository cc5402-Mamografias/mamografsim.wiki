Archivo encargado de convertir los errores guardados en la base de datos a valores que se pasan al [mamógrafo](maquina.js).
La estructura de un error es la siguiente:

```
<tipo_error>: {
  "valores_base": {
    <intensidad1>: {
      "valor": <valor_error>,
      "direccion": <dirección>,
      "limite": <limite>,
      "correcto": <correcto>
    },
    <intensidad2>: { ... },
    ...
  }
}
```

A continuación se explican las distintas variables relevantes:
- `<tipo_error>`: String con el que se accede al error. Ej: `"ErrorFuerzaMedida"`.
- `<intensidad1>`: String que señala la intensidad del error: Ej: `"Bajo"`. Es el valor que se tiene guardado en la base de datos. Son todos los valores `x` del error, como se explica en el árticulo [Agregar errores](Agregar-errores).
- `<valor_error>`: Si no es un arreglo, se entrega como valor del error. Si es un arreglo (de 2 números), es el rango del error.
- `<dirección>`: Necesario si `<valor_error>` es un arreglo. Es `"Adentro"` o `"Afuera"` si el valor está en o fuera del rango respectivamente.
- `<limite>`: Necesario si `<dirección>` es `"Afuera"`. Arreglo de 2 números que establece los dos rangos externos del valor de error.
- `<correcto>`: Booleano que indica si un simulador con este error pasa la prueba o no.

Un error se obtiene a través de la función `getError(tipo, intensidad)`.