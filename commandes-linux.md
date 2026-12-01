# Fiche de commandes Linux (Ubuntu Server)

Fiche de révision rédigée pendant la séance 2, à partir de mes propres notes. Les exemples viennent des exercices faits sur ma VM `ubuntu-srv`.

---

## Notions de base

| Notion | Explication |
|---|---|
| `/etc` | Dossier qui contient les fichiers de configuration du système et des services |
| `~` | Raccourci vers mon dossier personnel (`/home/<utilisateur>`) |
| Service | Programme qui tourne en arrière-plan (SSH, cron, DHCP, DNS...) |
| `sudo` | Exécute une commande avec les droits d'administrateur |

---

## Navigation

| Commande | Rôle | Exemple |
|---|---|---|
| `pwd` | Affiche le dossier courant | `pwd` |
| `cd` | Change de répertoire courant | `cd /etc` |
| `ls` | Liste le contenu du dossier | `ls` |
| `ls -l` | Liste détaillée (droits, propriétaire, taille, date) | `ls -l` |
| `ls -la` | Liste détaillée, y compris les fichiers cachés | `ls -la` |

---

## Fichiers et dossiers

| Commande | Rôle | Exemple |
|---|---|---|
| `mkdir` | Crée un ou plusieurs dossiers | `mkdir labo2` |
| `touch` | Crée un fichier vide s'il n'existe pas | `touch notes.txt` |
| `echo` | Affiche du texte ou la valeur d'une variable | `echo "Bonjour Linux"` |
| `echo ... > fichier` | Redirige le texte vers un fichier (remplace son contenu) | `echo "Bonjour Linux" > fichier2.txt` |
| `echo ... >> fichier` | Ajoute le texte à la fin du fichier | `echo "suite" >> fichier2.txt` |
| `cp` | Copie un fichier | `cp fichier2.txt copy.txt` |
| `mv` | Déplace ou renomme un fichier | `mv copy.txt renomme.txt` |
| `rm` | Supprime définitivement un fichier (pas de corbeille) | `rm renomme.txt` |

---

## Lire et chercher

| Commande | Rôle | Exemple |
|---|---|---|
| `cat` | Affiche le contenu d'un fichier | `cat fichier2.txt` |
| `less` | Affiche et parcourt un fichier en lecture seule (quitter avec `q`) | `less /etc/os-release` |
| `grep` | Cherche du texte | `grep chris /etc/passwd` |
| `man` | Ouvre l'aide complète d'une commande (quitter avec `q`) | `man ls` |

`/etc/os-release` contient les informations d'identification de la distribution Linux installée.

---

## Droits d'un fichier

| Commande | Rôle | Exemple |
|---|---|---|
| `ls -l <fichier>` | Affiche les informations détaillées d'un fichier, dont ses droits | `ls -l script.sh` |

---

## Utilisateurs

| Commande | Rôle |
|---|---|
| `id` | Affiche l'identité système de l'utilisateur (numéro, groupes) |
| `groups` | Liste les groupes auxquels appartient le compte |
| `sudo adduser stagiaire` | Crée un nouveau compte utilisateur nommé `stagiaire` |
| `sudo -u stagiaire whoami` | Exécute la commande `whoami` en tant qu'utilisateur `stagiaire` |
| `cat /etc/passwd \| grep stagiaire` | Affiche la ligne du fichier des comptes qui concerne `stagiaire` (le `\|` envoie le résultat de `cat` à `grep`) |
| `sudo deluser --remove-home stagiaire` | Supprime l'utilisateur `stagiaire` et son dossier personnel |

---

## Services (`systemctl`)

`systemctl` sert à contrôler les services.

| Commande | Rôle |
|---|---|
| `systemctl status ssh` | Affiche l'état du service SSH |
| `sudo systemctl stop cron` | Arrête immédiatement le service cron |
| `systemctl status cron` | Vérifie l'état de fonctionnement du service cron |
| `sudo systemctl start cron` | Démarre le service cron |
| `sudo systemctl enable cron` | Configure cron pour démarrer automatiquement au lancement du système |
| `systemctl is-enabled ssh` | Vérifie si SSH est configuré pour démarrer automatiquement |

Le journal de l'historique des connexions SSH se consulte avec `journalctl -u ssh`, pas avec `systemctl`.

---

## Journaux

| Commande | Rôle | Exemple |
|---|---|---|
| `journalctl -u <service>` | Présente les journaux d'un service | `journalctl -u ssh` |
| `journalctl -u ssh -n 20 --no-pager` | Affiche les 20 dernières lignes (`-n 20`) directement, sans pagination (`--no-pager`) | `journalctl -u ssh -n 20 --no-pager` |

---

## Réseau

| Commande | Rôle |
|---|---|
| `ip a` | Affiche les interfaces réseau et leurs adresses |
| `ip r` | Affiche la table de routage : la ligne `default via ...` indique ma passerelle |
| `ss -tuln` | Présente les ports en écoute |
| `tracepath <destination>` | Trace le chemin jusqu'à une destination (ex. `tracepath 8.8.8.8`) |

Options de `ss -tuln` : `-t` TCP, `-u` UDP, `-l` ports en écoute (listen), `-n` numéros de ports sans noms.

---

## DNS (résolution de noms)

| Commande | Rôle | Exemple |
|---|---|---|
| `resolvectl status` | Affiche l'état et la configuration de la résolution de noms (DNS, LLMNR, mDNS) | `resolvectl status` |
| `resolvectl query` | Teste et diagnostique la résolution de noms (DNS) | `resolvectl query google.com` |

---

## SSH

| Commande | Rôle |
|---|---|
| `ssh-keygen` | Crée, gère et convertit des paires de clés SSH (une clé publique et une clé privée) pour s'authentifier de manière sécurisée sur des serveurs distants. Exemple : `ssh-keygen -t ed25519` |

La clé **privée** reste secrète sur mon PC. La clé **publique** est copiée sur le serveur (fichier `~/.ssh/authorized_keys`).

---

## À compléter

- Droits : `chmod`
- Fichiers : `head`, `tail`
- Capture : `tcpdump`
