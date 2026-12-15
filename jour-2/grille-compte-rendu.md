# Jour 2 — Grille de compte rendu

**Nom, prénom :** _______________________  ·  **Date :** __________

> 📌 **Rendu individuel.** Chaque étudiant rend son **propre** compte rendu — pas de travail en binôme.
> Envoyez-le en **message privé au formateur sur Microsoft Teams** (fichier PDF ou Markdown).

Rendre un compte rendu clair et **reproductible** : commandes exactes, captures utiles, et surtout les
**contre-mesures**. La chaîne d'attaque du TP 2 est le cœur du rendu.

---

## TP 1 — Analyse de vulnérabilités

**Top 5 des vulnérabilités** (classées par gravité et exploitation réelle)

| # | Service / version | CVE | CVSS (vX) | KEV ? | EPSS | Sévérité | Confirmée par |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |

**Faux positif écarté** (lequel, et pourquoi) :

**Priorisation** (le CVSS seul suffit-il, ou KEV/EPSS changent-ils l'ordre ?) :

## TP 2 — Exploitation & mots de passe

**Chaîne d'attaque** (étape par étape, avec les commandes exactes)

1. Faille exploitée / module :
2. Accès obtenu (type de shell, `uid`) :
3. Mot de passe en ligne (Hydra) — login / mot de passe :
4. Mots de passe hors ligne (John) — comptes cassés :

**3 contre-mesures priorisées**
1.
2.
3.

## TP 3 — Élévation & détection

**Preuve de l'élévation** (commande + résultat → root) :

**Traces retrouvées dans les journaux**

| Journal | Indice observé | Action offensive correspondante |
| --- | --- | --- |
| | | |
| | | |

## TP 4 — Capture de trafic & MITM

**A — Identifiants capturés en clair** (copie d'écran Wireshark FTP + session SSH illisible en regard) :

**B — ARP poisoning** (cache ARP cible avant/après + paquet intercepté ; 2–3 lignes de démarche) :

**Contre-mesures** (clair → chiffrement ; ARP poisoning → Dynamic ARP Inspection) :

---

## Synthèse (5 lignes max)

Quelle **unique** contre-mesure aurait, selon vous, stoppé l'attaque le plus tôt dans la chaîne, et
pourquoi ?

---

### Barème indicatif (/20)

| Critère | Points |
| --- | --- |
| Priorisation des vulnérabilités (CVE + CVSS, faux positif) | 4 |
| Chaîne d'exploitation exacte et reproductible | 7 |
| Élévation de privilèges + lecture des journaux | 5 |
| Qualité des contre-mesures | 4 |
