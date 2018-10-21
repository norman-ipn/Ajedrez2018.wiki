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
int filaInicialRey,  
int columnaInicialRey  
){} 

int **comerPeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
int colorPeon,  
int filaInicialRey,  
int columnaInicialRey  
){} 

int **moverInicialmentePeon**(  
int* filaInicialPeon,  
int* columnaInicialPeon,  
int filaDestinoPeon,  
int columnaDestinoPeon  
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
int piezaACambiar,  
int filaInicialRey,  
int columnaInicialRey  
){}

int **hacerJaquePeon**( 
int filaInicialPeon,  
int columnaInicialPeon,  
char colorTorre,  
int filaInicialRey,  
int columnaInicialRey  
){}

int **moverTorre**(  
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaDestinoTorre,  
int columnaDestinoTorre   
){}

int **comerTorre**(
int* filaInicialTorre,  
int* columnaInicialTorre,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
int colorTorre,  
int filaInicialRey,  
int columnaInicialRey  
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
int filaInicialRey,  
int columnaInicialRey  
){}

int **moverCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaDestinoCaballo,  
int columnaDestinoCaballo,  
int filaInicialRey,  
int columnaInicialRey  
){}

int **comerCaballo**(  
int* filaInicialCaballo,  
int* columnaInicialCaballo,  
int filaPiezaAComer,  
int columnaPiezaAComer,  
int colorCaballo,  
int filaInicialRey,  
int columnaInicialRey  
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
int filaInicialRey,  
int columnaInicialRey  
){}