Con la finalidad de que el simulador le resulte más util a sus usuarios, y puedan tener una experiencia más parecida a la que se tendría en una prueba de control de calidad de un mamógrafo de manera presencial se proponen dos features nuevas:

### 1. Permitir descarga de resultados
Para otorgarle a los usuarios la posibilidad de analizar sus resultados con más detenimiento y poder revisar otros contenidos en moodle mientras lo hacen, sería una buena adición al simulador el permitirle a los usuarios descargar (en formato .csv) los resultados que hayan ingresado en una planilla de resultados.

### 2. Fluidez al ingresar resultados en la planilla
En pruebas como la de rendimiento puede resultar engorroso ir realizando mediciones y luego ingresarlas en la planilla de resultado, pues se debe abrir y cerrar la planilla de resultados más de 60 veces antes de finalizar la prueba. Se propone que el tamaño y la posición de la planilla de resultados sea ajustable por el usuario, de tal forma que pueda realizar diferentes mediciones en el mamógrafo e irlas escribiendo en la planilla sin tener que cambiar la interfaz que se le muestra.

### 3. Pantalla de Carga o Feedback Visual al disparar el mamógrafo

Actualmente al realizar un disparo del mamógrafo el simulador no entrega pista visual o auditiva de que se ha realizado un disparo, en ese momento el simulador está realizando request a la API de Pykerma, por lo que la espera puede ser confusa para el usuario. Además realizarun disparo de un mamógrafo real se realiza en 2 pasos, uno donde comienza a girar (preparación) y luego se confirma el disparo. Sería bueno poder emular esta situación. 

### 4. Cambio en el Panel de Control

El panel de control es el encargado de configurar los diferentes parámetros del mamógrafo. En particular se puede ajustar el kV y mAs a utilizar para realizar un disparo. Estos parámetros se pueden cambiar de forma manual (introduciendo el valor que se desea en la casilla que se muestra a la izquierda, o utilizando los botones (+ y -) de la izquierda).

En este momento los botones que se encuentran a la derecha cambian el valor cuando se realiza un click. Se propone permitir el aumento o disminución de estos valores al mantener presionados los botones + y - .

![image](https://user-images.githubusercontent.com/44006272/102793319-7c99ce80-4388-11eb-9829-27c3351665c9.png)
