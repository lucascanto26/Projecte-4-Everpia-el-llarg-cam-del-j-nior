# Tasca 09: Instal·lant un servidor de noms

Requeriments previs
Cal disposar del servidor Ubuntu Server instal·lat i configurat a l’activitat anterior. Si és necessari, torneu-lo a desplegar a partir del fitxer .OVA que vau generar. Reviseu els recursos i els adaptadors indicats a l’apartat El vostre repte.

Necessitareu un client Zorin o equivalent, permisos d’administració, accés a Internet i al repositori de GitHub del Projecte Intermodular. Tingueu disponible l’eina dig al client i al servidor; si no hi està instal·lada, instal·leu-la mitjançant el paquet dnsutils.

Abans de començar, reviseu IP, màscara, porta d’enllaç, DNS, adaptadors virtuals, ordres bàsiques de Linux, edició de fitxers i permisos. Comproveu la connectivitat per IP entre client i servidor i l’accés per SSH.

Explicacions
Cada alumne o alumna configurarà el seu servidor i el seu domini digicore-XX.test. La transferència de zones es farà amb els companys de l’equip del Projecte Intermodular. Cadascú ha de poder explicar la seva configuració i demostrar-ne el funcionament.

Abans de modificar fitxers, anoteu les interfícies, les IP, la màscara, la porta d’enllaç, el domini i el servidor amb què fareu la transferència. Manteniu estable la IP del servidor segons les indicacions del professorat. El client i els servidors dels companys s’han de poder comunicar per la xarxa en pont; la interfície host-only correspon a una xarxa diferent.

Seguiu les accions de l’apartat anterior i documenteu cada fase mentre la feu. Conserveu una còpia dels fitxers abans de modificar-los i expliqueu la funció dels canvis. L’objectiu és comprendre per què cada consulta retorna una resposta determinada.

Abans de reiniciar el servei, consulteu l’ajuda de named-checkconf i named-checkzone i utilitzeu-les per validar la configuració i les zones. Si alguna cosa falla, reviseu primer l’adreçament i la connectivitat; després, el DNS configurat al client, l’estat del servei, els missatges del registre i els fitxers de zona.

A les proves amb dig, identifiqueu el servidor consultat, el nom o la IP demanats, el tipus de registre i la resposta. Diferencieu una consulta enviada explícitament al vostre DNS d’una consulta que utilitza la configuració habitual del client. Una pàgina oberta al navegador, per si sola, no demostra que hagi respost el vostre servidor.

Per a les transferències, reviseu l’autorització per IP, la comunicació pel port TCP 53 i el número de sèrie SOA. Investigueu on ha de desar BIND9 les zones secundàries a Ubuntu i quins permisos necessita. Comproveu una actualització de la zona al primari i la seva arribada al secundari.

Documenteu les incidències amb aquesta seqüència: símptoma observat, hipòtesi, prova realitzada, resultat, correcció i comprovació final. Si no apareix cap incidència, expliqueu les verificacions preventives que heu fet. Les captures han de mostrar evidències reals i anar acompanyades d’una interpretació breu.

Què cal lliurar, on i com?
Cada alumne o alumna lliurarà a Moodle l’enllaç a la seva carpeta de treball dins del repositori de GitHub del Projecte Intermodular. Utilitzeu la carpeta tasca09 i assegureu-vos que el professorat hi tingui accés. El termini serà el que s’indiqui a Moodle.

La carpeta ha d’incloure:

README.md amb identificació de l’autor i l’equip, objectiu, esquema o taula d’adreçament, domini, configuració aplicada, proves, incidències i conclusions. Expliqueu també com configurar el DNS al client i fer una consulta bàsica.
config/ amb les còpies finals de named.conf.options, named.conf.local i els fitxers de les zones primàries. Documenteu la declaració de la zona secundària i la seva procedència. Els fitxers han de coincidir amb la configuració comprovada.
captures/ amb imatges llegibles i referenciades des del README. Cal mostrar l’estat del servei, les validacions, el DNS del client, una consulta externa i les consultes A, CNAME i PTR. Incloeu també proves de la transferència i de l’actualització de la zona secundària.
Una taula de comprovacions al README amb la consulta o ordre executada, el resultat esperat, el resultat obtingut i la conclusió. A les conclusions, indiqueu què heu après i què revisaríeu o milloraríeu.
Fonts consultades i, si escau, una breu declaració de l’ús de la IA. Identifiqueu el company o companya amb qui heu fet la transferència i la vostra aportació al treball compartit.
Publiqueu només els fitxers necessaris per reproduir i entendre la pràctica. No inclogueu contrasenyes, claus privades SSH ni fitxers amb secrets. Comproveu que les imatges i els enllaços del README.md es visualitzen correctament abans de lliurar-lo.




[LINK PDF TASCA 9](/Tasca%209/UD3.AA3.Servidor%20Linux%20DNS%20BIND.pdf)


