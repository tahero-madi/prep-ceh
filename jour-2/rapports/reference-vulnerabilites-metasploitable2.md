# Référence — Vulnérabilités attendues sur Metasploitable 2

Corrigé du TP 1 et **filet de sécurité** si le rapport OpenVAS live n'est pas prêt. Les scores sont en
**CVSS v2** (le format historiquement affiché par OpenVAS/Greenbone) ; le CVSS v3 est indiqué quand il
diffère nettement. À recouper toujours avec `searchsploit` et `nmap --script vuln`.

> ⚠️ Un scanner **propose**, il ne **prouve** pas. Ce tableau liste les failles réellement présentes et
> exploitables sur Metasploitable 2 — c'est aussi la grille de correction du top 5.

## Top vulnérabilités (par CVSS)

| Service / port | Vulnérabilité | CVE | CVSS v2 | Impact |
| --- | --- | --- | --- | --- |
| FTP · 21 | Porte dérobée **vsftpd 2.3.4** | CVE-2011-2523 | **10.0** (v3 9.8 critique) | Shell **root** sans authentification (port 6200) |
| distccd · 3632 | Exécution de commandes **distcc** | CVE-2004-2687 | **9.3** | Exécution de code à distance |
| IRC · 6667 | Porte dérobée **UnrealIRCd 3.2.8.1** | CVE-2010-2075 | **7.5** (v3 9.8) | Exécution de commandes à distance |
| SMB · 139/445 | **Samba « username map script »** | CVE-2007-2447 | **6.0** | RCE **root** (exploité en non-authentifié → critique en pratique) |
| SSH/SSL | Clés faibles **Debian OpenSSL** (PRNG prévisible) | CVE-2008-0166 | Élevé | Clés SSH/SSL devinables |
| PHP · 80 | **php-cgi** injection d'arguments | CVE-2012-1823 | 7.5 | Exécution de code (si php-cgi exposé) |

## Mauvaises configurations (sans CVE unique) — souvent remontées en « High »

| Service / port | Problème | Impact |
| --- | --- | --- |
| Backdoor · 1524 | Shell **ingreslock** laissé ouvert | Accès root direct par simple connexion |
| Tomcat · 8180 | Identifiants **manager** par défaut (`tomcat`/`tomcat`) | Déploiement d'un WAR → exécution de code |
| r-services · 512/513/514 | **rexec / rlogin / rsh** | Authentification faible, trafic en clair |
| NFS · 2049 | Export `/` à tous, `no_root_squash` | Montage et lecture/écriture du système de fichiers |
| MySQL · 3306 / PostgreSQL · 5432 | Comptes par défaut / mots de passe faibles | Accès base de données |
| Telnet · 23 / FTP · 21 | Protocoles **en clair** | Interception d'identifiants (voir module 4) |

## Lien avec la suite du Jour 2

- Les failles **vsftpd** et **Samba** sont exploitées en pratique au **TP 2** (Metasploit).
- Les comptes et mots de passe faibles alimentent les attaques **Hydra / John** du TP 2.
- Les protocoles en clair (Telnet, FTP) sont capturés au **TP 4** (Wireshark).

## Sources

Scores et descriptions issus des fiches CVE officielles (NVD / éditeurs) :

- [CVE-2011-2523 (vsftpd 2.3.4)](https://nvd.nist.gov/vuln/detail/CVE-2011-2523) — CVSS v2 10.0, v3 9.8.
- [CVE-2010-2075 (UnrealIRCd 3.2.8.1)](https://nvd.nist.gov/vuln/detail/CVE-2010-2075) — CVSS v2 7.5.
- [CVE-2007-2447 (Samba username map script)](https://nvd.nist.gov/vuln/detail/CVE-2007-2447) — CVSS v2 6.0 (vecteur AV:N/AC:M/Au:S).
- [CVE-2004-2687 (distcc)](https://nvd.nist.gov/vuln/detail/CVE-2004-2687) — CVSS v2 9.3.
- [CVE-2008-0166 (Debian OpenSSL)](https://nvd.nist.gov/vuln/detail/CVE-2008-0166).
- [CVE-2012-1823 (php-cgi)](https://nvd.nist.gov/vuln/detail/CVE-2012-1823).

> Le rapport OpenVAS réel (`openvas-metasploitable2.pdf`) peut afficher davantage d'entrées (informations,
> faux positifs). L'exercice consiste justement à **prioriser** et à **vérifier**.
