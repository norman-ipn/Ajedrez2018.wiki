
Integrantes: 

-Heyver Giovanni Toral Díaz

-Tzintzun Gonzalez David

-Luis Jesús Nava Clemente 

-Cruz Ramírez Manuel Esaú

-Ramírez Garrido Ángel Alejandro


# Módulos
## _8.   Delimitar un movimiento por jugador_
### 8.1 Establecer Turnos
#### 8.1.1 El jugador con las piezas blancas inicia el juego
#### 8.1.2 Como saber si el jugador ya movió
### 8.2 Limitar un movimiento por turno
#### 8.2.1 Cambio de jugador al mover
#### 8.2.1.1 Como saber si el jugador ya movió

## _9.   Condiciones para fin de partida_
### 9.1 Jaque Mate
#### 9.1.1 Saber si puede salir del Jaque o no
#### 9.1.2 Saber si está en Jaque
#### 9.1.3 Si el rival se quiere rendir antes de que acabe o se tenga un jaque
##### 9.1.3.1 Como decidir que quiero rendirme

### 9.2 Tablas
#### 9.2.1 Jaque Perpetuo- Cuando las piezas se encuentran colocadas de modo que el jugador repetirá los mismos jaques hasta el infinito
#### 9.2.2 Repetición de jugadas- Al suceder tres veces la misma jugada por parte de ambos jugadores
#### 9.2.3 Ahogo del rey- Cuando éste quede sin movimiento sin estar en jaque y las otras piezas no tengan movimientos válidos o porque con su movimiento pongan en jaque al rey
#### 9.2.4 Piezas Insuficientes (Rey vs Rey)
#### 9.2.4.1 Determinar el número de piezas que quedan en el juego


<html>
<h1>Funciones: 8.Delimitar un movimiento por jugador</h1> 
<table>
<tr>
  <td><strong>Función</strong></td>
  <td><strong>Tipo de retorno</strong></td>
  <td><strong>Nombre de la funcion</strong></td>
  <td><strong>Parámetros</strong></td>
</tr>
<tr>
  <td>8.1 Establecer Turnos</td>
  <td>int</td>
  <td>establecerTurno</td>
  <td>int (funcion que valide si el moviento es correcto)</td>
</tr>
<tr>
  <td>8.1.1 El jugador con las piezas blancas inicia el juego</td>
  <td>int</td>
  <td>iniciarJuegoConBlancas</td>
  <td>Sin parametos</td>
</tr>
<tr>
  <td>8.1.2 Como saber si el jugador ya movió</td>
  <td>int</td>
  <td>saberCuandoYaMovio</td>
  <td>int (funcion que valide si el moviento es correcto)</td>
</tr>
<tr>
  <td>8.2 Limitar un movimiento por turno</td>
  <td>int</td>
  <td>limitarMovimiento</td>
  <td>sin parametros</td>
</tr>
<tr>
  <td>8.2.1 Cambio de jugador al mover</td>
  <td>int</td>
  <td>cambiarJugador</td>
  <td>sin parametros</td>
</tr>
<tr>
  <td>8.2.1.1 Como saber si el jugador ya movió</td>
  <td>int</td>
  <td>saberCuandoYaMovio</td>
  <td>sin parametros</td>
</tr>
</table>
</html>




<html>
<h1>Funciones: 9.Condiciones para fin de partida</h1> 
<table>
<tr>
  <td><strong>Función</strong></td>
  <td><strong>Tipo de retorno</strong></td>
  <td><strong>Nombre de la funcion</strong></td>
  <td><strong>Parámetros</strong></td>
</tr>
<tr>
  <td>9.1 Jaque Mate</td>
  <td>int</td>
  <td>decidirJaque</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.1.1 Saber si puede salir del Jaque o no</td>
  <td>int</td>
  <td>salirDelJaque</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.1.1.1 Saber si puede capturar a la pieza que lo puso en jaque</td>
  <td>int</td>
  <td>capturarPiezaQueHizoJaque</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.1.2 Saber si está en Jaque</td>
  <td>int</td>
  <td>verificarJaque</td>
  <td>Apuntador a entero de todas las variables a de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.1.3 Si el rival se quiere rendir antes de que acabe o se tenga un jaque</td>
  <td>int</td>
  <td>salirPorRendicion</td>
  <td>char rendición</td>
</tr>
<tr>
  <td>9.1.3.1 Como decidir que quiero rendirme</td>
  <td>int</td>
  <td>decidirRendicion</td>
  <td>char rendición</td>
</tr>
<tr>
  <td>9.2 Tablas</td>
  <td>int</td>
  <td>decidirEmpate</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.2.1 Jaque Perpetuo</td>
  <td>int</td>
  <td>estarEnJaquePerpetuo</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.2.2 Repetición de jugadas-</td>
  <td>int</td>
  <td>hacerEmpatePorRepeticion</td>
  <td>Apuntador a entero de la posición de las piezas que se movieron</td>
</tr>
<tr>
  <td>9.2.3 Ahogo del rey</td>
  <td>int</td>
  <td>ahogarAlRey</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.2.4 Piezas Insuficientes (Rey vs Rey)</td>
  <td>int</td>
  <td>terminarPorPiezasInsuficientes</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>
<tr>
  <td>9.2.4.1 Determinar el número de piezas que quedan en el juego</td>
  <td>int</td>
  <td>determinarNumeroDePiezas</td>
  <td>Apuntador a entero de todas las variables de las piezas de ajedrez</td>
</tr>

</table>
</html>


