Las personas que gusten estar en este grupo de trabajo, favor de colocar sus nombres a continuación:

*Pérez López Christian Emmanuel

*Esquivel Ventura Yaron David

*Jimenez Fernandez Pidal Alan

*García García Cesar

**Piezas a programar: Rey, Reina, Alfil**

## Nombramiento de las funciones:

    Alfil

moverAlfil

comerAlfil

hacerJaqueAlfil

    Rey

moverRey

comerRey

detectarJaqueRey

    Reina

moverReina

comerReina

hacerJaqueReina

## Entradas y salidas de cada función

**moverAlfil**

_Entradas_

apuntador entero "ubicacionHorizontal" [1-8]

apuntador entero "ubicacionVertical" [1-8]

numero entero "lugaresMover"

numero entero "direccion" [1: derecho-frente, 2: izquierdo-frente, 3: derecho-atras, 4: izquierdo-atras]

_Dependencias de otras funciones_

Verificar movimiento válido de cada pieza () (Nombre sin definir aun)

imprimirTabl()

comerAlfil()

detectarJaqueRey()

_Datos a necesitar para usar otras funciones_

texto "color" [b,n]

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

(A considerar posibles cambios)

_Acciones_

Mueve la pieza de casilla y manda a imprimir el tablero.

En caso de no poder mover la pieza manda un mensaje de error.

Si se puede comer una pieza llama a la funcion encargada de ello.

Por ultimo llama a la funcion que detectar si el rey esta en jaque.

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

numero entero "ubicacionHorizontal" [1-8]

numero entero "ubicacionVertical" [1-8]

numero entero "ubicacionReyHorizontal" [1-8]

numero entero "ubicacionReyVerical" [1-8]

_Dependencias de otras funciones_

Verificar movimiento válido de cada pieza () (Nombre sin definir aun)

_Acciones_

Manda a imprimir un mensaje de error si el rey esta en jaque

**moverRey**

_Entradas_

Apuntador entero "ubicacionHorizontal" [1-8]

Apuntador entero "ubicacionVertical" [1-8]

Numero entero "direccion" [1: derecho-frente, 2: izquierdo-frente, 3: derecho-atrás, 4: izquierdo-atrás, 5: frente, 6: atrás, 7: izquierda, 8: derecha]

_Dependencias de otras funciones_

Verificar movimiento válido de cada pieza () (Nombre sin definir aun)

imprimirTabl()

comerRey()

detectarJaqueRey()

_Datos a necesitar para usar otras funciones_

texto "color" [b,n]

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

(A considerar posibles cambios)

_Acciones_

Mueve la pieza de casilla y manda a imprimir el tablero.

En caso de no poder mover la pieza manda un mensaje de error.

Si se puede comer una pieza llama a la funcion encargada de ello.

Por ultimo llama a la funcion que detectar si el rey esta en jaque.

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

_Acciones_

(Las acciones dependen de las funciones llamadas)

**moverReina**

_Entradas_

Apuntador entero "ubicacionHorizontal" [1-8]

Apuntador entero "ubicacionVertical" [1-8]

Numero entero "lugaresMover"

Numero entero "direccion" [1: derecho-frente, 2: izquierdo-frente, 3: derecho-atrás, 4: izquierdo-atrás, 5: frente, 6: atrás, 7: izquierda, 8: derecha ]

_Dependencias de otras funciones_

Verificar movimiento válido de cada pieza () (Nombre sin definir aun)

imprimirTabl()

comerReina()

detectarJaqueRey()

_Datos a necesitar para usar otras funciones_

texto "color" [b,n]

Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)

_Acciones_

Mueve la pieza de casilla y manda a imprimir el tablero.

En caso de no poder mover la pieza manda un mensaje de error.

Si se puede comer una pieza llama a la funcion encargada de ello.

Por ultimo llama a la funcion que detectar si el rey esta en jaque.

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

Numero entero "ubicacionHorizontal" [1-8]

