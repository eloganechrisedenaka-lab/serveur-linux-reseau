# Serveur Linux pour le réseau : journal de labo (en cours)

Montée en compétence sur Linux côté serveur : machine virtuelle Ubuntu Server, accès SSH, puis services réseau (DHCP, DNS), pare-feu et analyse du trafic. Ce dépôt est un journal : une séance documentée à la fois.

- **Auteur** : Aka Elogane Chris-Eden
- **Statut** : en cours (séances 1 et 2 terminées)
- **Outils** : VirtualBox, Ubuntu Server 26.04.1 LTS, MobaXterm, SSH
- **Projets liés** : [reseau-entreprise-vlan](https://github.com/eloganechrisedenaka-lab/reseau-entreprise-vlan) (Packet Tracer) et [analyse-reseau-wireshark](https://github.com/eloganechrisedenaka-lab/analyse-reseau-wireshark) (analyse de trafic)

---

## Plan

| Séance | Contenu | État |
|---|---|---|
| 1 | VM Ubuntu Server, réseau en mode pont, connexion SSH | ✅ |
| 2 | Ligne de commande, droits, services (`systemctl`), diagnostic réseau (`ip`, `ss`, `tcpdump`), clés SSH | ✅ |
| 3 | Serveur DHCP et DNS | À venir |
| 4 | Pare-feu (`nftables` ou `ufw`) et capture du trafic dans Wireshark | À venir |

---

## Séance 1 : machine virtuelle et accès SSH

### Environnement

| Élément | Valeur |
|---|---|
| Hôte | PC Windows, 16 Go de RAM, virtualisation activée |
| Hyperviseur | VirtualBox |
| Système invité | Ubuntu Server 26.04.1 LTS (`ubuntu-26.04.1-live-server-amd64.iso`) |
| Ressources de la VM | 2 Go de RAM, 2 processeurs, disque de 25 Go (alloué dynamiquement) |
| Réseau | Accès par pont (Bridged) sur la carte Wi-Fi |
| Nom du serveur | `ubuntu-srv` |
| Client SSH | MobaXterm |

### Déroulement

1. **Téléchargement de l'ISO** depuis le site officiel d'Ubuntu (version Server, pas Desktop : pas d'interface graphique, comme un serveur d'entreprise).
2. **Vérification de l'intégrité** : l'empreinte SHA-256 du fichier, calculée avec `Get-FileHash`, a été comparée à la valeur publiée pour cette image.
   ```
   Get-FileHash .\ubuntu-26.04.1-live-server-amd64.iso -Algorithm SHA256
   ```
3. **Création de la VM** dans VirtualBox, avec l'option « Skip Unattended Installation » pour installer à la main et comprendre chaque étape.
4. **Réseau en mode pont** : la VM se branche directement sur le réseau local et reçoit sa propre adresse IP par DHCP, comme un vrai équipement.
5. **Installation d'Ubuntu Server** : langue English, clavier French, disque entier, utilisateur et mot de passe de lab, **OpenSSH server installé**, aucun snap.
6. **Connexion SSH** depuis MobaXterm vers l'adresse de la VM.

### Résultats

Commandes lancées dans la VM via SSH :

```
whoami
ip a
pwd
ls
hostname
ping -c 4 8.8.8.8
```

![Connexion SSH et ip a](captures/ssh-moba-ip-a.png)

| Observation | Valeur |
|---|---|
| Adresse IPv4 de la VM | `192.168.1.11/24`, obtenue par DHCP (interface `enp0s3`) |
| Réseau de l'hôte | Même sous-réseau `192.168.1.0/24` : le mode pont fonctionne |
| Connexion à Internet | `ping 8.8.8.8` : 4 paquets envoyés, 4 reçus, 0 % de perte, TTL 116 |
| Temps de réponse | 22,0 / 22,3 / 24,3 / 36,8 ms (min 21,96, moyenne 26,3, max 36,8 ms) |

Les adresses MAC et IPv6 sont masquées sur la capture.

### Ce que j'en retiens

- **Pont ou NAT** : en mode pont, la VM a sa propre adresse sur le réseau local et est joignable en SSH depuis le PC. En NAT, elle est cachée derrière l'hôte, et il faut une redirection de ports pour l'atteindre.
- **Une adresse obtenue par DHCP peut changer** : en cas d'échec de connexion SSH, je vérifie d'abord l'adresse actuelle avec `ip a` dans la VM.
- **Stabilité de la liaison** : un premier essai avait montré un pic isolé à 300 ms, qui ne s'est pas reproduit. Il venait de ma liaison Internet (instabilité déjà observée dans mes captures TCP), pas de la VM.
- **Vérifier ce qu'on télécharge** : l'empreinte SHA-256 prouve que l'ISO n'a pas été altéré.

### Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Téléchargement de l'ISO bloqué | Protection de Windows et du navigateur, sur un fichier volumineux | Source vérifiée (site officiel), puis contrôle de l'empreinte SHA-256 |
| `Get-FileHash` : fichier introuvable | PowerShell ouvert dans `C:\Windows\System32` | Se placer dans le dossier de l'ISO (`cd $HOME\Downloads`) |
| Lettre « D » répétée dans la VM | Touche perçue comme restée enfoncée | Appuyer une fois sur la touche, et travailler en SSH avec le clavier de Windows |

---

## Séance 2 : ligne de commande, diagnostic réseau et clé SSH

Fiche de révision de mes commandes : [commandes-linux.md](commandes-linux.md).

### Ce qui a été fait

1. **Mise à jour du système** : `sudo apt update` puis `sudo apt upgrade -y` (12 mises à jour de sécurité étaient en attente).
2. **Ligne de commande** : navigation, fichiers (`mkdir`, `touch`, `cp`, `mv`, `rm`), lecture (`cat`, `less`, `grep`), utilisateurs (`adduser`, `id`, `deluser`), services (`systemctl status | stop | start | enable`).
3. **Diagnostic réseau** : `ip a`, `ip r`, `ss -tuln`, `resolvectl query`.
4. **Capture avec `tcpdump`** sur la VM, analysée dans Wireshark.
5. **Authentification par clé SSH** (ed25519, protégée par une passphrase).

### Diagnostic réseau de la VM

| Observation | Valeur |
|---|---|
| Passerelle par défaut | `192.168.1.1` (route `default via ... proto dhcp`) |
| Réseau local | `192.168.1.0/24`, route directement connectée |
| Résolution de `google.com` | Adresses IPv4 et IPv6 obtenues par DNS en 13,3 ms |
| Nom inexistant (`google1.com`) | Réponse sans enregistrement du type demandé |

**Ports en écoute (`ss -tuln`) :**

![ss -tuln](captures/ss-tuln.png)

| Port | Écoute | Rôle |
|---|---|---|
| 22 (TCP) | `0.0.0.0` et `[::]` | SSH : le seul port accessible depuis le réseau |
| 53 (TCP et UDP) | `127.0.0.53`, `127.0.0.54` | Résolveur DNS local |
| 68 et 546 (UDP) | Interface `enp0s3` | Clients DHCP (IPv4 et IPv6) |
| 323 (UDP) | `127.0.0.1` et `::1` | Service local, lié à la synchronisation de l'heure |
| 6010 (TCP) | `127.0.0.1` et `::1` | Redirection d'affichage X11 ouverte par SSH |

Les adresses `127.x` et `::1` ne sont joignables que depuis la VM elle-même : seul le port 22 est exposé au réseau.

### Capture sur la VM (`tcpdump`) et comparaison avec le PC

```
sudo tcpdump -i enp0s3 -n -c 100 -w capture-vm.pcap icmp or port 53
```

Le fichier a ensuite été récupéré par SFTP et ouvert dans Wireshark.

![Capture côté VM](captures/wireshark-capture-vm.png)

| | Capture sur la VM | Capture sur le PC (ping vers 8.8.8.8) |
|---|---|---|
| TTL de la requête | 128 (départ Windows) | 128 |
| TTL de la réponse | 64 (départ Linux) | 116 (serveur de Google, environ 12 routeurs traversés) |
| Temps requête → réponse | environ 38 microsecondes | environ 22 à 31 ms |
| Ce que le délai représente | Temps de traitement de la VM, sans réseau | Aller-retour réel sur Internet |

![Capture côté PC](captures/wireshark-pc-icmp-google.png)

**Observation :** depuis le PC, Wireshark ne voit aucun paquet d'un ping entre le PC et la VM (filtre `ip.addr == <VM> && ip.addr == <PC>`), alors que le ping réussit et qu'il est visible côté VM avec `tcpdump`. Explication probable : en mode pont, le trafic entre l'hôte et la VM est géré par le pilote VirtualBox et ne passe pas par la carte Wi-Fi capturée. Wireshark voit en revanche le trafic de la VM vers Internet (par exemple des échanges de synchronisation de l'heure). Cette hypothèse n'a pas été vérifiée plus loin.

