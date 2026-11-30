### Fase 1: Treball individual

**1. Què copiar? (Priorització)**

Les dades més crítiques del servidor són les bases de dades, els documents compartits, els fitxers de configuració, els usuaris i les contrasenyes, i les dades importants de l'empresa.

No cal fer una còpia completa dels 10 equips clients, ja que moltes dades es poden recuperar reinstal·lant els programes o el sistema operatiu. Només copiaria els documents personals o de treball que no estiguin guardats al servidor.

**2. Periodicitat i tipus de còpia**

Proposaria el següent calendari:

- **Diària:** còpia incremental de les dades crítiques.
- **Setmanal:** còpia completa de totes les dades del servidor.
- **Mensual:** còpia completa de seguretat per conservar-la durant més temps.

Així, les dades estarien protegides i seria més fàcil recuperar-les en cas d'error.

**3. Mitjans i ubicació**

Utilitzaria discs durs externs, un NAS i una còpia al núvol per tenir diferents mitjans i ubicacions.

Aplicaria la regla **3-2-1**:
- **3 còpies** de les dades.
- **2 mitjans diferents**, com un NAS i un disc dur extern.
- **1 còpia fora de l'empresa**, al núvol o en una altra ubicació física.

La còpia més recent es guardaria en un disc dur extern desconnectat i en una ubicació segura fora de l'empresa, per evitar que un robatori, incendi o atac informàtic afecti totes les còpies.

# FASE 2 

__Proposta Unificada per a l'Esquema 3-2-1 de Còpies de Seguretat__

| **Element** | **Proposta Unificada** | **Justificació** |
|---|---|---|
| **Dades crítiques** | - **Bases de Dades (20 GB)** de Comptabilitat i Clients.<br>- **Projectes tècnics i plànols (300 GB)**.<br>- **Carpetes Personals dels Usuaris (100 GB)**, incloent-hi els documents dels 10 equips clients mitjançant redirecció de carpetes.<br>- **Equips clients:** imatge del SO base única (sense còpies periòdiques individuals). | - **BBDD (Alta criticitat):** Nucli operatiu de l'empresa (facturació i gestió de clients) que exigeix els requisits més estrictes de **RPO < 4 hores** i **RTO < 4 hores**.<br>- **Projectes i Carpetes (Mitjana-Alta criticitat):** Capital intel·lectual amb un **RPO de 24 hores**. La redirecció centralitza els documents dels tècnics al servidor evitant còpies ineficients i redundants dels 10 PCs clients. |
| **Periodicitat** | - **BBDD:** Volcats (*dumps*) **cada 4 hores** (10:00, 14:00, 18:00) + còpia completa **diària (22:00 h)**.<br>- **Projectes i Usuaris:** còpia **diària de dilluns a dissabte (23:00 h)** + còpia completa **setmanal (diumenges 01:00 h)**.<br>- **Rotació GFS (Avi-Pare-Fill):** diàries reutilitzades setmanalment (Fill), setmanals mantingudes 4-5 setmanes (Pare) i mensuals conservades a llarg termini (Avi). | - Compliment estricte de l'**RPO de 4 hores** per a la BBDD i de **24 hores** per a la resta de dades.<br>- L'esquema **GFS** garanteix la retenció mínima d'un mes (30 dies) exigida i permet l'arxivament a llarg termini sense saturar la xarxa en horari laboral. |
| **Tipus de còpia** | - **Còpia Completa (*Full*):** diària per a BBDD i setmanal per a Projectes/Carpetes d'usuaris.<br>- **Còpia Incremental / Diferencial:** volcats diferencials cada 4 h (BBDD) i incrementals diàries de dilluns a dissabte (Projectes/Usuaris).<br>- **Imatge de sistema (*Gold Image*):** imatge base única (ex. Clonezilla) per als 10 equips clients Windows 11. | - Les còpies completes diàries/setmanals proporcionen punts de restauració estructurats i faciliten la rotació GFS.<br>- Les incrementals i diferencials optimitzen l'espai i la finestra de còpia transferint només els canvis, assegurant la recuperació ràpida (**RTO < 4 hores**). |
| **Mitjà 1 (local)** | - **Servidor NAS local** en configuració **RAID 1 o RAID 5**.<br>- **Unitat de cintes magnètiques (LTO)** situada en un armari rack ignífug tancat amb clau i protegit amb SAI. | - El **NAS local** permet automatitzar les còpies ràpides i realitzar restauracions immediates per xarxa local Gigabit per complir l'**RTO < 4 hores**.<br>- Les **cintes LTO** aporten durabilitat, baix cost per GB, aïllament físic real (*air-gap*) contra *ransomware* i suport per a la rotació GFS. |
| **Mitjà 2 (extern)** | - **Emmagatzematge al Núvol (Cloud Backup xifrat)** amb proveïdor situat a la **Unió Europea**.<br>- **Custòdia externa física** de les cintes mensuals de l'esquema GFS (*Avi*). | - Garanteix la regla **3-2-1** tenint una còpia fora de les instal·lacions (*off-site*).<br>- La connexió de fibra de 600 Mbps permet la replicació automatitzada al Cloud en minuts. La ubicació a la UE assegura el compliment del **RGPD**, mentre que el xifrat i la custòdia física de cintes protegeixen l'empresa davant de catàstrofes (incendis, robatoris) o atacs informàtics. |