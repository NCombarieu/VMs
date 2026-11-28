# vm

Petites VM QEMU/KVM jetables, créées en une commande depuis un template cloud-init.

- **Aucun sudo** : réseau en mode utilisateur, SSH redirigé sur `127.0.0.1:<port>`.
- **Instantané** : le disque de chaque VM est un overlay sur une image cloud partagée, téléchargée au premier usage.
- **Un seul script bash**, sans libvirt.

## Prérequis

Linux avec `/dev/kvm` accessible, et :

| Distribution | Paquets |
|---|---|
| Fedora / Debian / Ubuntu | `qemu-system-x86`, `qemu-utils` (ou `qemu-img`), `genisoimage` |
| RHEL / AlmaLinux | `qemu-kvm-core`, `qemu-img`, `xorriso` |

Plus `curl`, `ssh` et une clé publique dans `~/.ssh/` (`ssh-keygen -t ed25519`).

## Démarrage

```sh
git clone https://github.com/NCombarieu/VMs.git && cd VMs
./vm new web -t debian13-docker -p 8080:80   # crée, démarre, attend la fin de cloud-init
./vm ssh web
```

La VM a un utilisateur à ton nom, avec ta clé SSH et `sudo` sans mot de passe.

## Commandes

```
vm new <nom> [-t template] [-m Mo] [-c cpus] [-d taille] [-p hote:invite]...
vm up | down <nom>      démarrer / arrêter
vm reset <nom>          repartir d'un disque neuf (même template)
vm rm [-y] <nom>        supprimer la VM et son disque
vm ssh <nom> [cmd]      se connecter
vm console <nom>        suivre la console série
vm wait <nom>           attendre SSH + fin du provisionnement
vm ls | templates | images
```

Pour utiliser `ssh <nom>` (et donc `scp`, Ansible, VS Code…) partout, ajouter en tête de `~/.ssh/config` :

```
Include /chemin/vers/VMs/ssh_config
```

## Templates

Un template est un fichier cloud-init `templates/<nom>.yaml` avec un en-tête :

```yaml
#cloud-config
# desc: Debian 13 + docker
# image: debian13
# mem: 2048
# cpus: 2
# disk: 20G

packages:
  - docker.io
runcmd:
  - usermod -aG docker @USER@
```

`@USER@`, `@NAME@` et `@FQDN@` sont remplacés à la création. L'utilisateur, la clé SSH et le nom d'hôte sont ajoutés automatiquement.

Les images de base sont déclarées dans `images.conf` (`nom  url`) ; n'importe quelle image cloud qcow2 avec cloud-init convient.

## Variables d'environnement

| Variable | Défaut | Rôle |
|---|---|---|
| `VM_TEMPLATE` | `alma9` | template par défaut de `vm new` |
| `VM_USER` | `$USER` | utilisateur créé dans la VM |
| `VM_DOMAIN` | `lab.local` | domaine du FQDN |
| `VM_SSH_KEY` | `~/.ssh/id_ed25519.pub`, … | clé publique injectée |
| `VM_TIMEOUT` | `1200` | attente max de cloud-init, en secondes |

## Arborescence

```
vm            le script
images.conf   catalogue des images cloud
templates/    templates cloud-init
images/       images de base téléchargées   (ignoré par git)
machines/     une VM par dossier            (ignoré par git)
ssh_config    généré par vm                 (ignoré par git)
```
