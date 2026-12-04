### Enunciat de l'activitat
Requeriments previs
Necessiteu el servidor Ubuntu en funcionament i amb el gestor web instal·lat a l'activitat anterior (Cockpit, Webmin o Ajenti).

Part 1. Característiques de les eines de monitoratge
Recol·lecció d'informació del sistema:

Executa les comandes dmidecode, lshw i lscpu per obtenir informació del maquinari del sistema. Documenta els resultats obtinguts.
Comparativa d'eines de monitoratge en temps real:

Prova les comandes de text top i htop per examinar l'ús de CPU i memòria RAM.
Executa free -h i vmstat per analitzar l'estat de la memòria i de l'espai d'intercanvi (swap). Explica els resultats obtinguts i les diferències entre les dues eines.
Instal·la i prova l'eina btop. Documenta les diferències amb les eines anteriors.
Accedeix al gestor web instal·lat a l'activitat anterior i documenta les funcionalitats de monitoratge que ofereix. Compara-les amb les eines de línia d'ordres.
Anàlisi de la configuració de xarxa:

Mostra la configuració de xarxa del sistema utilitzant la comanda ip addr.
Utilitza la comanda ss per llistar els sockets actius, la taula de connexions i els ports en escolta al servidor.
Identifica els ports que estan escoltant a la xarxa i documenta els resultats.
Part 2. Monitorització i diagnòstic d'emmagatzematge
Anàlisi de l'espai de disc:

Executa df -h per veure l'espai utilitzat i disponible en els sistemes de fitxers muntats.
Utilitza du -sh /var/log per comprovar quant espai ocupa el directori de registres del sistema.
Instal·la i prova l'eina ncdu per analitzar l'ús de l'espai de disc. Observa com et permet explorar els directoris i identificar quins fitxers o carpetes ocupen més espai.
Diagnòstic de rendiment de I/O (lectura i escriptura):

Executa iostat -xz 1 per mostrar els resultats, refrescant cada segon i amagant dispositius inactius. Observa les següents mètriques:
r/s i w/s: Nombre de lectures i escriptures per segon.
rkB/s i wkB/s: Quantitat de dades llegides i escrites per segon (en KB).
%util: Percentatge d'utilització del dispositiu.
await: Temps mitjà d'espera per a les operacions d'I/O.
Part 3. Logs del sistema
Consulta i filtre de logs amb journalctl:

Examina els esdeveniments emmagatzemats a /var/log mitjançant el dimoni journalctl. Utilitza la comanda journalctl.
Executa journalctl -u ssh per veure exclusivament les traces del servei SSH.
Executa journalctl -f per veure l'arribada de registres en temps real.
Realitza un intent de connexió SSH fallit des d'un altre equip i localitza la línia de registre generada.
Filtra els logs del sistema per prioritat d'error utilitzant:
journalctl -p err per veure només els errors.
Consulta des del gestor web:

Accedeix al gestor web instal·lat a l'activitat anterior i localitza la secció de logs del sistema. Documenta les funcionalitats que ofereix per a la consulta i filtratge de logs.
Mostra els logs corresponents a l'autenticació d'usuaris i identifica els intents de connexió fallits.
Part 4. Automatització de tasques de manteniment
Podem automatitzar tasques, com podem ser la neteja de fitxers temporals, la gestió de serveis o l'actualització del sistema. Per això, utilitzarem el programador de tasques cron.

Configura una tasca programada al fitxer de crontab de l'administrador (sudo crontab -e) perquè cada dia a les 20:00 hores s'executi la comanda apt update && apt upgrade -y per actualitzar el sistema. Documenta els passos seguits i comprova que la tasca s'ha afegit correctament.