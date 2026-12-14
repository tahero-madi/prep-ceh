# Rapports de scan — Jour 2

Le **rapport OpenVAS de Metasploitable 2** utilisé au TP 1 est mis à disposition ici
(`openvas-metasploitable2.pdf`). Installer OpenVAS prend trop de temps pour le faire pendant la séance :
vous analysez donc ce rapport déjà généré.

## Utilisation (TP 1)

1. Télécharger `openvas-metasploitable2.pdf` (et le `.csv` s'il est présent, pour trier par CVSS dans un tableur).
2. Parcourir les failles **« High »** et **« Critical »** ; relever pour chacune la **CVE** et le **CVSS**.
3. Recouper avec `searchsploit` et vos scans `nmap -sV` pour bâtir votre **top 5**.

> En parallèle, vous pouvez lancer l'installation d'OpenVAS sur votre Kali (en tâche de fond) pour
> disposer de l'outil par la suite — voir la fiche du [TP 1](../01-tp-analyse-vulnerabilites.md).
