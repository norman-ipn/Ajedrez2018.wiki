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
|--|--|--|--|
### verificarMovimientoTorre  /  verificarMovimientoRey  /  verificarMovimientoPeon
Cada una de las funciones anteriores trabajarán con los mismos parámetros, y regresarán tipos de datos enteros. Estos parámetros son "coordenadaPieza", "filaPieza", "coordenadaMovimiento" y "filaMovimiento", todos del tipo entero.