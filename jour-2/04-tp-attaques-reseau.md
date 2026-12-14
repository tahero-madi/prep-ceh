# TP 4 — Capture de trafic (sniffing)

**Phase CEH :** 2–3. Sniffing · **Durée :** ~30 min · **Rendu individuel**

## Objectifs

- Démontrer concrètement le danger des **protocoles en clair**.
- Retrouver des **identifiants** dans une capture réseau.
- Conclure côté **défense** : pourquoi le chiffrement rend l'écoute inoffensive.

## Périmètre

Cible **unique** : **Metasploitable 2**. Démonstration dirigée sur le réseau du lab. Remplacer `<CIBLE>`
par l'IP de la cible.

> ℹ️ Avec deux machines sur un réseau NAT, on illustre ici le sniffing du **trafic que l'on génère
> soi-même**. L'ARP poisoning (se placer au milieu du trafic des *autres*) est vu en **cours** : il se
> déploie pleinement avec plusieurs victimes sur un même segment.

---

## Étapes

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
   apparaissent **en clair**. Un clic droit → *Follow TCP Stream* reconstitue tout l'échange.
4. **Comparer** : ouvrir une session **SSH** vers la cible et observer que le trafic est **illisible**
   (chiffré).

## Contre-mesures

Rédiger en une phrase la parade, et citer 2–3 mesures réseau complémentaires :

| Risque | Contre-mesure |
| --- | --- |
| Identifiants en clair (FTP, Telnet, HTTP) | bannir ces protocoles → SSH, SFTP, HTTPS |
| ARP poisoning / MITM | Dynamic ARP Inspection, DHCP snooping |
| Vol de session | cookies `HttpOnly` / `Secure`, régénérer l'ID à la connexion |

---

## Livrable

1. **Capture annotée** (copie d'écran Wireshark) montrant `USER` / `PASS` en clair.
2. La **contre-mesure** associée, en une phrase.

À reporter dans [`grille-compte-rendu.md`](grille-compte-rendu.md).

## Synthèse du Jour 2

Vous avez parcouru le cœur offensif du CEH : **évaluer** les failles, **obtenir** l'accès, **élever**
les privilèges, **intercepter** le réseau — et, à chaque étape, la contre-mesure. Message clé :
*une version négligée ou un protocole en clair suffit à perdre une machine ; le chiffrement et la mise à
jour en neutralisent l'essentiel.*
