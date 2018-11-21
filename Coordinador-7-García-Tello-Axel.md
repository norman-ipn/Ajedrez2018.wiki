Las personas que gusten estar en este grupo de trabajo, favor de colocar sus nombres a continuación:

*Pérez López Christian Emmanuel

*Esquivel Ventura Yaron David

*Jimenez Fernandez Pidal Alan

*García García Cesar

**Piezas a programar: Rey, Reina, Alfil**

## Nombramiento de las funciones:

    Alfil

moverAlfil (Emmanuel)

comerAlfil (Alan)

hacerJaqueAlfil (Emmanuel)

    Rey

moverRey (Axel)

comerRey (Yaron)

detectarJaqueRey (Alan)

enrocar (Axel)

    Reina

moverReina (Cesar)

comerReina (Yaron)

hacerJaqueReina (Cesar)

## Entradas y salidas de cada función

**moverAlfil**

_Entradas_

apuntador entero "ubicacionHorizontal" [1-8]

apuntador entero "ubicacionVertical" [1-8]

entero "nuevaUbicacionHorizontal" [1-8]

entero "nuevaUbicacionVertical" [1-8]

apuntador entero "movimientosLimite"

_Dependencias de otras funciones_

verificarMovimientoAlfil()

_Salidas_

[0] si no se puede mover la pieza

[1] si se movio la pieza

[2] Si se movio la pieza pero comio una pieza enemiga (llamar detectarJaqueRey de forma manual)

**comerAlfil**

_Entradas_

texto "color" [b,n]

numero entero "ubicacionHorizontal" [1-8]

numero entero "ubicacionVertical" [1-8]

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

_Acciones_

Cambia las coordenadas de la pieza comida a [0,0] marcandola como eliminada

**hacerJaqueAlfil**

_Entradas_

Texto "colorAlfil" [b,n]

numero entero "ubicacionHorizontal" [1-8]

numero entero "ubicacionVertical" [1-8]

numero entero "ubicacionReyHorizontal" [1-8]

numero entero "ubicacionReyVerical" [1-8]

_Dependencias de otras funciones_

verificarMovimientoAlfil()

_Acciones_

Manda a imprimir un mensaje de error si el rey esta en jaque

_Salidas_

[0] si no hay jaques

[1] si el rey blanco esta en jaque

[2] si el rey negro esta en jaque

**moverRey**

_Entradas_

Apuntador entero "ubicacionHorizontal" [1-8]

Apuntador entero "ubicacionVertical" [1-8]

Entero "nuevaUbicacionHorizontal" [1-8]

Entero "nuevaUbicacionVertical" [1-8]

Apuntador entero "movimientosLimite"

Apuntador entero "contadorMovimientoRey"

_Dependencias de otras funciones_

verificarMovimientoRey()

_Salidas_

[0] si no se pudo mover la pieza

[1] Si se pudo mover la pieza

[2] si se pudo mover la pieza pero comiendo una pieza enemiga (llamar a detectarJaqueRey de forma manual)

**comerRey**

_Entradas_

texto "color" [b,n]

numero entero "ubicacionHorizontal" [1-8]

numero entero "ubicacionVerical" [1-8]

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

_Acciones_

Cambia las coordenadas de la pieza comida a [0,0] marcandola como eliminada

**detectarJaqueRey**

_Entradas_

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

_Dependencia de otras funciones_

hacerJaquePeon()

hacerJaqueTorre()

hacerJaqueCaballo()

hacerJaqueAlfil()

hacerJaqueReina()

_Salidas_

[0] si no hay jaques

[1] si el rey blanco esta en jaque

[2] si el rey negro esta en jaque

**moverReina**

_Entradas_

Apuntador entero "ubicacionHorizontal" [1-8]

Apuntador entero "ubicacionVertical" [1-8]

Entero "nuevaUbicacionHorizontal" [1-8]

Entero "nuevaUbicacionVertical" [1-8]

Apuntador entero "movimientosLimite"

_Dependencias de otras funciones_

verificarMovimientoReina()

_Salidas_

[0] si no se pudo mover la pieza

[1] si se pudo mover la pieza

[2] si se pudo mover la pieza pero comiendo una pieza enemiga (llamar a la función detectarJaqueRey de forma manual)

**comerReina**

_Entradas_

texto "color" [b,n]

numero entero "ubicacionHorizontal" [1-8]

numero entero "ubicacionVerical" [1-8]

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

_Acciones_

Cambia las coordenadas de la pieza comida a [0,0] marcandola como eliminada

**hacerJaqueReina**

_Entradas_

Texto "colorReina"

Numero entero "ubicacionHorizontal" [1-8]

Numero entero "ubicacionVertical" [1-8]

Numero entero "ubicacionReyHorizontal" [1-8]

Numero entero "ubicacionReyVertical" [1-8]

_Dependencias con otra funciones_

verificarMovimientoReina()

_Acciones_

Manda un mensaje de que el rey esta en jaque

_Salidas_

[0] si no hay jaques

[1] si el rey blanco esta en jaque

[2] si el rey negro esta en jaque

**enrocar**

_Entras_

entero "contadorMovimientosRey"

entero "contadorMovimientosTorre"

Apuntador entero "ubicacionHorizontalRey"

Apuntador entero "ubicacionHorizontalTorre"

Apuntador entero "movimientosLimite"

_Salida_

[0] si no se pudo hacer el enroque

[1] si se hiso el enroque