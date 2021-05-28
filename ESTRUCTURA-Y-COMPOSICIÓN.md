***
**LIBRERIAS**
***

> ![Librerias](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Librerias.PNG)
1. `<stdio.h>`:  Introduce las funciones de entrada/salida de datos entre el programa y el teclado o pantalla respectivamente. También contiene definiciones de macros y constantes.
2. `<stdlib.h>`:  Permite la asignación dinámica de memoria mediante funciones especiales. Además de otros comandos de ordenación, control de procesos y búsqueda.
3. `<string.h>`: Incluye funciones de manejo común de cadenas de caracteres, como copiar, cambiar caracteres o comparar cadenas.

***
**ESTRUCTURAS**
***
> ![Estructura](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Estructuras.PNG)
* En la estructura se almacenan los datos de cada jugador introducido durante la partida. Almacena el nombre, el número dede partidas jugadas totales y a cada juego y las victorias logradas.

***
FUNCIONES
***
> ![Funciones](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Funciones.PNG)
1. `ExisteJugador`: comprueba si el nombre del jugador ya ha sido introducido anteriormente mediante la función "strcmp". Si ya ha jugado anteriormente devuelve un 0.
2. `NuevoJugador`: crea un nuevo jugador en uno de los espacios disponibles de la estructura agregando el nombre introducido e inicializando a 0 el resto de las variables.
3. `TresEnRaya`: muestra por pantalla un tablero y asigna a cada casilla un número. Después permite a cada jugador ir sustituyendo el número que elijan por su ficha (cruces o círculo). Va realizando comparaciones entre las casillas adyacentes hasta que 3 coinciden con el mismo símbolo, venciendo el jugador que haya logrado esto. 
4. `Adivinanzas`: aparece una adivinanza seguida de unas posibles respuestas y cuando el jugador elige la correcta suma un punto. Después lanza un mensaje en función del número de respuestas acertadas.
5. `PiedraPapelTijera`: permite a un jugador elegir un número del menú (asignado a piedra, papel o tijera) y aleatoriamente escoge el número que elegirá la máquina. Los compara siguiendo el criterio del juego clásico y muestra quién es el vencedor. Cada vez que gana el jugador suma una victoria.
6. `PiedraPapelTijera2`: permite que dos jugadores elijan cada uno una letra (asignada a piedra, papel o tijera). Después las compara siguiendo el criterio del juego clásico y muestra quién es el vencedor. El jugador que gana suma una victoria cada vez.
7. `AperturaFichero`: busca el nombre del fichero elegido y, si existe, imprime por pantalla los datos que este contiene.

***
FICHEROS
***
> En este programa, los ficheros se utilizan para almacenar los datos de las partidas. Hay dos tipos de ficheros: de cada juego y general.
* Los primeros, están incluidos dentro de la función de cada juego. Después de jugar, en ellos se puede encontrar el nombre de la persona que ha jugado, el número de veces que lo ha hecho y las victorias y/o empates que ha logrado. En la opción multijugador aparecen dichos datos para ambos. 
> > Estos son unos ejemplos de cada uno:

>>  ![Fich1jug](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Ficheros/Fich1jug.PNG)
>  > ![Fich2jug](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Ficheros/Fich2jug.PNG)
* El segundo se genera desde el menú `int main`, justo antes de abandonar el programa. En el se puede encontrar un resumen a modo de tabla de todas las partidas jugadas por todos los jugadores, tanto individuales como multijugador.
> > ![](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Ficheros/FichGeneral.PNG)