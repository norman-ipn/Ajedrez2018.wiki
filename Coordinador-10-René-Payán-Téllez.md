## Integrantes:
* Juárez Martínez Ares Ulises
* Cervantes Lara Fabian
* Ramírez Espinosa Luis Armando

## Modulo a Trabajar:

* Fichas: Rey, torre y peón
* Tiempo
* La funcion siEsta
## Lista de funciones:
| Descripción |Nombre de la función|Parámetros|Retorno|
|--|--|--|--|
|Guarda el tiempo del jugador. La función va a recibir dos datos que serán utilizados como parámetros: una será un entero "tiempo" y otro será un apuntador a entero "tiempoJugador".|`guardarTiempo()`|int tiempo, int *tiempoJugador|void|
|Pausa el tiempo del jugador. La función recibirá únicamente un dato como parámetro, que será un apuntador a entero con el nombre "tiempoJugador". La función regresara un dato de tipo entero `int`.|`pausarTiempo()`|int *tiempoJugador|
|Disminuye el tiempo. La función recibirá únicamente un dato como parámetro, que será un apuntador a entero con el nombre "tiempoJugador". El tipo de dato que la función regresará será `void`.|`disminuirTiempo ()`|int *tiempoJugador|`void`|
|Verifica el movimiento de la Torre. Regresara un `1` si es un movimiento valido y en su defecto regresara un`0` cuando es un movimiento invalido.|`verificarMovimientoTorre()`|int coordenadaPieza, int filaPieza,int coordenadaMovimiento, int filaMovimiento|`int`|
|Verifica el movimiento del Rey. Regresara un `1` si es un movimiento valido y en su defecto regresara un`0` cuando es un movimiento invalido.|`verificarMovimientoRey()`|int coordenadaPieza, int filaPieza,int coordenadaMovimiento, int filaMovimiento|`int`|
|Verifica el movimiento del Peon. Regresara un `1` si es un movimiento valido y en su defecto regresara un`0` cuando es un movimiento invalido.|`verificarMovimientoPeon()`|int coordenadaPieza, int filaPieza,int coordenadaMovimiento, int filaMovimiento|`int`|