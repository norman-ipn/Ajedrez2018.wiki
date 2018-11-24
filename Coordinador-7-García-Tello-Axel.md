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

Apuntador entero posicionInicial

Apuntador entero posicionFinal

**comerAlfil**

_Entradas_

Apuntador entero posicionPiezaCome

Apuntador entero posicionPiezaComida

**hacerJaqueAlfil**

_Entradas_

Arreglo entero tablero

Entero filaAlfil

Entero columnaAlfil

Entero filaRey

Entero columnaRey

_Salidas_

[0] si no hay jaques

[1] si el rey blanco esta en jaque

[2] si el rey negro esta en jaque

**moverRey**

_Entradas_

Apuntador entero posicionInicial

Apuntador entero posicionFinal

**comerRey**

_Entradas_

Apuntador entero posicionPiezaCome

Apuntador entero posicionPiezaComida

**detectarJaqueRey**

_Entradas_

arreglo entero tablero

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

Apuntador entero posicionInicial

Apuntador entero posicionFinal

**comerReina**

_Entradas_

Apuntador entero posicionPiezaCome

Apuntador entero posicionPiezaComida

**hacerJaqueReina**

_Entradas_

Arreglo entero tablero

Numero entero filaReina

Numero entero columnaReina

Numero entero filaRey

Numero entero columnaRey

_Salidas_

[0] si no hay jaques

[1] si el rey blanco esta en jaque

[2] si el rey negro esta en jaque

**enrocar**

_Entradas_

Apuntador entero tablero

Entero valorRey
