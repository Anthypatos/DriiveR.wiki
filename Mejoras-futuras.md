# Uso de las señales
Una característica interesante y que daría mayor solidez al juego sería que las señales que
el usuario pronuncia tuvieran un mayor efecto en el juego. Así, si la señal fuera de "izquierda" el
vehículo realizaría un giro hacia dicha dirección, si la señal fuera de "stop" el coche se pararía, y así
sucesivamente. Esto daría un mayor realismo al juego, pero presenta varios problemas. El primero
es que si el coche realizase un giro, el escenario debería cambiar, incluyendo los edificios y objetos
de fondo. Pero la mayor complicación sería encontrar el punto del mapa en el que el coche debe
girar. Además, ¿qué pasaría si el usuario dijese dos señales con poco tiempo de separación entre
ellas? Esto requeriría un código de sincronización bastante complejo. Queda reservado para mejoras
en un futuro.

# Diseño de niveles
Como se mencionó en el apartado "Problemas encontrados", la realización de distintos niveles,
pese a los problemas iniciales que presenta, se considera algo factible y que con seguridad será
implementado en futuras actualizaciones.

# Puntuaciones
Actualmente, las puntuaciones no son ordenadas de mayor a menor cuando son obtenidas o
recuperadas del archivo en el que se encuentran. Este hecho, en principio, tiene una solución sencilla.

# Usabilidad
Actualmente, sólo es posible el control por voz. Se planea la implementación de controles clásicos, aunque tan sólo para los menús.

# Portabilidad a otras plataformas
La aplicación es dependiente del soporte de reconocimiento de voz de Windows, siendo necesaria
la migración del código a otras plataformas si se quiere llevar la aplicación a ellas.

# Realidad Aumentada
Se implementó el prototipo de una escena en la que el usuario debía escanear las distintas
imágenes de señales de tráfico. Se descartó porque se decidió usar señales, las de dirección, cuya
imagen es la misma pero con distinta rotación. Si las imágenes viniesen acompañadas de algún
texto para diferenciarlas podría ser factible, y es una idea muy interesante a implementar.