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

| Nombre de la función | Parámetros / Argumentos | Tipo de Retorno |
|:-:|:-:|:-:|
| moverPeon | int* filaInicialPeon, int* columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| comerPeon | int* filaInicialPeon, int* columnaInicialPeon, int filaPiezaAComer, int columnaPiezaAComer, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| moverInicialmentePeon | int* filaInicialPeon, int* columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| coronar | int colorPeon, int* piezaACambiar, int filaReyEnemigo, int columnaReyEnemigo | int |
| hacerJaquePeon | int filaInicialPeon, int columnaInicialPeon, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| moverTorre | int* filaInicialTorre, int* columnaInicialTorre, int filaDestinoTorre, int columnaDestinoTorre, int colorTorre, int filaReyEnemigo, int columnaReyEnemigo | int |
| comerTorre | int* filaInicialTorre, int* columnaInicialTorre, int filaPiezaAComer, int columnaPiezaAComer, int colorTorre, int filaReyEnemigo, int columnaReyEnemigo | int |
| hacerJaqueTorre | int filaInicialTorre, int columnaInicialTorre, int colorTorre, int filaReyEnemigo, int columnaReyEnemigo | int |
| moverCaballo | int* filaInicialCaballo, int* columnaInicialCaballo, int filaDestinoCaballo, int columnaDestinoCaballo, int colorCaballo, int filaReyEnemigo, int columnaReyEnemigo | int |
| comerCaballo | int* filaInicialCaballo, int* columnaInicialCaballo, int filaPiezaAComer, int columnaPiezaAComer, int colorCaballo, int filaReyEnemigo, int columnaReyEnemigo | int |
| hacerJaqueCaballo | int filaInicialCaballo, int columnaInicialCaballo, int colorCaballo, int filaReyEnemigo, int columnaReyEnemigo | int |

## En cabeceras:
int **moverPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon,  
int colorPeon,    
int filaReyEnemigo,  
int columnaReyEnemigo  
){} 

int **comerPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
int colorPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){} 

int **moverInicialmentePeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon,  
int colorPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo   
){}

int **coronar**(  
int colorPeon,  
int* piezaACambiar,  
int filaReyEnemigo,  
int columnaReyEnemigo  
){}

int **hacerJaquePeon**(  
int filaInicialPeon,  
int columnaInicialPeon,  
int colorPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **moverTorre**(  
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaDestinoTorre,  
int columnaDestinoTorre,  
int colorTorre,    
int filaReyEnemigo,  
int columnaReyEnemigo   
){}

int **comerTorre**(  
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
int colorTorre,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **hacerJaqueTorre**(  
int filaInicialTorre,  
int columnaInicialTorre,  
int colorTorre,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **moverCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaDestinoCaballo,  
int columnaDestinoCaballo,   
int colorCaballo,   
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **comerCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
int colorCaballo,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **hacerJaqueCaballo**(  
int filaInicialCaballo,  
int columnaInicialCaballo,  
int colorCaballo,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}