# TP 4 — Capture de trafic & MITM (sniffing + ARP poisoning)

**Phase CEH :** 2–3. Sniffing / MITM · **Durée :** ~45 min · **Rendu individuel**

## Objectifs

- Démontrer concrètement le danger des **protocoles en clair** (Partie A).
- Réaliser un **ARP poisoning** pour se placer en **homme du milieu** (Partie B, en autonomie).
- Conclure côté **défense** : pourquoi le chiffrement rend l'écoute inoffensive.

## Périmètre

Cible **unique** : **Metasploitable 2**. Capture sur le réseau du lab. Remplacer `<CIBLE>` par l'IP de la
cible et `<KALI>` par celle de Kali (`ip a`, interface **eth0**).

> 🧩 **Snapshot** restauré avant de commencer. On reste strictement sur le réseau du laboratoire.

---

## Partie A — Capturer un mot de passe FTP en clair *(guidée)*

> ⚙️ **Avant de commencer.** Les clients FTP/Telnet ne sont pas toujours installés sur Kali récent :
> `sudo apt install -y ftp telnet`. Wireshark a besoin des droits de capture : lancez-le avec `sudo
> wireshark` (ou assurez-vous que votre utilisateur est dans le groupe `wireshark`). L'interface du
> labo est en général **eth0**.

1. Lancer **Wireshark** sur l'interface du laboratoire (**eth0**) et démarrer la capture ; appliquer le
   filtre d'affichage `ftp` (ou `telnet`).
2. Déclencher une connexion en clair vers la cible, avec les identifiants connus (`msfadmin`/`msfadmin`) :

```bash
# FTP
ftp <CIBLE>
# ou Telnet
telnet <CIBLE>
```

3. Dans Wireshark, retrouver les paquets **`USER`** et **`PASS`** : le login et le mot de passe
   apparaissent **en clair**. Un clic droit → *Follow TCP Stream* reconstitue tout l'échange (c'est la
   **copie d'écran** à garder).
4. **Comparer** : ouvrir une session **SSH** vers la cible et observer que le trafic est **illisible**
   (chiffré). Une seconde copie d'écran : le contraste clair / chiffré est le cœur de votre livrable.

## Partie B — ARP poisoning : se placer au milieu *(défi autonome, sans pas-à-pas)*

Jusqu'ici, vous n'avez vu **que votre propre trafic**. Sur un réseau commuté, pour voir (et capturer) le
trafic **d'une autre machine**, il faut s'intercaler entre elle et la passerelle : c'est l'**ARP
poisoning** vu en cours. À vous de le mettre en œuvre — **cette partie est volontairement sans guide
détaillé**.

**Scénario (2 VM).** La **victime** est **Metasploitable** ; l'**attaquant** est **Kali**, qui se fait
passer pour la **passerelle NAT** auprès de la victime (et inversement). Tout le trafic sortant de
Metasploitable transite alors par Kali — un vrai MITM.

**Objectif à atteindre :**
1. Empoisonner le cache ARP de la cible pour que **Kali** y apparaisse comme la **passerelle**.
2. Faire en sorte que la cible **garde sa connectivité** (sinon l'attaque se voit immédiatement).
3. **Prouver** que vous êtes au milieu : capturer, depuis Kali, un paquet émis par la cible vers
   l'extérieur.

**Quelques pistes (à vous de chercher le reste) :** les outils `ettercap` / `bettercap` sont sur Kali ;
pensez au **routage** côté attaquant (`net.ipv4.ip_forward`) ; vérifiez le **cache ARP de la cible**
(`arp -a`) *avant / après* pour constater l'empoisonnement ; `arpspoof` (paquet `dsniff`) est une
alternative minimaliste.

> ⚠️ À deux machines, la « victime » est Metasploitable elle-même : l'exercice démontre le **mécanisme**.
> Sur un vrai réseau à plusieurs postes, la même technique capte le trafic de **tiers** — d'où sa gravité.

## Contre-mesures

Rédiger en une phrase la parade, et citer 2–3 mesures réseau complémentaires :

| Risque | Contre-mesure |
| --- | --- |
| Identifiants en clair (FTP, Telnet, HTTP) | bannir ces protocoles → SSH, SFTP, HTTPS |
| ARP poisoning / MITM | Dynamic ARP Inspection, DHCP snooping |
| Vol de session | cookies `HttpOnly` / `Secure`, régénérer l'ID à la connexion |

---

## Livrable

1. **Partie A** — capture annotée (copie d'écran Wireshark) montrant `USER` / `PASS` **en clair**, et la
   même session **SSH illisible** en regard.
2. **Partie B** — preuve du MITM : le **cache ARP de la cible** avant / après empoisonnement (`arp -a`)
   **et** un paquet de la cible capturé depuis Kali. Décrivez en 2–3 lignes la démarche suivie.
3. Les **contre-mesures** associées (clair → chiffrement ; ARP poisoning → Dynamic ARP Inspection).

À reporter dans [`grille-compte-rendu.md`](grille-compte-rendu.md).

## Synthèse du Jour 2

Vous avez parcouru le cœur offensif du CEH : **évaluer** les failles, **obtenir** l'accès, **élever**
les privilèges, **intercepter** le réseau — et, à chaque étape, la contre-mesure. Message clé :
*une version négligée ou un protocole en clair suffit à perdre une machine ; le chiffrement et la mise à
jour en neutralisent l'essentiel.*
