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

## Pseudocodigo

### moverAlfil

nada “moverAlfil” ( texto “color” [b,N], apuntador entero “ubicación horizontal” [1-8], apuntador entero “ubicación vertical” [1-8], entero “número de lugares a mover”, entero “dirección” [1: derecho frente, 2: izquierdo frente, 3: derecho atrás, 4: izquierdo atrás]){

entero “verificar movimiento”

“verificar movimiento”= funcion “Verificar movimiento válido de cada pieza” ()

si “verificar movimiento” es igual a [1]{

    imprimir “No se puede realizar el movimiento”

}

Pero si no {

si “direccion” es igual a [1] entonces{

    dato del apuntador “ubicación vertical”= (dato del apuntador ”ubicacion vertical”)+”numero de lugares a mover”

    dato del apuntador “ubicacion horizontal” = (dato del apuntador “ubicacion horizontal”) + “numero de lugares a mover”

}

pero si “direccion” es igual a [2] entonces{

    dato del apuntador “ubicación vertical”= (dato del apuntador ”ubicacion vertical”)+”numero de lugares a mover”

    dato del apuntador “ubicación horizontal”= (dato del apuntador “ubicación horizontal”-”numero de lugares a mover”

}

pero si “direccion” es igual a [3] entonces{

    dato del apuntador “ubicación vertical”= (dato del apuntador ”ubicacion vertical”)-”numero de lugares a mover”

    dato del apuntador “ubicacion horizontal” = (dato del apuntador “ubicacion horizontal”) + “numero de lugares a mover”

}

pero si “direccion” es igual a [4] entonces{

    dato del apuntador “ubicación vertical”= (dato del apuntador ”ubicacion vertical”)-”numero de lugares a mover”

    dato del apuntador “ubicacion horizontal” = (dato del apuntador “ubicacion horizontal”) - “numero de lugares a mover”

}

si no es ninguna{

    imprimir “esta dando una dirección incorrecta”

}

Si “verificar movimiento“ es igual a [2]{

    funcion “imprimirTabl”()

}

pero si “verificar movimiento” es igual a [3]{

    funcion “comerAlfil”(“color”, dato del apuntador “ubicación horizontal”, dato del apuntador “ubicación vertical”)

    funcion “ImprimirTabl”()
}

}

retornar 0;

}

## comerAlfil

Nada “comerAlfil” ( texto “color” [b,n], entero “ubicación horizontal” [1-8], entero “ubicación vertical” [1-8], apuntador entero “horizontalpion1” [1-8], apuntador entero “verticalpion1” [1-8] texto “colorpion1” [b,n], ... //Hacer esto con todas las piezas del tablero){

Si “color”==”colorpion1” && “ubicación horizontal”==dato del apuntador “horizontalpion1” && “ubicación vertical”==dato del apuntador “verticalpion1” entonces {

Dato del apuntador “horizontalpion1” = 0

Dato del apuntador “verticalpion1” = 0

}

//Hacer esto con las demás piezas

Retorno 0

}

//El código funciona igual en todas las funciones de este tipo
