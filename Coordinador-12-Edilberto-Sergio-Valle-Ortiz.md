### Hola a todos soy Sergio , trabajaremos muy bien juntos.
##
* Esteban Raymundo Olmedo Ramírez

* Gabriel Graciano Herrera

Equipo dinamita 🔥 😈 💯 🤠 🧙🏾 🤙🏻 🤟🏽 💎 🍆

# 
## Condiciones para ganar/empatar/perder
# Lista de funciones:
| Nombre                      | Nombre de la función       |  Parámetros  |Tipo de retorno|
| :-------------------------: | :------------------------: |:---------:   | :-----------: |
| `Jaque Mate`                | validarJaqueMate           |Posición de todas las piezas|     int       |
| `Rendirse`                  | cederElJuego               | Para activar esta función se necesita recibir un comando por parte del usuario en su respectivo turno   |     int       |
| `Reiniciar`                 | reiniciar                  |Para activar esta función se necesita recibir un comando por parte del usuario y también la posición de todas las piezas|     int       |
| `Movimientos limite`        | validarLimiteDeMovimientos | Numero de movimientos en los que no ha habido ninguna captura o movimiento de un peón           |     int       |
| `Tablas por ahogado`        | validarTablasPorAhogado    |Posición de las todas las piezas|     int       |
| `Insuficiencia de material` | validarPiezasSuficientes   | Cantidad y tipo de piezas que quedan por equipo             |     int       |

# Estructura del trabajo:
| Tarea            | Persona(s) a realizarla      |  Trabajo a realizar  |
| :-------------------------: | :------------------------: |:---------:   | 
| `Jaque Mate`                | *Esteban *Gabriel *Sergio          |Para realizar el Jaque Mate se necesita de la función Jaque, inmediatamente que esta entra se necesitan evaluar las alternativas de que si el rey en estado de Jaque puede moverse a una posición fuera de este o si alguna pieza aliada pueda culminarlo comiéndose  la pieza que esta haciendo el jaque o interponiéndose entre las casillas disponibles del rey y esa pieza, si no existe ninguna de estas alternativa entrara el Jaque Mate lo que le dará la victoria al jugador que lo está haciendo . |
| `Rendirse`                  | *Esteban              | Se necesita de una entrada del comando Rendirse de un jugador en turno, una vez hecha esta el juego le dará la victoria al otro jugador.     |
| `Reiniciar`                 | *Esteban *Sergio|Para poder reiniciar el juego se necesita de una entrada del comando Reiniciar, una vez hecha esta el juego comenzara desde el inicio, desde luego con las piezas y el tiempo en su posición inicial.|  
| `Movimientos limite`        | *Gabriel *Sergio | Una partida acabara en tablas(empate) si cada jugador ha hecho los últimos 50 movimientos consecutivos sin que haya habido ningún movimiento de peón o captura de alguna pieza, para esto se necesita que haya una función que vaya incrementando cada vez que no se a hecho esto y que se reinicie a 0 cuando se a hecho.  |
| `Tablas por ahogado`        | *Esteban *Gabriel *Sergio    |Cuando el rey en turno no este en estado de Jaque pero sin embargo no se puede mover a ninguna otra posición y no tiene ningun otro movimiento legal, lo que hace el que el juego termine en tablas (empate).    |
| `Insuficiencia de material` | *Sergio  | Para poder terminar la partida en tablas (empate) por insuficiencia de material se necesita saber el tipo de piezas que quedan como lo son:  rey contra rey; rey contra rey con solo un alfil o un caballo; el rey y u alfil contra el rey y un alfil, con los alfiles en diagonales del mismo color.|  