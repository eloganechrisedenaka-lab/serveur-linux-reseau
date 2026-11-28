# Serveur Linux pour le réseau : journal de labo (en cours)

Montée en compétence sur Linux côté serveur : machine virtuelle Ubuntu Server, accès SSH, puis services réseau (DHCP, DNS), pare-feu et analyse du trafic. Ce dépôt est un journal : une séance documentée à la fois.

- **Auteur** : Aka Elogane Chris-Eden
- **Statut** : en cours (séance 1 terminée)
- **Outils** : VirtualBox, Ubuntu Server 26.04.1 LTS, MobaXterm, SSH
- **Projets liés** : [reseau-entreprise-vlan](https://github.com/eloganechrisedenaka-lab/reseau-entreprise-vlan) (Packet Tracer) et [analyse-reseau-wireshark](https://github.com/eloganechrisedenaka-lab/analyse-reseau-wireshark) (analyse de trafic)

---

## Plan

| Séance | Contenu | État |
|---|---|---|
| 1 | VM Ubuntu Server, réseau en mode pont, connexion SSH | ✅ |
| 2 | Ligne de commande, droits, services (`systemctl`), diagnostic réseau (`ip`, `ss`, `tcpdump`), clés SSH | À venir |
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
| Temps de réponse | 21,6 / 26,5 / 24,6 / 300 ms (moyenne 93 ms) |

Les adresses MAC et IPv6 sont masquées sur la capture.

### Ce que j'en retiens

- **Pont ou NAT** : en mode pont, la VM a sa propre adresse sur le réseau local et est joignable en SSH depuis le PC. En NAT, elle est cachée derrière l'hôte, et il faut une redirection de ports pour l'atteindre.
- **Une adresse obtenue par DHCP peut changer** : en cas d'échec de connexion SSH, je vérifie d'abord l'adresse actuelle avec `ip a` dans la VM.
- **Le pic à 300 ms** est isolé et vient de ma liaison Internet (déjà observée dans mes captures TCP), pas de la VM. La moyenne et l'écart-type sont faussés par cette valeur.
- **Vérifier ce qu'on télécharge** : l'empreinte SHA-256 prouve que l'ISO n'a pas été altéré.

### Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Téléchargement de l'ISO bloqué | Protection de Windows et du navigateur, sur un fichier volumineux | Source vérifiée (site officiel), puis contrôle de l'empreinte SHA-256 |
| `Get-FileHash` : fichier introuvable | PowerShell ouvert dans `C:\Windows\System32` | Se placer dans le dossier de l'ISO (`cd $HOME\Downloads`) |
| Lettre « D » répétée dans la VM | Touche perçue comme restée enfoncée | Appuyer une fois sur la touche, et travailler en SSH avec le clavier de Windows |

---

## Prochaines étapes

- Ligne de commande Linux : fichiers, droits, utilisateurs, services.
- Authentification par **clé SSH** et désactivation du mot de passe.
- Diagnostic réseau avec `ip`, `ss` et `tcpdump`, puis lecture des captures dans Wireshark.
- Installation d'un serveur **DHCP** et d'un serveur **DNS**.
- Pare-feu avec `nftables` ou `ufw`.