Numero entero "ubicacionVertical" [1-8]

Numero entero "ubicacionReyHorizontal" [1-8]

Numero entero "ubicacionReyVertical" [1-8]

_Dependencias con otra funciones_

Verificar movimiento válido de cada pieza () (Nombre sin definir aun)

_Acciones_

Da un mensaje de error si el rey esta en jaque

## Pseudocodigo

### moverAlfil

nada “moverAlfil” ( texto “color” [b,N], apuntador entero “ubicacionHorizontal” [1-8], apuntador entero “ubicacionVertical” [1-8], entero “lugaresMover”, entero “direccion” [1: derecho frente, 2: izquierdo frente, 3: derecho atrás, 4: izquierdo atrás], %%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%){

entero “verificarMovimiento”

“verificarMovimiento”= función “Verificar movimiento válido de cada pieza” ()

si “verificarMovimiento” es igual a [1]{

        imprimir “No se puede realizar el movimiento”

}

Pero si no {

si “direccion” es igual a [1] entonces{

            dato del apuntador “ubicacionVertical” += ”lugaresMover”

            dato del apuntador “ubicacionHorizontal” += “lugaresMover”

}

pero si “direccion” es igual a [2] entonces{

            dato del apuntador “ubicacionVertical” += ”lugaresMover”

            dato del apuntador “ubicacionHorizontal” -= ”lugaresMover”

}

pero si “direccion” es igual a [3] entonces{

            dato del apuntador “ubicacionVertical” -= ”lugaresMover”

            dato del apuntador “ubicacionHorizontal” += “lugaresMover”

}

pero si “direccion” es igual a [4] entonces{

            dato del apuntador “ubicacionVertical” -= ”lugaresMover”

            dato del apuntador “ubicacionHorizontal” -= “lugaresMover”

}

si no es ninguna{

            imprimir “esta dando una dirección incorrecta”

}

Si “verificarMovimiento“ es igual a [2]{

            funcion “imprimirTabl”()

}

pero si “verificarMovimiento” es igual a [3]{

            funcion “comerAlfil”(“color”, dato del apuntador “ubicacionHorizontal”, dato del apuntador “ubicacionVertical”, %%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%)

            funcion “ImprimirTabl”()

}

        función “detectarJaqueRey”()

    }

retornar 0;

}

## comerAlfil

Nada “comerAlfil” ( texto “color” [b,n], entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], apuntador entero “peonHorizontal1” [1-8], apuntador entero “peonVertical1” [1-8] texto “peonColor1” [b,n], ... //Hacer esto con todas las piezas del tablero){

     Si “color”!=”peonColor1” && “ubicacionHorizontal”==dato del apuntador “peonHorizontal1” && “ubicacionVertical”==dato del apuntador “peonVertical1” entonces {

          Dato del apuntador “peonHorizontal1” = 0

          Dato del apuntador “peonVertical1” = 0

     }

     //Hacer esto con las demás piezas

     Retorno 0

}

//El código funciona igual en todas las funciones de este tipo

## hacerJaqueAlfil

