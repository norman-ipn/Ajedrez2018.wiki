Adelante :)

* Villena Santiago Carlos Daniel

* Montes Guerrero Daniel

## Módulo a trabajar: 
Tablero

## Nombramiento de funciones: 

* void imprimirTablero ();

* int recibirCoordenadas(   );

* int iniciar juego ();


### Imprimir tablero con la posición actual de las piezas 

###  El orden en que se mandan las piezas es importantes, favor mandar en ese orden.
Simbologia : //=Negra **=Blanco

void
imprimirTablero (int peonBlanco1Columna, int peonBlanco2Columna,
		 int peonBlanco3Columna, int peonBlanco4Columna,
		 int peonBlanco5Columna, int peonBlanco6Columna,
		 int peonBlanco7Columna, int peonBlanco8Columna,
		 int peonBlanco1Fila, int peonBlanco2Fila,
		 int peonBlanco3Fila, int peonBlanco4Fila,
		 int peonBlanco5Fila, int peonBlanco6Fila,
		 int peonBlanco7Fila, int peonBlanco8Fila,
		 int torreBlanco1Columna, int torreBlanco2Columna,
		 int torreBlanco1Fila, int torreBlanco2Fila,
		 int caballoBlanco1Columna, int caballoBlanco2Columna,
		 int caballoBlanco1Fila, int caballoBlanco2Fila,
		 int alfilBlanco1Columna, int alfilBlanco2Columna,
		 int alfilBlanco1Fila, int alfilBlanco2Fila,
		 int reyBlancoColumna, int reyBlancoFila,
		 int reinaBlancoColumna, int reinaBlancoFila,
		 int peonNegro1Columna, int peonNegro2Columna,
		 int peonNegro3Columna, int peonNegro4Columna,
		 int peonNegro5Columna, int peonNegro6Columna,
		 int peonNegro7Columna, int peonNegro8Columna,
		 int peonNegro1Fila, int peonNegro2Fila, int peonNegro3Fila,
		 int peonNegro4Fila, int peonNegro5Fila, int peonNegro6Fila,
		 int peonNegro7Fila, int peonNegro8Fila,
		 int torreNegro1Columna, int torreNegro2Columna,
		 int torreNegro1Fila, int torreNegro2Fila,
		 int caballoNegro1Columna, int caballoNegro2Columna,
		 int caballoNegro1Fila, int caballoNegro2Fila,
		 int alfilNegro1Columna, int alfilNegro2Columna,
		 int alfilNegro1Fila, int alfilNegro2Fila,
		 int reyNegroColumna, int reyNegroFila, int reinaNegroColumna,
		 int reinaNegroFila, int torreBlancoExtra1Columna,
		 int torreBlancoExtra1Fila, int torreBlancoExtra2Columna,
		 int torreBlancoExtra2Fila, int torreBlancoExtra3Columna,
		 int torreBlancoExtra3Fila, int torreBlancoExtra4Columna,
		 int torreBlancoExtra4Fila, int torreBlancoExtra5Columna,
		 int torreBlancoExtra5Fila, int torreBlancoExtra6Columna,
		 int torreBlancoExtra6Fila, int torreBlancoExtra7Columna,
		 int torreBlancoExtra7Fila, int torreBlancoExtra8Columna,
		 int torreBlancoExtra8Fila, int caballoBlancoExtra1Columna,
		 int caballoBlancoExtra1Fila, int caballoBlancoExtra2Columna,
		 int caballoBlancoExtra2Fila, int caballoBlancoExtra3Columna,
		 int caballoBlancoExtra3Fila, int caballoBlancoExtra4Columna,
		 int caballoBlancoExtra4Fila, int caballoBlancoExtra5Columna,
		 int caballoBlancoExtra5Fila, int caballoBlancoExtra6Columna,
		 int caballoBlancoExtra6Fila, int caballoBlancoExtra7Columna,
		 int caballoBlancoExtra7Fila, int caballoBlancoExtra8Columna,
		 int caballoBlancoExtra8Fila, int alfilBlancoExtra1Columna,
		 int alfilBlancoExtra1Fila, int alfilBlancoExtra2Columna,
		 int alfilBlancoExtra2Fila, int alfilBlancoExtra3Columna,
		 int alfilBlancoExtra3Fila, int alfilBlancoExtra4Columna,
		 int alfilBlancoExtra4Fila, int alfilBlancoExtra5Columna,
		 int alfilBlancoExtra5Fila, int alfilBlancoExtra6Columna,
		 int alfilBlancoExtra6Fila, int alfilBlancoExtra7Columna,
		 int alfilBlancoExtra7Fila, int alfilBlancoExtra8Columna,
		 int alfilBlancoExtra8Fila, int reinaBlancoExtra1Columna,
		 int reinaBlancoExtra1Fila, int reinaBlancoExtra2Columna,
		 int reinaBlancoExtra2Fila, int reinaBlancoExtra3Columna,
		 int reinaBlancoExtra3Fila, int reinaBlancoExtra4Columna,
		 int reinaBlancoExtra4Fila, int reinaBlancoExtra5Columna,
		 int reinaBlancoExtra5Fila, int reinaBlancoExtra6Columna,
		 int reinaBlancoExtra6Fila, int reinaBlancoExtra7Columna,
		 int reinaBlancoExtra7Fila, int reinaBlancoExtra8Columna,
		 int reinaBlancoExtra8Fila, int torreNegroExtra1Columna,
		 int torreNegroExtra1Fila, int torreNegroExtra2Columna,
		 int torreNegroExtra2Fila, int torreNegroExtra3Columna,
		 int torreNegroExtra3Fila, int torreNegroExtra4Columna,
		 int torreNegroExtra4Fila, int torreNegroExtra5Columna,
		 int torreNegroExtra5Fila, int torreNegroExtra6Columna,
		 int torreNegroExtra6Fila, int torreNegroExtra7Columna,
		 int torreNegroExtra7Fila, int torreNegroExtra8Columna,
		 int torreNegroExtra8Fila, int caballoNegroExtra1Columna,
		 int caballoNegroExtra1Fila, int caballoNegroExtra2Columna,
		 int caballoNegroExtra2Fila, int caballoNegroExtra3Columna,
		 int caballoNegroExtra3Fila, int caballoNegroExtra4Columna,
		 int caballoNegroExtra4Fila, int caballoNegroExtra5Columna,
		 int caballoNegroExtra5Fila, int caballoNegroExtra6Columna,
		 int caballoNegroExtra6Fila, int caballoNegroExtra7Columna,
		 int caballoNegroExtra7Fila, int caballoNegroExtra8Columna,
		 int caballoNegroExtra8Fila, int alfilNegroExtra1Columna,
		 int alfilNegroExtra1Fila, int alfilNegroExtra2Columna,
		 int alfilNegroExtra2Fila, int alfilNegroExtra3Columna,
		 int alfilNegroExtra3Fila, int alfilNegroExtra4Columna,
		 int alfilNegroExtra4Fila, int alfilNegroExtra5Columna,
		 int alfilNegroExtra5Fila, int alfilNegroExtra6Columna,
		 int alfilNegroExtra6Fila, int alfilNegroExtra7Columna,
		 int alfilNegroExtra7Fila, int alfilNegroExtra8Columna,
		 int alfilNegroExtra8Fila, int reinaNegroExtra1Columna,
		 int reinaNegroExtra1Fila, int reinaNegroExtra2Columna,
		 int reinaNegroExtra2Fila, int reinaNegroExtra3Columna,
		 int reinaNegroExtra3Fila, int reinaNegroExtra4Columna,
		 int reinaNegroExtra4Fila, int reinaNegroExtra5Columna,
		 int reinaNegroExtra5Fila, int reinaNegroExtra6Columna,
		 int reinaNegroExtra6Fila, int reinaNegroExtra7Columna,
		 int reinaNegroExtra7Fila, int reinaNegroExtra8Columna,
		 int reinaNegroExtra8Fila){

{


###  Estructura de las funciones

| Nombre de las funciones     |  Parámetros                 |Tipo de retorno|
| :-------------------------: | :------------------------:  | :-----------: |
| `Recibircoordenas`          | int, la casilla de la pieza que quiere mover y la pieza y a donde la va a mover |     int      |
| `Imprimir tablero` | Recibe las coordenadas de todas las piezas | void () solo impresion de el tablero |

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
- int peonBlanco6Columna = 0;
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
- int peonNegro6Columna = 0;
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






 