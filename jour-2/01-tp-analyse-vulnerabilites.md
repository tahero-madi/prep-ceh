# TP 1 — Analyse de vulnérabilités

**Phase CEH :** 3. Obtention d'accès (préparation) · **Durée :** ~1 h 15 · **Rendu individuel**

## Objectifs

- Relier les **versions** relevées au Jour 1 à des **failles connues** (CVE).
- Prioriser les failles avec le score **CVSS**.
- Distinguer une faille **confirmée** d'un **faux positif**.

## Périmètre

Cible **unique** : **Metasploitable 2**. Partir du tableau ports / services / versions du Jour 1.
Ici on **n'exploite rien** : on interroge des bases de connaissances et on fait tourner des scanners.
Remplacer `<CIBLE>` par l'IP de la cible.

> 🧩 **Snapshot** restauré avant de commencer. Les scanners sont **bruyants** mais ne cassent rien.

---

## Avant de commencer — lancer l'installation d'OpenVAS (en tâche de fond)

OpenVAS/Greenbone met **1 à 2 heures** à s'installer et à synchroniser ses flux : on ne l'attend pas.
On la lance maintenant pour que la **plateforme soit prête pour la suite** (et pour vos révisions),
puis on passe au reste du TP pendant que ça tourne.

```bash
sudo apt update && sudo apt install -y gvm
sudo gvm-setup          # synchronise les flux : LONG, laisser tourner en arrière-plan
# plus tard : sudo gvm-check-setup   puis   sudo gvm-start
```

> Le scan OpenVAS de Metasploitable utilisé aujourd'hui est **fourni par le formateur** dans
> [`rapports/`](rapports/) (généré en amont). Inutile d'attendre votre propre installation pour travailler.

---

## Partie A — Recherche ciblée (par service)

Pour **3 services** du tableau du Jour 1 (ex. vsftpd, Samba, Apache) :

```bash
# 1) La VERSION révèle la faille : méthode fiable sur cette cible Linux
nmap -sV -p21,22,139,445,3306 <CIBLE>
#    → vsftpd 2.3.4, Samba smbd 3.0.20-Debian, etc.

# 2) Relier chaque version à ses failles connues (base Exploit-DB locale)
searchsploit vsftpd 2.3.4
searchsploit samba 3.0.20
```

> 💡 **Les scripts `nmap --script vuln` / `smb-vuln-*` ciblent surtout Windows** et ne détectent PAS les
> RCE Linux de Metasploitable (vsftpd, Samba usermap) : ils renvoient souvent « false » ou rien — alors
> que la machine EST vulnérable (le TP 2 le prouvera). C'est un excellent point à montrer : **un scanner
> muet ne prouve pas l'absence de faille.** Ici, on identifie par la **version** (`-sV`) et on recoupe
> avec **searchsploit** et le **rapport OpenVAS** fourni.

> ⚠️ N'utilisez jamais `--script vuln` sur le **port 80** : la catégorie lance des scripts HTTP lourds
> qui peuvent **faire planter Kali** (prévoir ≥ 4 Go de RAM). Le web est couvert par **Nikto** (partie B).

Relever, pour chaque service : la **CVE**, une courte description, et la **source** (Exploit-DB / NVD).

## Partie B — Exploiter le rapport OpenVAS fourni + Nikto

Le rapport OpenVAS de la cible est déjà disponible — pas de scan à attendre.

1. Télécharger le rapport dans [`rapports/openvas-metasploitable2.pdf`](rapports/) (et le CSV s'il est
   fourni, pour trier par CVSS dans un tableur).
2. Parcourir les failles **« High »** et **« Critical »** ; repérer pour chacune la **CVE** et le **CVSS**.
3. Lancer en direct le scanner web (rapide, aucune installation) :

```bash
nikto -h http://<CIBLE>
```

> Le corrigé/secours est dans
> [`rapports/reference-vulnerabilites-metasploitable2.md`](rapports/reference-vulnerabilites-metasploitable2.md)
> si le rapport live n'est pas disponible.

## Partie C — Prioriser et vérifier

1. Pour chaque faille, noter le **score CVSS** (0–10) et sa sévérité (faible / moyen / élevé / critique).
2. **Écarter au moins un faux positif** : une faille annoncée par le scanner que `searchsploit` ou
   `nmap --script vuln` ne confirment pas. Expliquer en une ligne pourquoi.
3. Tenir compte de l'**exposition réelle** : une faille critique compte plus sur un service en façade.

> 💡 Un scanner **propose**, il ne **prouve** pas. Deux sources concordantes (scanner + searchsploit,
> ou scanner + nmap vuln) valent mieux qu'une.

---

## Livrable

**Top 5 des vulnérabilités** de la cible, classées par **CVSS décroissant** :

| # | Service / version | CVE | CVSS | Sévérité | Confirmée par |
| --- | --- | --- | --- | --- | --- |
| 1 | | | | | |

+ **le faux positif écarté** et la raison.

À reporter dans [`grille-compte-rendu.md`](grille-compte-rendu.md). Ce top 5 est la **feuille de route
du TP 2**.
