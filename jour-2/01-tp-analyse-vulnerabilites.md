# TP 1 — Analyse de vulnérabilités

**Phase CEH :** 3. Obtention d'accès (préparation) · **Durée :** ~1 h 15 · **Rendu individuel**

## Objectifs

- Relier les **versions** relevées au Jour 1 à des **failles connues** (CVE).
- Prioriser les failles avec le score **CVSS**, puis affiner avec **KEV** et **EPSS** (exploitation réelle).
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

> Le scan OpenVAS de Metasploitable utilisé aujourd'hui est **mis à disposition** dans
> [`rapports/`](rapports/). Inutile d'attendre votre propre installation pour travailler.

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
>
> 🔎 **À remarquer dans le rapport OpenVAS fourni :** il confirme bien la porte dérobée **vsftpd 2.3.4**
> (critique) mais **ne remonte AUCUNE faille Samba** — alors qu'il s'est pourtant authentifié en SMB sur
> le port 445. La faille **usermap (`CVE-2007-2447`)** n'y figure pas : c'est la preuve, avec un outil de
> référence, qu'**un scanner — même OpenVAS — peut rester muet sur une faille bien réelle**. Seule la
> **version** `Samba 3.0.20` + `searchsploit` la révèle. Gardez ce contraste pour votre faux positif / vos
> recoupements.

> ⚠️ N'utilisez jamais `--script vuln` sur le **port 80** : la catégorie lance des scripts HTTP lourds
> qui peuvent **faire planter Kali** (prévoir ≥ 4 Go de RAM). Le web est couvert par **Nikto** (partie B).

Relever, pour chaque service : la **CVE**, une courte description, et la **source** (Exploit-DB / NVD).

## Partie B — Exploiter le rapport OpenVAS fourni + Nikto

Le rapport OpenVAS de la cible est déjà disponible — pas de scan à attendre.

1. Ouvrir le rapport [`rapports/openvas-metasploitable2.pdf`](rapports/openvas-metasploitable2.pdf).
2. Parcourir les failles **« Critical »** et **« High »** ; repérer pour chacune la **CVE** et le **CVSS**.
   Le rapport en liste une dizaine de critiques (dont la porte dérobée **vsftpd 2.3.4** sur le port 6200,
   le RCE **distcc** sur 3632, les services **r-\*** sur 512/513/514, PostgreSQL, VNC, MySQL…) et plusieurs
   failles élevées (dont **UnrealIRCd** sur 6697). De quoi bâtir un top 5 sans difficulté.
3. Lancer en direct le scanner web (rapide, aucune installation) :

```bash
nikto -h http://<CIBLE>
```

## Partie C — Prioriser et vérifier

1. Pour chaque faille, noter le **score CVSS** (0–10) et sa sévérité (faible / moyen / élevé / critique).
2. **Écarter au moins un faux positif** : une faille annoncée par le scanner que `searchsploit` ou
   `nmap --script vuln` ne confirment pas. Expliquer en une ligne pourquoi.
3. Tenir compte de l'**exposition réelle** : une faille critique compte plus sur un service en façade.

> 💡 Un scanner **propose**, il ne **prouve** pas. Deux sources concordantes (scanner + searchsploit,
> ou scanner + nmap vuln) valent mieux qu'une.
>
> 💡 Un même score peut varier selon la version du barème : OpenVAS note vsftpd **9.8 en CVSS v3**, tandis
> que d'anciennes fiches citent **10.0 en CVSS v2**. Les deux sont justes — précisez la version dans votre
> top 5, et restez cohérent d'une ligne à l'autre.

## Partie D — Priorisation réelle : KEV & EPSS

Le **CVSS** mesure la gravité *potentielle* d'une faille. Il ne dit pas si elle est **réellement
exploitée**. Deux sources complémentaires, utilisées en entreprise, répondent à cette question — on les
croise avec le CVSS pour une priorisation moderne.

- **KEV (CISA)** — *Known Exploited Vulnerabilities* : le catalogue des failles **activement exploitées**
  dans la nature. C'est **binaire** : une CVE y est ou non. Si elle y est → **priorité absolue**.
- **EPSS (FIRST)** — *Exploit Prediction Scoring System* : une **probabilité** (0 à 1) que la faille soit
  exploitée dans les **30 jours**. Répond à « va-t-elle être exploitée ? », là où le CVSS dit « à quel
  point serait-ce grave ? ».

```bash
# EPSS : probabilité d'exploitation sous 30 jours (champs epss + percentile)
curl -s "https://api.first.org/data/v1/epss?cve=CVE-2011-2523" | jq '.data[]'

# KEV : la CVE figure-t-elle au catalogue CISA des failles activement exploitées ?
curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json \
  | jq '.vulnerabilities[] | select(.cveID=="CVE-2011-2523")'
#   → résultat vide = absente du KEV ; sinon = exploitée dans la nature, priorité maximale
```

> ℹ️ Ces requêtes ont besoin d'Internet (via le NAT). Hors ligne, utilisez les sites :
> **first.org/epss** et le **catalogue CISA KEV** (`cisa.gov/known-exploited-vulnerabilities-catalog`).
>
> ⚠️ **Un KEV vide ne veut PAS dire « sûre ».** Le catalogue CISA est **curé** et récent (démarré fin
> 2021, directive BOD 22-01) : il ne contient pas toutes les failles historiquement exploitées. Exemple
> concret : `CVE-2011-2523` (backdoor vsftpd) est **absente du KEV**, alors que son **EPSS vaut ≈ 0,98
> (98 %, percentile 99,9)** — quasi-certitude d'exploitation. Même piège qu'en Partie A : l'absence d'une
> source ne prouve rien. On lit **KEV *et* EPSS**, pas l'un ou l'autre.
>
> 💡 **À retenir :** *priorité = gravité (CVSS) × exploitation réelle (KEV/EPSS)*. Une faille **9.8**
> que personne n'exploite peut attendre derrière une **7.5** déjà présente dans le KEV. Pour chacune de
> vos 5 failles, notez donc **si elle est dans le KEV** et son **score EPSS**.

---

## Livrable

**Top 5 des vulnérabilités** de la cible, classées par **gravité et exploitation réelle** :

| # | Service / version | CVE | CVSS (vX) | KEV ? | EPSS | Sévérité | Confirmée par |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | | |

+ **le faux positif écarté** et la raison.
+ Une ligne de commentaire sur l'ordre : **le CVSS seul suffit-il**, ou KEV/EPSS changent-ils la priorité ?

À reporter dans [`grille-compte-rendu.md`](grille-compte-rendu.md). Ce top 5 est la **feuille de route
du TP 2**.