nada “hacerJaqueAlfil” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]){

entero “verificarMovimiento”

Entero “ubicacionHorizontalCambio” = ”ubicacionHorizontal”

Entero “ubicacionVerticalCambio” = ”ubicacionVertical”

repetir hasta que “ubicacionHorizontalCambio” == [8] o “ubicacionVerticalCambio” == [8]{

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

        si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces{

            imprimir “El rey está en jaque”

            “ubicacionHorizontalCambio” = 8

            “ubicacionVerticalCambio” = 8

        }

        “ubicacionHorizontalCambio”++

        “ubicacionVerticalCambio”++

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

repetir hasta que “ubicacionHorizontalCambio” == [1] o “ubicacionVerticalCambio” == [8] {

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

        si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces{

            imprimir “El rey está en jaque”

            “ubicaciónHorizontalCambio”= 8

            “ubicaciónVerticalCambio”= 8

        }

        “ubicacionHorizontalCambio”--

        “ubicacionVerticalCambio”++

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

repetir hasta que “ubicacionHorizontalCambio” == [8] o “ubicacionVerticalCambio” == [1] {

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

        si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces{

            imprimir “El rey está en jaque”

            “ubicacionHorizontalCambio” = 8

            “ubicacionVerticalCambio” = 8

        }

        “ubicacionHorizontalCambio”++

        “ubicacionVerticalCambio”--

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

repetir hasta que “ubicacionHorizontalCambio” == [1] o “ubicacionVerticalCambio” == [1] {

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

        si “verificarMovimento” != [2] && “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces{

            imprimir “El rey está en jaque”

            “ubicacionHorizontalCambio” = 8

            “ubicacionVerticalCambio” = 8

        }

        “ubicacionHorizontalCambio”--

        “ubicacionVerticalCambio”--

}

Retornar 0

}

## moverRey

Nada “moverRey” (texto “color” [b,N], apuntador entero “ubicacionHorizontal” [1-8], apuntador entero “ubicacionVertical” [1-8], entero “direccion” [1: derecho-frente, 2: izquierdo-frente, 3: derecho-atrás, 4: izquierdo-atrás, 5: frente, 6: atrás, 7: izquierda, 8: derecha], %%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%){

Entero “verificarMovimiento”

“verificarMovimiento”= función “Verificar movimiento válido de cada pieza” ()

Si “verificarMovimiento” == [1] entonces {

Imprimir “no se puede realizar el movimiento”

}

Pero si no{

Si “direccion” == [1] entonces{

    Dato del apuntador “ubicacionHorizontal”++

    Dato del apuntador “ubicacionVertical”++

}

pero si “direccion” == [2] entonces{

    Dato del apuntador “ubicacionHorizontal”--

    Dato del apuntador “ubicacionVertical”++

}

pero si “direccion” == [3] entonces{

    Dato del apuntador “ubicacionHorizontal”++

    Dato del apuntador “ubicacionVertical”--

}
pero si “direccion” == [4] entonces{

    Dato del apuntador “ubicacionHorizontal”--

    Dato del apuntador “ubicacionVertical”--

}

pero si “direccion” == [5] entonces{

    Dato del apuntador “ubicacionVertical”++

}

pero si “direccion” == [6] entonces{

    Dato del apuntador “ubicacionVertical”--

}

pero si “direccion == [7] entonces{

    Dato del apuntador “ubicacionHorizontal”--

}

pero si “direccion” == [8] entonces{

    Dato del apuntador “ubicacionHorizontal”++

}

si no es ninguna{

    imprimir “esta dando una dirección incorrecta”

}

Si “verificarMovimiento“ es igual a [2]{

    función “imprimirTabl”()

}

pero si “verificarMovimiento” es igual a [3]{

    función “comerRey”(“color”, dato del apuntador “ubicacionHorizontal”, dato del apuntador “ubicacionVertical”, %%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%)

    función “ImprimirTabl”()

}

función “detectarJaqueRey”()

}

retornar 0;

}

## comerRey

Nada “comerRey” ( texto “color” [b,n], entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], apuntador entero “peonHorizontal1” [1-8], apuntador entero “peonVertical1” [1-8] texto “peonColor1” [b,n], ... //Hacer esto con todas las piezas del tablero){

Sí “color” != ”peonColor1” && “ubicacionHorizontal” == dato del apuntador “peonHorizontal1” && “ubicacionVertical” == dato del apuntador “peonVertical1” entonces {

Dato del apuntador “peonHorizontal1” = 0

Dato del apuntador “peonVertical1” = 0

}

//Hacer esto con las demás piezas

Retorno 0

}

//El código funciona igual en todas las funciones de este tipo

## detectarJaqueRey

nada “detectarJaqueRey” (%%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%){

    función “hacerJaquePeon” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]) //hacer esto con todos peones del tablero

    función “hacerJaqueTorre” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]) //hacer esto con todas las torres del tablero

    función “hacerJaqueCaballo” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]) //hacer esto con todos los caballos del tablero

    función “hacerJaqueAlfil” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]) //hacer esto con todos los alfiles del tablero

    función “hacerJaqueReina” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]) //hacer esto con todas las reinas del tablero

