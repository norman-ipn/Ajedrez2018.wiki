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














 