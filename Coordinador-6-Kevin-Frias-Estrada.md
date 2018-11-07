Adelante :)

* Villena Santiago Carlos Daniel

* Montes Guerrero Daniel

## Módulo a trabajar: 
Tablero

## Nombramiento de funciones: 

### Recibir la posicion de la pieza que quieres mover 

recibirCoordenadas(   ){

}

### Imprimir tablero con la posición actual de las piezas 

imprimirTablero(int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int,int){

{


###  Estructura de las funciones

| Nombre de las funciones     |  Parámetros                 |Tipo de retorno|
| :-------------------------: | :------------------------:  | :-----------: |
| `Recibircoordenas`          | int, la casilla de la pieza que quiere mover y la pieza y a donde la va a mover |     int      |
| `Imprimir tablero` | int de confirmacion de que el movimiento es correcto por parte del equipo de movimeinto | void () solo impresion de el tablero |

### Variables Para iniciar un contador

- int contadorMovimientoReyBlanco = 0; 
- int contadorMovimientoReyNegro = 0; 
- int contadorMovimientoTorreBlanco1 = 0; 
- int contadorMovimientoTorreBlanco2 = 0; 
- int contadorMovimientoTorreNegro1 = 0; 
- int contadorMovimientoTorreNegro2 = 0; 


## Nombramiento e Inicialización de Piezas: 


### Piezas iniciales Blancas
- int torreBlanco1Columna = 0;
- int torreBlanco1Fila = 0;
- int caballoBlanco1Columna = 0;
- int caballoBlanco1Fila = 0;
- int alfilBlanco1Columna = 0;
- int alfilBlanco1Fila = 0;
- int reinaBlancoColumna = 0;
- int reinaBlancoFila = 0;
- int reyBlancoColumna = 0;
- int reyBlancoFila = 0;
- int torreBlanco2Columna = 0;
- int torreBlanco2Fila = 0;
- int caballoBlanco2Columna = 0;
- int caballoBlanco2Fila = 0;
- int alfilBlanco2Columna = 0;
- int alfilBlanco2Fila = 0;
- int peonBlanco1Columna = 0;
- int peonBlanco1Fila = 0;
- int peonBlanco2Columna = 0;
- int peonBlanco2Fila = 0;
- int peonBlanco3Columna = 0;
- int peonBlanco3Fila = 0;
- int peonBlanco4Columna = 0;
- int peonBlanco4Fila = 0;
- int peonBlanco5Columna = 0;
- int peonBlanco5Fila = 0;
- int peonBlanco16Columna = 0;
- int peonBlanco6Fila = 0;
- int peonBlanco7Columna = 0;
- int peonBlanco7Fila = 0;
- int peonBlanco8Columna = 0;
- int peonBlanco8Fila = 0;

### Piezas Extra Blancas

| Torres                    | Caballos                     | Alfiles                     |Reinas                     |
| :------------------------:| :-------------------------:  | :------------------------: |  :-----------------------: |
| int torreBlancoExtra1Columna = 0;| int caballoBlancoExtra1Columna = 0; | int alfilBlancoExtra1Columna = 0; | int reinaBlancoExtra1Columna = 0; |
| int torreBlancoExtra1Fila = 0;| int caballoBlancoExtra1Fila = 0; | int alfilBlancoExtra1Fila = 0; | int reinaBlancoExtra1Fila = 0; |
| int torreBlancoExtra2Columna = 0;| int caballoBlancoExtra2Columna = 0; | int alfilBlancoExtra2Columna = 0; | int reinaBlancoExtra2Columna = 0; |
| int torreBlancoExtra2Fila = 0;| int caballoBlancoExtra2Fila = 0; | int alfilBlancoExtra2Fila = 0; | int reinaBlancoExtra2Fila = 0; | 
| int torreBlancoExtra3Columna = 0;| int caballoBlancoExtra3Columna = 0; | int alfilBlancoExtra3Columna = 0; | int reinaBlancoExtra3Columna = 0; |
| int torreBlancoExtra3Fila = 0;| int caballoBlancoExtra3Fila = 0; | int alfilBlancoExtra3Fila = 0; | int reinaBlancoExtra3Fila = 0; | 
| int torreBlancoExtra4Columna = 0;| int caballoBlancoExtra4Columna = 0; | int alfilBlancoExtra4Columna = 0; | int reinaBlancoExtra4Columna = 0; |
| int torreBlancoExtra4Fila = 0;| int caballoBlancoExtra4Fila = 0; | int alfilBlancoExtra4Fila = 0; | int reinaBlancoExtra4Fila = 0; | 
| int torreBlancoExtra5Columna = 0;| int caballoBlancoExtra5Columna = 0; | int alfilBlancoExtra5Columna = 0; | int reinaBlancoExtra5Columna = 0; |
| int torreBlancoExtra5Fila = 0;| int caballoBlancoExtra5ColumnaFila = 0; | int alfilBlancoExtra5ColumnaFila = 0; | int reinaBlancoExtra5ColumnaFila = 0; | 
| int torreBlancoExtra6Columna = 0;| int caballoBlancoExtra6Columna = 0; | int alfilBlancoExtra6Columna = 0; | int reinaBlancoExtra6Columna = 0; |
| int torreBlancoExtra6Fila = 0;| int caballoBlancoExtra6Fila = 0; | int alfilBlancoExtra6Fila = 0; | int reinaBlancoExtra6Fila = 0; | 
| int torreBlancoExtra7Columna = 0;| int caballoBlancoExtra7Columna = 0; | int alfilBlancoExtra7Columna = 0; | int reinaBlancoExtra7Columna = 0; |
| int torreBlancoExtra7Fila = 0;| int caballoBlancoExtra7Fila = 0; | int alfilBlancoExtra7Fila = 0; | int reinaBlancoExtra7Fila = 0; | 
| int torreBlancoExtra8Columna = 0;| int caballoBlancoExtra8Columna = 0; | int alfilBlancoExtra8Columna = 0; | int reinaBlancoExtra8Columna = 0; |
| int torreBlancoExtra8Fila = 0;| int caballoBlancoExtra8Fila = 0; | int alfilBlancoExtra8Fila = 0; | int reinaBlancoExtra8Fila = 0; |



### Piezas Iniciales Negras
- int torreNegro1Columna = 0;
- int torreNegro1Fila = 0;
- int caballoNegro1Columna = 0;
- int caballoNegro1Fila = 0;
- int alfilNegro1Columna = 0;
- int alfilNegro1Fila = 0;
- int reinaNegroColumna = 0;
- int reinaNegroFila = 0;
- int reyNegroColumna = 0;
- int reyNegroFila = 0;
- int torreNegro2Columna = 0;
- int torreNegro2Fila = 0;
- int caballoNegro2Columna = 0;
- int caballoNegro2Fila = 0;
- int alfilNegro2Columna = 0;
- int alfilNegro2Fila = 0;
- int peonNegro1Columna = 0;
- int peonNegro1Fila = 0;
- int peonNegro2Columna = 0;
- int peonNegro2Fila = 0;
- int peonNegro3Columna = 0;
- int peonNegro3Fila = 0;
- int peonNegro4Columna = 0;
- int peonNegro4Fila = 0;
- int peonNegro5Columna = 0;
- int peonNegro5Fila = 0;
- int peonNegro16Columna = 0;
- int peonNegro6Fila = 0;
- int peonNegro7Columna = 0;
- int peonNegro7Fila = 0;
- int peonNegro8Columna = 0;
- int peonNegro8Fila = 0;

### Piezas Extra Negras

| Torres                    | Caballos                    | Alfiles                   |Reinas                     |
| :------------------------:| :------------------------:  | :-----------------------: |  :----------------------: |
| int torreBlancoExtra1Columna = 0;| int caballoBlancoExtra1Columna = 0; | int alfilBlancoExtra1Columna = 0; | int reinaBlancoExtra1Columna = 0; |
| int torreNegroExtra1Fila = 0;| int caballoNegroExtra1Fila = 0; | int alfilNegroExtra1Fila = 0; | int reinaNegroExtra1Fila = 0; |
| int torreNegroExtra2Columna = 0;| int caballoNegroExtra2Columna = 0; | int alfilNegroExtra2Columna = 0; | int reinaNegroExtra2Columna = 0; |
| int torreNegroExtra2Fila = 0;| int caballoNegroExtra2Fila = 0; | int alfilNegroExtra2Fila = 0; | int reinaNegroExtra2Fila = 0; | 
| int torreNegroExtra3Columna = 0;| int caballoNegroExtra3Columna = 0; | int alfilNegroExtra3Columna = 0; | int reinaNegroExtra3Columna = 0; |
| int torreNegroExtra3Fila = 0;| int caballoNegroExtra3Fila = 0; | int alfilNegroExtra3Fila = 0; | int reinaNegroExtra3Fila = 0; | 
| int torreNegroExtra4Columna = 0;| int caballoNegroExtra4Columna = 0; | int alfilNegroExtra4Columna = 0; | int reinaNegroExtra4Columna = 0; |
| int torreNegroExtra4Fila = 0;| int caballoNegroExtra4Fila = 0; | int alfilNegroExtra4Fila = 0; | int reinaNegroExtra4Fila = 0; | 
| int torreNegroExtra5Columna = 0;| int caballoNegroExtra5Columna = 0; | int alfilNegroExtra5Columna = 0; | int reinaNegroExtra5Columna = 0; |
| int torreNegroExtra5Fila = 0;| int caballoNegroExtra5ColumnaFila = 0; | int alfilNegroExtra5ColumnaFila = 0; | int reinaNegroExtra5ColumnaFila = 0; | 
| int torreNegroExtra6Columna = 0;| int caballoNegroExtra6Columna = 0; | int alfilNegroExtra6Columna = 0; | int reinaNegroExtra6Columna = 0; |
| int torreNegroExtra6Fila = 0;| int caballoNegroExtra6Fila = 0; | int alfilNegroExtra6Fila = 0; | int reinaNegroExtra6Fila = 0; | 
| int torreNegroExtra7Columna = 0;| int caballoNegroExtra7Columna = 0; | int alfilNegroExtra7Columna = 0; | int reinaNegroExtra7Columna = 0; |
| int torreNegroExtra7Fila = 0;| int caballoNegroExtra7Fila = 0; | int alfilNegroExtra7Fila = 0; | int reinaNegroExtra7Fila = 0; | 
| int torreNegroExtra8Columna = 0;| int caballoNegroExtra8Columna = 0; | int alfilNegroExtra8Columna = 0; | int reinaNegroExtra8Columna = 0; |
| int torreNegroExtra8Fila = 0;| int caballoNegroExtra8Fila = 0; | int alfilNegroExtra8Fila = 0; | int reinaNegroExtra8Fila = 0; |






 