Se busca compromiso, trabajo y diversión.
## **"La técnica al Servicio de la Patria"**

## Integrantes:
* Luis Ignacio Sánchez López
* Leal Hernandez Cesar
* Gomez Garibay Hiram Alejandro
* De La Cruz Sierra Diana Paola
* Enriquez Rivera Alejandro
* Hernández Hernández Rubén

# Módulos a trabajar:  
### 2. Piezas: 
* PEÓN
* TORRE
* CABALLO

# Nombramiento de Funciones
Funciones Peón:
* moverPeon();
* comerPeon();
* moverInicialmentePeon();
* coronar();
* hacerJaquePeon();

Funciones Torre:
* moverTorre();
* comerTorre();
* hacerJaqueTorre();

Funciones Caballo:
* moverCaballo();
* comerCaballo();
* hacerJaqueCaballo();

# Repartición de Funciones.
<table>
<tr>
<th> Integrantes </th>
<th> Nombre de las funciones </th>
</tr>
<tr>
<td rowspan="5" width="20" height="auto" align="center"> Luis   Madrigal   Hiram </td>
<td> moverPeon </td>
</tr>
<tr><td> moverInicialmentePeon </td></tr>
<tr><td> comerPeon </td></tr>
<tr><td> hacerJaquePeon </td></tr>
<tr><td> coronar </td></tr>
<tr>
<td rowspan="3" width="20" height="auto" align="center"> Rubén   Diana </td>
<td> moverTorre </td>
</tr>
<tr><td> comerTorre </td></tr>
<tr><td> hacerJaqueTorre </td></tr>
<tr>
<td rowspan="3" width="20" height="auto" align="center"> Leal   Alejandro </td>
<td> moverCaballo </td>
</tr>
<tr><td> comerCaballo </td></tr>
<tr><td> hacerJaqueCaballo </td></tr>
</table>

# Funciones Definidas.

## En tabla:

| Nombre de la función | Parámetros / Argumentos | Tipo de Retorno | Descripción del Retorno |
|:-:|:-:|:-:|:-:|
| moverPeon | int[][] tablero, int filaInicialPeon, int columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon | int[][] | Devuelve el tablero modificado |
| comerPeon | int[][] tablero, int filaInicialPeon, int columnaInicialPeon, int filaPiezaAComer, int columnaPiezaAComer | int[][] | Devuelve el tablero modificado |
| moverInicialmentePeon | int[][] tablero, int filaInicialPeon, int columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon | int[][] | Devuelve el tablero modificado |
| coronar | int[][] tablero, int filaInicialPeon, int columnaInicialPeon, int piezaACambiar | int[][] | Devuelve el tablero modificado |
| hacerJaquePeon | int[][] tablero, int filaInicialPeon, int columnaInicialPeon, int filaReyEnemigo, int columnaReyEnemigo | int | 0 - No hay Jaque, 1 - Rey blanco en jaque, 2 - Rey negro en jaque |
| moverTorre | int[][] tablero, int filaInicialTorre, int columnaInicialTorre, int filaDestinoTorre, int columnaDestinoTorre | int[][] | Devuelve el tablero modificado |
| comerTorre | int[][] tablero, int filaInicialTorre, int columnaInicialTorre, int filaPiezaAComer, int columnaPiezaAComer | int[][] | Devuelve el tablero modificado |
| hacerJaqueTorre | int[][] tablero, int filaInicialTorre, int columnaInicialTorre, int filaReyEnemigo, int columnaReyEnemigo | int | 0 - No hay Jaque, 1 - Rey blanco en jaque, 2 - Rey negro en jaque |
| moverCaballo | int[][] tablero, int filaInicialCaballo, int columnaInicialCaballo, int filaDestinoCaballo, int columnaDestinoCaballo | int[][] | Devuelve el tablero modificado |
| comerCaballo | int[][] tablero, int filaInicialCaballo, int columnaInicialCaballo, int filaPiezaAComer, int columnaPiezaAComer | int[][] | Devuelve el tablero modificado |
| hacerJaqueCaballo | int[][] tablero, int filaInicialCaballo, int columnaInicialCaballo, int filaReyEnemigo, int columnaReyEnemigo | int[][] | 0 - No hay Jaque, 1 - Rey blanco en jaque, 2 - Rey negro en jaque |

## En cabeceras:
int[][] **moverPeon**(  
int[][] tablero,
int filaInicialPeon,  
int columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon  
){} 

int[][] **comerPeon**(  
int[][] tablero,  
int filaInicialPeon,  
int columnaInicialPeon,  
int filaPiezaAComer,  
int columnaPiezaAComer  
){} 

int[][] **moverInicialmentePeon**(  
int[][] tablero,  
int filaInicialPeon,  
int columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon  
){}

int[][] **coronar**(  
int[][] tablero,  
int filaInicialPeon,  
int columnaInicialPeon,  
int piezaACambiar  
){}

int **hacerJaquePeon**(  
int[][] tablero,  
int filaInicialPeon,  
int columnaInicialPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int[][] **moverTorre**(  
int[][] tablero,  
int filaInicialTorre,  
int columnaInicialTorre,  
int filaDestinoTorre,  
int columnaDestinoTorre,  
){}

int[][] **comerTorre**(  
int[][] tablero,  
int filaInicialTorre,  
int columnaInicialTorre,  
int filaPiezaAComer,  
int columnaPiezaAComer  
){}

int **hacerJaqueTorre**(  
int[][] tablero,  
int filaInicialTorre,  
int columnaInicialTorre,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int[][] **moverCaballo**(  
int[][] tablero,  
int filaInicialCaballo,  
int columnaInicialCaballo,  
int filaDestinoCaballo,  
int columnaDestinoCaballo  
){}

int[][] **comerCaballo**(  
int[][] tablero,  
int filaInicialCaballo,  
int columnaInicialCaballo,  
int filaPiezaAComer,  
int columnaPiezaAComer  
){}

int **hacerJaqueCaballo**(  
int[][] tablero,  
int filaInicialCaballo,  
int columnaInicialCaballo,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}