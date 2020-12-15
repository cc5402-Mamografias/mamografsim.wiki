# __pyKerma__

[Repositorio de pyKerma](https://github.com/cc5402-Mamografias/pyKerma)

Es un servidor Flask necesario para el buen funcionamiento del simulador. Su rol es realizar las siguientes operaciones:
- Generación de imágenes de mamografías
- Cálculo del kerma en el aire

Estas necesitan una gran cantidad de datos y fórmulas para realizar los cálculos necesarios. Para evitar tener código muerto (cuando la prueba a realizar no involucra kerma o imágenes) y datos en memoria inútiles, este procesamiento se delega a pyKerma.

## Cálculo de kerma

Realizar una petición GET al subdirectorio `/kerma` del server con los siguientes parámetros:
- `mas` decimal entre 10 y 200
- `kv` decimal entre 22 y 35
- `filtro` uno de los siguientes strings: `mo`, `rh`, `w`
- `anodo` uno de los siguientes strings: `mo`, `rh`, `al`, `ag`

Se obtiene un json con el atributo kerma y su valor.

## Generación de imágenes

Realizar una petición GET al subdirectorio `/prueba_imagen` del server con los siguientes parámetros:
- `imagen` uno de los siguientes strings: `campo_plano`, `objeto_contraste`
- `mancha` entero entre 0 y 4
- `lineas` entero entre 0 y 4
- `l_sentido` uno de los siguientes strings: `ver`, `hor`
- `ruido` entero entre 0 y 4
- `contraste` entero entre 0 y 4

Se obtiene una imagen en base64