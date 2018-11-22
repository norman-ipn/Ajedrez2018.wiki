## Integrantes:
* Juárez Martínez Ares Ulises
* Cervantes Lara Fabian
* Ramírez Espinosa Luis Armando

## Modulo a Trabajar:

* Fichas: Rey, torre y peón
* Tiempo
* La funcion siEsta
## Lista de funciones:
| Descripción |Nombre de la función|Parámetros|Retorno|Encargado|Notas|
|--|--|--|--|--|--|
|Guarda el tiempo del jugador. La función va a recibir dos datos que serán utilizados como parámetros: una será un entero "tiempo" y otro será un apuntador a entero "tiempoJugador".|`guardarTiempo()`|int tiempo, int *tiempoJugador|void|Ares Ulises Juarez Martinez||

|Pausa el tiempo del jugador. La función recibirá únicamente un dato como parámetro, que será un apuntador a entero con el nombre "tiempoJugador". La función regresara un dato de tipo entero `int`.|`pausarTiempo()`|int *tiempoJugador|`int`|Ares Ulises Juarez Martinez||

|Disminuye el tiempo. La función recibirá únicamente un dato como parámetro, que será un apuntador a entero con el nombre "tiempoJugador". El tipo de dato que la función regresará será `void`.|`disminuirTiempo ()`|int *tiempoJugador|`void`|Ares Ulises Juarez Martinez||

|Verifica el movimiento de la Torre. Regresara un `1` si es un movimiento valido y en su defecto regresara un`0` cuando es un movimiento invalido.|`verificarMovimientoTorre()`|int tablero[8][8], int coordenadaPieza, int filaPieza,int coordenadaMovimiento, int filaMovimiento|`int`|René Payán Téllez||

|Verifica el movimiento del Rey. Regresara un `1` si es un movimiento valido y en su defecto regresara un`0` cuando es un movimiento invalido.|`verificarMovimientoRey()`|int tablero[8][8], int coordenadaPieza, int filaPieza,int coordenadaMovimiento, int filaMovimiento|`int`|Ramírez Espinosa Luis Armando||

|Verifica el movimiento del Peon. Regresara un `1` si es un movimiento valido y en su defecto regresara un`0` cuando es un movimiento invalido.|`verificarMovimientoPeon()`|int tablero[8][8], int coordenadaPieza, int filaPieza,int coordenadaMovimiento, int filaMovimiento|`int`|Fabian Cervantes||

|Comprueba si existe una pieza en la posicion. Si se encuentra una pieza regresara un `1`, en caso de que una pieza se encuentre en la posicion, si no regresara un `0`.|`siEsta()`|int filaPiezaComp, int columnaPiezaComp,int filaPieza1, int columnaPieza1,int filaPieza2, int columnaPieza2,int filaPieza3, int columnaPieza3,int filaPieza4, int columnaPieza4,int filaPieza5, int columnaPieza5,int filaPieza6, int columnaPieza6,int filaPieza7, int columnaPieza7,int filaPieza8, int columnaPieza8,int filaPieza9, int columnaPieza9,int filaPieza10, int columnaPieza10,int filaPieza11, int columnaPieza11,int filaPieza12, int columnaPieza12,int filaPieza13, int columnaPieza13,int filaPieza14, int columnaPieza14,int filaPieza15, int columnaPieza15,int filaPieza16, int columnaPieza16,int filaPieza17, int columnaPieza17,int filaPieza18, int columnaPieza18,int filaPieza19, int columnaPieza19,int filaPieza20, int columnaPieza20,int filaPieza21, int columnaPieza21,int filaPieza22, int columnaPieza22,int filaPieza23, int columnaPieza23,int filaPieza24, int columnaPieza24,int filaPieza25, int columnaPieza25,int filaPieza26, int columnaPieza26,int filaPieza27, int columnaPieza27,int filaPieza28, int columnaPieza28,int filaPieza29, int columnaPieza29,int filaPieza30, int columnaPieza30,int filaPieza31, int columnaPieza31,int filaPieza32, int columnaPieza32,int filaPieza33, int columnaPieza33,int filaPieza34, int columnaPieza34,int filaPieza35, int columnaPieza35,int filaPieza36, int columnaPieza36,int filaPieza37, int columnaPieza37,int filaPieza38, int columnaPieza38,int filaPieza39, int columnaPieza39,int filaPieza40, int columnaPieza40,int filaPieza41, int columnaPieza41,int filaPieza42, int columnaPieza42,int filaPieza43, int columnaPieza43,int filaPieza44, int columnaPieza44,int filaPieza45, int columnaPieza45,int filaPieza46, int columnaPieza46,int filaPieza47, int columnaPieza47,int filaPieza48, int columnaPieza48,int filaPieza49, int columnaPieza49,int filaPieza50, int columnaPieza50,int filaPieza51, int columnaPieza51,int filaPieza52, int columnaPieza52,int filaPieza53, int columnaPieza53,int filaPieza54, int columnaPieza54,int filaPieza55, int columnaPieza55,int filaPieza56, int columnaPieza56,int filaPieza57, int columnaPieza57,int filaPieza58, int columnaPieza58,int filaPieza59, int columnaPieza59,int filaPieza60, int columnaPieza60,int filaPieza61, int columnaPieza61,int filaPieza62, int columnaPieza62,int filaPieza63, int columnaPieza63,int filaPieza64, int columnaPieza64|int|Juárez Martínez Ares Ulises|Esta funcion fue deprecada posterior al cambio en la forma que se va a llevar el tablero|