retornar 0;

}

## moverReina

nada “moverReina” ( texto “color” [b,N], apuntador entero “ubicacionHorizontal” [1-8], apuntador entero “ubicacionVertical” [1-8], entero “lugaresMover”, entero “direccion” [1: derecho-frente, 2: izquierdo-frente, 3: derecho-atrás, 4: izquierdo-atrás, 5: frente, 6: atrás, 7: izquierda, 8: derecha ], %%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%){

entero “verificarMovimiento”

“verificarMovimiento”= función “Verificar movimiento válido de cada pieza” ()

si “verificarMovimiento” es igual a [1] {

        imprimir “No se puede realizar el movimiento”

}

Pero si no {

    si “direccion” es igual a [1] entonces{

        dato del apuntador “ubicacionHorizontal” += ”lugaresMover”

        dato del apuntador “ubicacionVertical” += ”lugaresMover”

    }

    pero si “direccion” es igual a [2] entonces{

        dato del apuntador “ubicacionHorizontal” -= ”lugaresMover”

        dato del apuntador “ubicacionVertical” += ”lugaresMover”

    }

    pero si “direccion” es igual a [3] entonces{

        dato del apuntador “ubicacionHorizontal” += ”lugaresMover”

        dato del apuntador “ubicacionVertical” -= ”lugaresMover”

    }

    pero si “direccion” es igual a [4] entonces{

        dato del apuntador “ubicacionHorizontal” -= ”lugaresMover”

        dato del apuntador “ubicacionVertical” -= ”lugaresMover”

    }

    pero si “direccion” es igual a [5] entonces{

        dato del apuntador “ubicacionVertical” += ”lugaresMover”

    }

    pero si “direccion” es igual a [6] entonces{

        dato del apuntador “ubicacionVertical” -= ”lugaresMover”

    }

    pero si “direccion” es igual a [7] entonces{

        dato del apuntador “ubicacionHorizontal” -= ”lugaresMover”

    }

    pero si “direccion” es igual a [8] entonces{    

        dato del apuntador “ubicacionHorizontal” += ”lugaresMover”

    }

    si no es ninguna{

            imprimir “esta dando una dirección incorrecta”

}

Si “verificarMovimiento“ es igual a [2] {

            función “imprimirTabl”()

}

pero si “verificarMovimiento” es igual a [3] {

    función “comerReina”(“color”, dato del apuntador “ubicacionHorizontal”, dato del apuntador “ubicacionVertical”, %%Los datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%)

    función “ImprimirTabl”()

}

        función “detectarJaqueRey”()

}

Retornar 0

}

## comerReina

nada “comerReina” (texto “color” [b,n], entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], apuntador entero “peonHorizontal1” [1-8], apuntador entero “peonVertical1” [1-8] texto “peonColor1” [b,n], ... //Hacer esto con todas las piezas del tablero){

Si “color” != ”peonColor1” && “ubicacionHorizontal” == dato del apuntador “peonHorizontal1” && “ubicacionVertical” == dato del apuntador “peonVertical1” entonces {

Dato del apuntador “peonHorizontal1” = 0

Dato del apuntador “peonVertical1” = 0

}

//Hacer esto con las demás piezas

Retorno 0

}

//El código funciona igual en todas las funciones de este tipo

## hacerJaqueReina

