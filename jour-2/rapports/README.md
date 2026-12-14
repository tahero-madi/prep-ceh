# Rapports de scan — Jour 2

Ce dossier contient le **rapport OpenVAS de Metasploitable 2** utilisé pendant le TP 1.

## Pourquoi un rapport fourni ?

Installer et synchroniser OpenVAS (Greenbone) prend **1 à 2 heures** et beaucoup de RAM : impossible
pendant un TP d'1 h 15. L'organisation retenue :

- **Les étudiants lancent l'installation d'OpenVAS en tâche de fond** en début de séance, pour que leur
  plateforme soit prête pour la suite et pour leurs révisions (voir la fiche TP 1). Ils ne l'attendent pas.
- **Le formateur génère le scan en amont** depuis sa propre Kali et le dépose ici. C'est ce rapport que
  les étudiants analysent pendant le TP, et qui sert de support à la démonstration.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `openvas-metasploitable2.pdf` | **À déposer par le formateur** : export du scan OpenVAS réel (voir ci-dessous). |
| `reference-vulnerabilites-metasploitable2.md` | Corrigé / secours : les vulnérabilités attendues avec CVE et CVSS, si le rapport live n'est pas prêt. |

## Générer et exporter le rapport (formateur)

Depuis la Kali où OpenVAS/Greenbone est installé :

1. Démarrer les services : `sudo gvm-start` puis ouvrir l'interface web (`https://127.0.0.1:9392`).
2. **Scans → Tasks → New Task** : cible = l'IP de Metasploitable, *Scan Config* = « Full and fast ».
3. Lancer le scan et attendre la fin (10–20 min sur Metasploitable).
4. **Scans → Reports**, ouvrir le rapport, puis **Export** au format **PDF** (lecture) et/ou **CSV**
   (tri par CVSS).
5. Renommer l'export `openvas-metasploitable2.pdf` (et `.csv`) et le déposer dans ce dossier.

> Astuce : exporter aussi en **CSV** permet aux étudiants de trier directement par score CVSS dans un
> tableur pour construire leur top 5.

## Rappel de cadre

Le scan ne vise que **Metasploitable 2**, machine de laboratoire volontairement vulnérable. Aucun scan
OpenVAS ne doit viser une autre machine.
