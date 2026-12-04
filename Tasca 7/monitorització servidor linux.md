### Part 1. Característiques de les eines de monitoratge

__Recol·lecció d'informació del sistema:__


__dmidecode:__ L'eina necessita privilegis de superusuari (root) per accedir directament a la memòria física (/dev/mem) i llegir les taules SMBIOS/DMI de la BIOS. Per obtenir la informació completa, cal executar-la amb sudo dmidecode.

![dmidecode](./img/Captura%20de%20pantalla%202026-12-04%20160549.png)

__lshw:__ Tot i mostrar un avís indicant que s'hauria d'executar com a superusuari (WARNING: you should run this program as super-user), la comanda retorna una visió general de l'arquitectura i els components principals de l'equip (pcdelucas).

![lhsw](./img/Captura%20de%20pantalla%202026-12-04%20160601.png)


__lscpu__: Aquesta comanda no requereix permisos de superusuari i detalla l'arquitectura i topologia del processador.

![lscu](./img/Captura%20de%20pantalla%202026-12-04%20160617.png)


__Comparativa d'eines de monitoratge en temps real:__


__top:__ Mostra en mode text pla un resum general de la càrrega de l'equip i una llista amb els processos que més recursos consumeixen.

![top](./img/Captura%20de%20pantalla%202026-12-04%20161333.png)

__htop:__ Mostra la mateixa informació però de manera visual, amb colors i barres de progrés (per exemple, ensenya cada fil de la CPU i la memòria RAM per separat).

![htop](./img/Captura%20de%20pantalla%202026-12-04%20161402.png)


__free -h i vmstat:__ free -h serveix per fer una comprovació ràpida i visual de quanta memòria queda lliure, mentre que vmstat aporta una diagnosi tècnica més profunda per saber si la falta de memòria està generant trànsit al disc o afectant el rendiment de la CPU.

![free -h i vmstat](./img/Captura%20de%20pantalla%202026-12-04%20161738.png)

__btop:__ A la captura de pantalla es mostra l'eina btop en execució, instal·lada i funcionant correctament en un entorn Linux (concretament WSL, com es veu pel procés wsl-pro- i init de Plan 9) sobre un processador AMD Ryzen 7 amb 16 fils d'execució i 7,42 GiB de memòria RAM assignada.

![btop](./img/Captura%20de%20pantalla%202026-12-04%20172148.png)

__Webmin:__ Webmin centralitza el monitoratge del sistema en una única interfície web, permetent visualitzar en temps real el rendiment global (CPU, RAM, Swap i discs), consultar les especificacions del maquinari i l'estat de les particions, gestionar els processos actius, revisar els registres del sistema (logs) i configurar comprovacions periòdiques amb alertes per correu electrònic si algun servei o recurs falla.

![webmin](./img/Captura%20de%20pantalla%202026-12-04%20172731.png)


__Anàlisi de la configuració de xarxa:__

Farem un ip addr.

![ip addr](./img/Captura%20de%20pantalla%202026-12-04%20173004.png)

Farem un sudo ss -tulnp

![ss](./img/Captura%20de%20pantalla%202026-12-04%20173256.png)

### Part 2. Monitorització i diagnòstic d'emmagatzematge

__Anàlisi de l'espai de disc:__

L'ordre __df -h__ mostra l'ocupació dels sistemes de fitxers en format llegible (MiB/GiB)

![df -h](./img/Captura%20de%20pantalla%202026-12-04%20173448.png)

L'execució de sudo du -sh /var/log calcula el resum total (-s) en unitats llegibles (-h) del directori on s'emmagatzemen els registres del sistema.

![du -sh](./img/Captura%20de%20pantalla%202026-12-04%20173528.png)

Llista automàticament els fitxers i subdirectoris de més gran a més petit, acompanyats d'una barra proporcional ([###...]) per identificar visualment on es concentra l'espai.

![ncdu](./img/Captura%20de%20pantalla%202026-12-04%20173834.png)



__Diagnòstic de rendiment de I/O (lectura i escriptura):__


### Part 3. Logs del sistema

Consulta i filtre de logs amb journalctl:

journalctl (sense paràmetres): Mostra l'historial complet dels registres del sistema des de l'arrencada més antiga emmagatzemada, començant pels missatges inicials del nucli (kernel: Linux version 6.6.87.2-microsoft-standard-WSL2) i els paràmetres d'inici del sistema.

![journalctl](./img/Captura%20de%20pantalla%202026-12-04%20175417.png)

Amb journalctl s'han filtrat els registres del sistema per servei (journalctl -u ssh, que no mostra entrades perquè l'SSH no està actiu), s'ha monitorat l'activitat en temps real (journalctl -f, on s'observen actualitzacions automàtiques i advertències de WSL fins a aturar-ho amb Ctrl + C) i s'han aïllat els missatges crítics (journalctl -p err, que ressalta en vermell dos errors d'arrencada del nucli i de connexió de WSL).

![tots els journals](./img/Captura%20de%20pantalla%202026-12-04%20175616.png)

Consulta des del gestor web:

es mostra el mòdul System Logs / View Journal de Webmin, que executa internament l'ordre journalctl --reverse --no-hostname --lines 100 per mostrar els registres del sistema de més recent a més antic.

![webmin](./img/Captura%20de%20pantalla%202026-12-04%20180043.png)

### Part 4 Automatització de tasques de manteniment

Podem automatitzar tasques, com podem ser la neteja de fitxers temporals, la gestió de serveis o l'actualització del sistema. Per això, utilitzarem el programador de tasques cron.

Configura una tasca programada al fitxer de crontab de l'administrador (sudo crontab -e) perquè cada dia a les 20:00 hores s'executi la comanda apt update && apt upgrade -y per actualitzar el sistema. Documenta els passos seguits i comprova que la tasca s'ha afegit correctament.

![crontab](./img/Captura%20de%20pantalla%202026-12-04%20180349.png)






