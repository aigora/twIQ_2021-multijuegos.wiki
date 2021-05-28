**PROGRAMA MULTIJUEGOS**

***
Este programa te permitirá jugar a una serie de multijuegos, tú solo o bien acompañado de un amigo. Algunos de los juegos disponibles son el piedra, papel o tijera; el 3 en raya o las adivinanzas. Además, cuando acabes de jugar se generaran una serie de ficheros en los que se guardaran datos entre los que se incluyen el número de partidas jugadas o las victorias. También podrás acceder a una comparación de todos los jugadores de la partida activa.

***
**CREACION Y OBJETIVOS**
***
El programa ha sido creado con el lenguaje de programación "C", utilizando el entorno "Dev++".
El objetivo de nuestro equipo ha sido presentar un programa que permita entretenerse con a cualquier persona de una forma sencilla y dinámica. Pero sobre todo esta enfocado a las nuevas generaciones, ya que hemos combinado las nuevas tecnologías con juegos clásicos que, tal vez, de la forma habitual no les habrían resultado tan atractivos.

***
**ESTRUCTURA PROGRAMA**
***
Librerías:

> ![Librerias](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Librerias.PNG)
* **<stdio.h>**:  Introduce las funciones de entrada/salida de datos entre el programa y el teclado o pantalla respectivamente. También contiene definiciones de macros y constantes.
* **<stdlib.h>**:  Permite la asignación dinámica de memoria mediante funciones especiales. Además de otros comandos de ordenación, control de procesos y búsqueda.
* **<string.h>**:  Incluye funciones de manejo común de cadenas de caracteres, como copiar, cambiar caracteres o comparar cadenas.

***
Estructuras:
> ![Estructura](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Estructuras.PNG)
* En la estructura se almacenan los datos de cada jugador introducido durante la partida. Almacena el nombre, el número dede partidas jugadas totales y a cada juego y las victorias logradas.

***
Funciones:
> ![Funciones](https://github.com/aigora/twIQ_2021-multijuegos/blob/master/Wiki%20Fotos/Funciones.PNG)
1. ExisteJugador: comprueba si el nombre del jugador ya ha sido introducido anteriormente mediante la función "strcmp". Si ya ha jugado anteriormente devuelve un 0.
2. NuevoJugador: crea un nuevo jugador en uno de los espacios disponibles de la estructura agregando el nombre introducido e inicializando a 0 el resto de las variables.
3. TresEnRaya: muestra por pantalla un tablero y asigna a cada casilla un número. Después permite a cada jugador ir sustituyendo el número que elijan por su ficha (cruces o círculo). Va realizando comparaciones entre las casillas adyacentes hasta que 3 coinciden con el mismo símbolo, venciendo el jugador que haya logrado esto. 
4. Adivinanzas: aparece una adivinanza seguida de unas posibles respuestas y cuando el jugador elige la correcta suma un punto. Después lanza un mensaje en función del número de respuestas acertadas.
5. PiedraPapelTijera: permite a un jugador elegir un número del menú (asignado a piedra, papel o tijera) y aleatoriamente escoge el número que elegirá la máquina. Los compara siguiendo el criterio del juego clásico y muestra quién es el vencedor. Cada vez que gana el jugador suma una victoria.
6. PiedraPapelTijera2: permite que dos jugadores elijan cada uno una letra (asignada a piedra, papel o tijera). Después las compara siguiendo el criterio del juego clásico y muestra quién es el vencedor. El jugador que gana suma una victoria cada vez.
7. AperturaFichero: busca el nombre del fichero elegido y, si existe, imprime por pantalla los datos que este contiene.