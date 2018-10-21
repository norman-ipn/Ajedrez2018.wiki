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

# Funciones Definidas (Todavía está en discusión en el equipo).
int **moverPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon,  
char colorPeon,    
int filaReyEnemigo,  
int columnaReyEnemigo  
){} 

int **comerPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
char colorPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){} 

int **moverInicialmentePeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo   
){}

int **validarMovimientoPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon,  
char colorPeon     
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
char colorPeon,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **moverTorre**(  
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaDestinoTorre,  
int columnaDestinoTorre,  
char colorTorre,    
int filaReyEnemigo,  
int columnaReyEnemigo   
){}

int **comerTorre**(
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
char colorTorre,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **validarMovimientoTorre**(  
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaDestinoTorre,  
int columnaDestinoTorre,   
char colorTorre   
){}

int **hacerJaqueTorre**(
int filaInicialTorre,  
int columnaInicialTorre,  
char colorTorre,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **moverCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaDestinoCaballo,  
int columnaDestinoCaballo,   
char colorCaballo,   
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **comerCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
char colorCaballo,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}

int **validarMovimientoCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaDestinoCaballo,  
int columnaDestinoCaballo,   
char colorCaballo   
){}

int **hacerJaqueCaballo**(  
int filaInicialCaballo,  
int columnaInicialCaballo,  
char colorCaballo,  
int filaReyEnemigo,  
int columnaReyEnemigo 
){}