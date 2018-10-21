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

funcion “comerAlfil”(“color”, dato del apuntador “ubicacionHorizontal”, dato del apuntador “ubicacionVertical”, %%Los 
datos de todas las piezas (ubicación horizontal, ubicación vertical, color)%%)

            funcion “ImprimirTabl”()

}

        función “detectarJaqueRey”()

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
