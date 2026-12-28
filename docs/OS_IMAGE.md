# Image OS Homelab (qcow2)

Appliance **Buildroot** : noyau Linux **6.1 LTS**, systemd, glibc, Python 3 (intégrations), BlueZ/D-Bus (BLE), OpenSSH.
Démarrage **UEFI** (GRUB), disque GPT : ESP (64 Mo) + racine ext4 (1,5 Go, **agrandie automatiquement** au disque).

> Cette image n'a pas pu être construite dans l'environnement de développement (pas de Buildroot/QEMU) :
> le premier build Jenkins `BUILD_OS=true` est son premier test. Le smoke test QEMU échoue le build si l'image ne démarre pas.

## 1. Construire

Jenkins : cocher `BUILD_OS` (étapes de `deploy/jenkins-stage-os.groovy`, à fusionner dans le Jenkinsfile). Produit
`homelab-os-<v>.img` (raw), `homelab-os-<v>.qcow2` (compressée) et `SHA256SUMS-<v>`, poussés dans `homelab-os`.

À la main (Debian/Ubuntu, ~30 Go libres, 1 h) :
```bash
sudo apt-get install build-essential git curl wget cpio unzip rsync bc file python3 libncurses-dev libssl-dev \
  libelf-dev flex bison xz-utils qemu-system-x86 qemu-utils ovmf e2fsprogs dosfstools mtools
# dist/ doit contenir les 3 binaires, homelab-web-<v>.tar.gz et integrations-py-<v>.tar.gz (build Jenkins)
FORCE_UNSAFE_CONFIGURE=1 os/scripts/build-os.sh 0.1.0 6.1    # -> build/os/homelab-os.{img,qcow2}
os/scripts/smoke-qemu.sh build/os/homelab-os.qcow2           # démarre l'image et vérifie la chaîne complète
```
Variables : `BR_VERSION` (Buildroot, défaut 2024.02.9), `KERNEL_FULL` (défaut 6.1.115), `BR2_DL_DIR` (cache), `JOBS`.

Contenu du dépôt : `os/br2-external/` (arbre externe Buildroot : `configs/homelab_defconfig`, paquet `homelab`,
`board/homelab/` = noyau (`linux.fragment`), GRUB, genimage, overlay systemd/réseau), `os/scripts/{build-os,smoke-qemu}.sh`.

## 2. Utiliser l'image

Premier démarrage : `homelab-firstboot` génère `/etc/homelab/homelab.env` avec un **token d'accès aléatoire**, affiché sur la console :
`Token d'accès Homelab : …`. Ce token sert à la 1re connexion : l'UI propose ensuite de créer votre compte (identifiant + mot de passe, stockés dans `/var/lib/homelab/users.json`). Réseau en DHCP, nom `homelab` (mDNS : `homelab.local`). UI : `http://homelab.local:8080`.
Connexion console/SSH : `root` / `homelab` (**à changer**, `passwd`) ; SSH n'accepte `root` que par clé.
Les intégrations Python créent leurs venv au premier lancement (accès Internet requis, quelques minutes).

### Proxmox
```bash
qm create 200 --name homelab --memory 2048 --cores 2 --bios ovmf --machine q35 \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=0 --net0 virtio,bridge=vmbr0 --serial0 socket --agent enabled=1
qm importdisk 200 homelab-os-<v>.qcow2 local-lvm
qm set 200 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-200-disk-1 --boot order=scsi0
qm resize 200 scsi0 +8G      # facultatif : la racine s'agrandit seule au démarrage
qm start 200
```
(Secure Boot désactivé : GRUB n'est pas signé.)

**Adresse IP sans rien chercher** : l'image embarque l'agent invité QEMU (`qemu-ga`), activé par `--agent enabled=1`
(à ajouter avec `qm set 200 --agent enabled=1` puis redémarrer la VM si elle existe déjà). Ensuite :
`qm guest cmd 200 network-get-interfaces` et l'IP s'affiche aussi dans l'onglet *Résumé* de la VM.
L'IP et le token sont aussi affichés sur la console (noVNC) avant l'invite `homelab login:`. Clé USB Zigbee/Z-Wave/Bluetooth : passthrough USB de la VM.

### libvirt / virt-manager
```bash
virt-install --name homelab --memory 2048 --vcpus 2 --import --osinfo linux2022 \
  --disk path=/var/lib/libvirt/images/homelab-os.qcow2,bus=virtio --boot uefi --network network=default
```

### QEMU direct
```bash
qemu-system-x86_64 -machine q35,accel=kvm -m 2048 -smp 2 -cpu host \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE.fd \
  -drive file=homelab-os.qcow2,if=virtio -nic user,hostfwd=tcp::8080-:8080 -nographic
```

### Machine physique
`dd if=homelab-os-<v>.img of=/dev/sdX bs=4M status=progress` (disque entier, UEFI).

## 3. Disque, données, mises à jour
- Tout est sur le disque : `/var/lib/homelab` (données), `/etc/homelab` (configuration). Pour agrandir : agrandir le disque virtuel puis redémarrer.
- Mise à jour : démarrer la nouvelle image avec un **second disque** n'est pas géré ; procédure supportée = sauvegarder
  `/var/lib/homelab` + `/etc/homelab`, déployer la nouvelle image, restaurer les deux dossiers.

## 4. Dépannage
| Symptôme | Piste |
|---|---|
| Écran noir sous Proxmox | `--bios ovmf` et Secure Boot désactivé (`pre-enrolled-keys=0`) |
| Admin unique perdu | `rm /var/lib/homelab/users.json && systemctl restart homelab-ui`, puis token → création du compte |
| Pas de token à l'écran | il est affiché sur la console (noVNC) et sur la série (`qm terminal 200`) ; sinon lire `/etc/homelab/homelab.env` |
| « No guest agent configured » (Proxmox) | `qm set 200 --agent enabled=1` puis redémarrer la VM (l'agent est dans l'image) |
| `homelab.local` introuvable | utiliser l'IP (`ip -4 a` sur la console) ; mDNS peut être bloqué par le réseau |
| Intégration Python en erreur « pip » | le venv n'a pas pu être créé : accès Internet ? `journalctl -u homelab-core` |
| Aucune résolution de nom (pip, météo : « Name or service not known ») | image récente : `systemd-resolved` + DNS de secours publics (1.1.1.1, 9.9.9.9, 8.8.8.8) intégrés ; vérifier `resolvectl status` et `ls -l /etc/resolv.conf` ; si `resolvectl query` répond « DNSSEC validation failed: missing-key », la validation DNSSEC est en cause : l'image la désactive (`DNSSEC=no`), sur une image plus ancienne ajouter `DNSSEC=no` dans `/etc/systemd/resolved.conf.d/dns.conf` puis `systemctl restart systemd-resolved` |
| Disque non agrandi | `journalctl -u homelab-growfs` |