nada “hacerJaqueReina” (entero “ubicacionHorizontal” [1-8], entero “ubicacionVertical” [1-8], entero “ubicacionReyHorizontal” [1-8], entero “ubicacionReyVertical” [1-8]){

Entero “verificarMovimiento”

Entero “ubicacionHorizontalCambio”=”ubicacionHorizontal”

Entero “ubicacionVerticalCambio”=”ubicacionVertical”

repetir hasta que “ubicacionHorizontalCambio” == [8] o “ubicacionVerticalCambio” == [8] {

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

        si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == “ubicacionHorizontalCambio” && “ubicacionReyVertical” == “ubicacionVerticalCambio”{

            Imprimir “El rey está el jaque"

            “ubicacionHorizontalCambio” = 8

            “ubicacionVerticalCambio” = 8

        }

   “ubicacionHorizontalCambio”++

   “ubicacionVerticalCambio”++

    }

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

Repetir hasta que “ubicacionHorizontalCambio” == [8] {

    “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

    Si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” entonces {

        Imprimir “ El rey está en jaque”

        “ubicacionHorizontalCambio” = 8

    }

    “ubicacionHorizontalCambio”++

    }

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

Repetir hasta que “ubicacionHorizontalCambio” == [8] o “ubicacionVerticalCambio” == [1] {

    “verificarMovimiento”= función “Verificar movimiento válido de cada pieza” ()

    Si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” = “ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces{

        Imprimir “El rey está en jaque”

        “ubicacionHorizontalCambio” = 8

        “ubicacionVerticalCambio” = 8

    }

    “ubicacionHorizontalCambio”++

    “ubicacionVerticalCambio”--

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

Repetir hasta que “ubicacionVerticalCambio” == [1] {

    “verificarMovimiento”= función “Verificar movimiento válido de cada pieza” ()

    Si “verificarMovimiento” != [2] && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces {

        Imprimir “ El rey está en jaque”

        “ubicacionVerticalCambio” = 8

    }

    “ubicacionVerticalCambio”--

}

“ubicacionVerticalCambio” = ”ubicacionVertical”

Repetir hasta que “ubicacionHorizontalCambio” == [1] o “ubicacionVerticalCambio” == [1] {

        “verificarMovimiento”= función “Verificar movimiento válido de cada pieza” ()

    Si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces{

            Imprimir “El rey está en jaque”

            “ubicacionHorizontalCambio” = 8

        “ubicacionVerticalCambio”=8

        }

        “ubicacionHorizontalCambio”--

    “ubicacionVerticalCambio”--

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

Repetir hasta que “ubicacionHorizontalCambio” == [1] {

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

    si “verificarMovimiento” != [2] “ubicacionReyHorizontal” == ”ubicacionHorizontalCambio” entonces{

            Imprimir “El rey está en jaque”

        “ubicacionHorizontalCambio” = 8

    }

        “ubicacionHorizontalCambio”--

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

Repetir hasta que “ubicacionHorizontalCambio” == [1] o “ubicacionVerticalCambio” == [8] {

        “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()

    si “verificarMovimiento” != [2] && “ubicacionReyHorizontal” == “ubicacionHorizontalCambio” && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces {

            Imprimir “El rey está en jaque”

            “ubicacionHorizontalCambio” = 8

        “ubicacionVerticalCambio” = 8

        }

        “ubicacionHorizontalCambio”--

    “ubicacionVerticalCambio”++

}

“ubicacionHorizontalCambio” = ”ubicacionHorizontal”

“ubicacionVerticalCambio” = ”ubicacionVertical”

Repetir hasta que “ubicacionVerticalCambio” == [8] {

    “verificarMovimiento” = función “Verificar movimiento válido de cada pieza” ()    

    si “verificarMovimiento” != [2] && “ubicacionReyVertical” == ”ubicacionVerticalCambio” entonces {

            Imprimir “El rey está en jaque”

        “ubicacionVerticalCambio” = 8

        }

    “ubicacionVerticalCambio”++

}

retorno 0

}

### Mas documentación
https://docs.google.com/document/d/1cORel9KVZJ7mrfXPq-xhxdv2GjJRm9HL1CnLL3EWp-c/edit?usp=sharing