### Authentification par clé SSH

1. Génération de la paire : `ssh-keygen -t ed25519`, avec une passphrase.
2. Copie de la clé publique dans `~/.ssh/authorized_keys` sur la VM (droits `700` sur le dossier, `600` sur le fichier).
3. Connexion testée depuis PowerShell et depuis MobaXterm : la passphrase de la clé est demandée, pas le mot de passe du compte.

![Connexion par clé](captures/ssh-cle-passphrase.png)

Lors de la connexion sur une nouvelle adresse, SSH a indiqué que l'empreinte du serveur était déjà connue sous une autre adresse : c'est la même VM, dont l'adresse DHCP a changé.

**État de la configuration SSH :**

| Paramètre | Valeur actuelle |
|---|---|
| `PasswordAuthentication` | `yes` (le mot de passe reste accepté) |
| `PermitRootLogin` | `prohibit-password` (valeur par défaut : root uniquement par clé) |

La désactivation du mot de passe est prévue mais pas encore faite.

### Ce que j'en retiens

- **Où l'on capture change ce que l'on voit** : le même ping montre un délai de quelques dizaines de microsecondes côté VM et de plusieurs millisecondes côté Internet. Le TTL de départ identifie le système (128 Windows, 64 Linux).
- **Réduire la surface d'attaque** : `ss -tuln` montre quels services sont accessibles. Ici, un seul port est exposé.
- **Empreinte du serveur** : une même empreinte sous une nouvelle adresse est normale avec le DHCP ; une empreinte différente pour une même adresse est un avertissement à ne pas ignorer.
- **Adresses DHCP instables** : la VM a eu successivement `.11`, `.12`, `.10` puis `.7`. Un serveur devrait avoir une adresse fixe ou une réservation DHCP.

### Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| `command not found` sur un motif de `grep` | Le motif avait été tapé sur une ligne séparée | Garder la commande et ses arguments sur la même ligne |
| Fichier `test-windows.txt.txt` | Windows masquait la vraie extension | Afficher les extensions, renommer avec `mv` |
| Pings PC-VM invisibles dans Wireshark | Particularité du mode pont (hypothèse) | Capturer côté VM avec `tcpdump` |

---

## Prochaines étapes

- Désactiver l'authentification par mot de passe SSH, puis tester le refus.
- Serveur **DHCP** et serveur **DNS** sur la VM (avec une adresse fixe).
- Pare-feu avec `nftables` ou `ufw`.
- Capture du trafic DHCP et DNS du serveur dans Wireshark.
