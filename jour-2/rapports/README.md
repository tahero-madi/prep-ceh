# Rapports de scan — Jour 2

Le **rapport OpenVAS de Metasploitable 2** utilisé au TP 1 est mis à disposition ici
(`openvas-metasploitable2.pdf`). Installer OpenVAS prend trop de temps pour le faire pendant la séance :
vous analysez donc ce rapport déjà généré.

> ℹ️ Le rapport porte sur la cible **`192.168.60.132`** (l'IP de la Metasploitable au moment du scan).
> La vôtre sera probablement différente : raisonnez par **service / port**, pas par adresse.

## Ce que contient le rapport

Une dizaine de failles **critiques** — dont la porte dérobée **vsftpd 2.3.4** (port 6200, CVSS 9.8), le
RCE **distcc** (port 3632, CVSS 9.3), les services **r-\*** (512/513/514), PostgreSQL, VNC, MySQL — et
plusieurs failles **élevées** (dont **UnrealIRCd** sur 6697). À noter : OpenVAS **ne remonte pas** la
faille **Samba usermap** (`CVE-2007-2447`), pourtant bien présente — un bon rappel qu'un scanner, même
de référence, peut rester muet (voir TP 1).

## Utilisation (TP 1)

1. Ouvrir `openvas-metasploitable2.pdf`.
2. Parcourir les failles **« Critical »** et **« High »** ; relever pour chacune la **CVE** et le **CVSS**.
3. Recouper avec `searchsploit` et vos scans `nmap -sV` pour bâtir votre **top 5**.

> En parallèle, vous pouvez lancer l'installation d'OpenVAS sur votre Kali (en tâche de fond) pour
> disposer de l'outil par la suite — voir la fiche du [TP 1](../01-tp-analyse-vulnerabilites.md).
