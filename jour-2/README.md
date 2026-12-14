# Jour 2 — Vulnérabilités & attaque des systèmes

Deuxième journée (7 h, 9h–17h). Objectif : transformer la **carte** dressée au Jour 1 en **intrusion** —
évaluer les failles, obtenir un accès, élever ses privilèges, puis intercepter le réseau. À chaque
étape, la **contre-mesure** qui l'aurait stoppée.

> ⚠️ **Exploiter, c'est modifier.** Contrairement au Jour 1 (lecture seule), les TP d'aujourd'hui
> changent l'état de la cible. **Snapshot obligatoire avant chaque TP** pour repartir propre. Cible
> **unique** : Metasploitable 2. Aucun exploit vers Internet ou le réseau de l'école — un exploit
> rejoué hors du lab est un délit (loi Godfrain, art. 323-1 et suivants).

## Avant la séance

1. Même laboratoire qu'au Jour 1 : [`../jour-1/00-guide-installation.md`](../jour-1/00-guide-installation.md).
2. **Restaurer un snapshot propre** de Metasploitable, puis en reprendre un neuf.
3. Garder sous la main le **rapport de scan du Jour 1** (ports / services / versions) : c'est le point de départ.

## Déroulé

| Créneau | Activité |
| --- | --- |
| 9h00–9h45 | Cours : analyse de vulnérabilités (CVE, CVSS) |
| 9h45–11h00 | **TP 1 — Analyse de vulnérabilités** |
| 11h00–11h45 | Cours : phases d'attaque, mots de passe, Metasploit |
| 11h45–12h30 | **TP 2 — Exploitation & mots de passe** (début) |
| 13h30–14h00 | **TP 2** (suite : Hydra, John) |
| 14h00–14h45 | Cours : post-exploitation, malwares |
| 14h45–15h45 | **TP 3 — Élévation & détection** |
| 15h45–16h30 | Cours : attaques réseau |
| 16h30–17h00 | **TP 4 — Capture de trafic** |

> Les horaires sont indicatifs : l'essentiel est d'enchaîner chaque cours avec son TP.

## Fichiers

| Fichier | Contenu |
| --- | --- |
| [`01-tp-analyse-vulnerabilites.md`](01-tp-analyse-vulnerabilites.md) | TP 1 — CVE, CVSS, scanners, top 5 priorisé |
| [`02-tp-exploitation.md`](02-tp-exploitation.md) | TP 2 — Metasploit (vsftpd), Hydra, John the Ripper |
| [`03-tp-post-exploitation.md`](03-tp-post-exploitation.md) | TP 3 — élévation de privilèges + lecture des journaux |
| [`04-tp-attaques-reseau.md`](04-tp-attaques-reseau.md) | TP 4 — sniffing d'identifiants en clair (Wireshark) |
| [`rapports/`](rapports/) | Rapport OpenVAS de Metasploitable (fourni par le formateur) + corrigé des vulnérabilités |
| [`grille-compte-rendu.md`](grille-compte-rendu.md) | Modèle de compte rendu (rendu individuel, envoi Teams) + barème |
| [`grille-compte-rendu.docx`](grille-compte-rendu.docx) | Même grille au format Word, à remplir et à rendre |

## Prérequis étudiants (validés en début de séance)

- [ ] Avoir terminé le Jour 1 (ou disposer d'un rapport de scan de la cible)
- [ ] Savoir lire un tableau ports / services / versions
- [ ] Notions de hachage et de mot de passe
- [ ] Snapshot de Metasploitable **restauré** et réseau vérifié (`ping` vers la cible OK)
- [ ] **VM Kali à ≥ 4 Go de RAM** (2 cœurs conseillés) — sinon certains scans la font planter

## Rappel sur le réseau

Les deux VM sont en **réseau NAT** (elles se voient entre elles et gardent Internet). Adaptez le
sous-réseau (`10.0.2.0/24` sous VirtualBox, `192.168.x.0/24` sous VMware) à votre configuration, et
remplacez `<CIBLE>` par l'IP de Metasploitable et `<KALI>` par celle de Kali dans les commandes.
