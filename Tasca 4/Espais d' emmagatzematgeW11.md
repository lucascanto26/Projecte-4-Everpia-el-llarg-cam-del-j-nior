## Guia gestió d'espais d'emmagatzematge a Windows

### Creació del grup d'emmagatzematge

Configuració inicial de la màquina:
![config inicial](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20181051.png)


El primer pas és crear tants discos com siguin necessaris a la màquina virtual, inicialment, per exemple es crearan 3 discos de 10 GB.

![discs de 10gb](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20180514.png)

Un cop iniciem la màquina, anirem a Administrador de discos i inicalitem els 3 discos com a __MBR__.
![discos inicialització](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20180715.png)

Un cop inicialitzats els discos, s'inicia la màquina i s'accedeix a Sistema/Almacaneamiento/Configuración avanzada de almacenamiento/Espacios de almacenamiento per crear un grup d'emmagatzematge.
![configuració de windows](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20181019.png)

### Creació d'un espai d'emmagatzematge mirall doble

Primer crearem un grup amb els 2 discos:
![creacio grup](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20182458.png)

Aquesta estructura es comporta com un RAID 1, ja que manté una còpia de la informació en un altre disc. En cas de fallada d'un dels discs, la informació es manté intacta. Cal seleccionar el tipus de volum Mirall doble i assignar-li un nom i una lletra de unitat. També cal indicar la mida del volum, quan es fixa, també pot superar l'espai disponible, indicant l'espai real que es necessitarà.
![espai mirall](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20182528.png)

### Espai d'emmagatzematge amb paritat

Aquest model és similar a un RAID 5, ja que utilitza un disc per emmagatzemar la informació de paritat. Requereix de tres discs físics i permet que un d'ells falli sense perdre la informació. En cas de fallada d'un disc, el sistema indica que hi ha un disc amb problemes i comença a reconstruir la informació quan s'afegeix un nou disc al grup.

Són necessaris els tres discos, per tant, prèviament, cal tornar a connectar el segon disc que s'havia desconnectat. Un cop connectat, es pot crear un espai d'emmagatzematge amb paritat, indicant el nom i la lletra de unitat, així com la mida del volum.

![crear paridad](/Tasca%204/img/Captura%20de%20pantalla%202026-12-02%20183037.png)

### Espai d'emmagatzematge mirall triple

Aquest model és similar a un RAID 1, però amb més tolerància a fallades ja que suporta errors en dos discos, ja que manté tres còpies de la informació. Requereix de cinc discos físics i es basa en la tecnologia de "cluster quantum". En cas de fallada d'un disc, el sistema indica que hi ha un disc amb problemes i comença a reconstruir la informació quan s'afegeix un nou disc al grup.

![miralltriple](/Tasca%204/img/Captura%20de%20pantalla%202026-12-03%20170626.png)

### Estats dels volums:

__Volum mirall doble:__

![mirall doble](/Tasca%204/img/Captura%20de%20pantalla%202026-12-03%20174808.png)

__Volum paridad:__

![PARIDAD](/Tasca%204/img/Captura%20de%20pantalla%202026-12-03%20175032.png)

__Volum mirall triple:__

![mirall triple](/Tasca%204/img/Captura%20de%20pantalla%202026-12-03%20174507.png)

# Demostració de la Gestió i Manteniment


Per Consola:

![get-storagepool](/Tasca%204/img/Captura%20de%20pantalla%202026-12-03%20173749.png)

![get-physicalpoll](/Tasca%204/img/Captura%20de%20pantalla%202026-12-03%20173856.png)













