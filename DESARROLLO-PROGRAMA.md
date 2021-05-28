***
**MENÚ INICIAL**
***
Al lanzar el programa, aparece un menú inicial que presenta 5 opciones diferentes a las que se accede introduciendo un número asignado a cada uno de ellas. Este número es recogido mediante un `scanf` y luego procesado por una sentencia `if-else`.
![](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/BASE%20PROGRAMA/BASE.PNG)
***
OPCIÓN 1
***
Permite a un único jugador introducir su nombre y comprueba si ha jugado antes o no con la función `ExisteJugador`.
Si es válido, le presenta un segundo menú con 3 opciones diferentes a las que se accede introduciendo una letra asignada a cada uno de ellas. Esta es recogido mediante un `scanf` y luego procesado por una sentencia `switch-case`. Las opciones son jugar a un juego, mediante las funciones `Adivinanzas` o `PiedraPapelTijera` o volver al menú anterior. 
![](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/BASE%20PROGRAMA/OPCION%201.PNG)

***
OPCIÓN 2
***
Es muy similar a la opción 1, excepto porque permite agregar dos jugadores en lugar de uno y les ofrece opciones distintas de juego mediante las funciones `TresEnRaya` y `PiedraPapelTijera2`.
![](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/BASE%20PROGRAMA/OPCION%202.PNG)