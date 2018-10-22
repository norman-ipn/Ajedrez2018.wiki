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
* validarMovimientoPeon();
* coronar();
* hacerJaquePeon();

Funciones Torre:
* moverTorre();
* comerTorre();
* validarMovimientoTorre();
* hacerJaqueTorre();

Funciones Caballo:
* moverCaballo();
* comerCaballo();
* validarMovimientoCaballo();
* hacerJaqueCaballo();

# Funciones Definidas.

## En tabla:

| Nombre de la función | Parámetros / Argumentos | Tipo de Retorno |
|:-:|:-:|:-:|
| moverPeon | int* filaInicialPeon, int* columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| comerPeon | int* filaInicialPeon, int* columnaInicialPeon, int filaPiezaAComer, int columnaPiezaAComer, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| moverInicialmentePeon | int* filaInicialPeon, int* columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| validarMovimientoPeon | int* filaInicialPeon, int* columnaInicialPeon, int filaDestinoPeon, int columnaDestinoPeon, int colorPeon | int |
| coronar | int colorPeon, int* piezaACambiar, int filaReyEnemigo, int columnaReyEnemigo | int |
| hacerJaquePeon | int filaInicialPeon, int columnaInicialPeon, int colorPeon, int filaReyEnemigo, int columnaReyEnemigo | int |
| moverTorre | int* filaInicialTorre, int* columnaInicialTorre, int filaDestinoTorre, int columnaDestinoTorre, int colorTorre, int filaReyEnemigo, int columnaReyEnemigo | int |
| comerTorre | int* filaInicialTorre, int* columnaInicialTorre, int filaPiezaAComer, int columnaPiezaAComer, int colorTorre, int filaReyEnemigo, int columnaReyEnemigo | int |
| validarMovimientoTorre | int* filaInicialTorre, int* columnaInicialTorre, int filaDestinoTorre, int columnaDestinoTorre, int colorTorre | int |
| hacerJaqueTorre | int filaInicialTorre, int columnaInicialTorre, int colorTorre, int filaReyEnemigo, int columnaReyEnemigo | int |
| moverCaballo | int* filaInicialCaballo, int* columnaInicialCaballo, int filaDestinoCaballo, int columnaDestinoCaballo, int colorCaballo, int filaReyEnemigo, int columnaReyEnemigo | int |
| comerCaballo | int* filaInicialCaballo, int* columnaInicialCaballo, int filaPiezaAComer, int columnaPiezaAComer, int colorCaballo, int filaReyEnemigo, int columnaReyEnemigo | int |
| validarMovimientoCaballo | int* filaInicialCaballo, int* columnaInicialCaballo, int filaDestinoCaballo, int columnaDestinoCaballo, int colorCaballo | int |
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

int **validarMovimientoPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon,  
int colorPeon     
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

int **validarMovimientoTorre**(  
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaDestinoTorre,  
int columnaDestinoTorre,   
int colorTorre   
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

int **validarMovimientoCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaDestinoCaballo,  
int columnaDestinoCaballo,   
int colorCaballo   
){}

int **hacerJaqueCaballo**(  
int filaInicialCaballo,  
int columnaInicialCaballo,  
int colorCaballo,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}