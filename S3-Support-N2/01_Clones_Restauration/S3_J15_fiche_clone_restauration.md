# J15 - Virtualisation avancée : clone et restauration

**Rédaction :** Travail de groupe (Bachelor AIS)  
**Date :** 30/11/2026  
**Semaine :** S3 - Support N2 et projet intégrateur  
**Environnement :** lab.local (Proxmox) - UBUNTU-SRV 192.168.56.30, clone UBUNTU-SRV-CLONE 192.168.56.130  

## H2 - Clone de test isolé

### Objectif

Créer un clone d'une VM non critique et lui donner une identité réseau distincte (nom, IP, MAC) pour éviter tout conflit avec l'originale.

### Réalisation

Nous avons cloné la VM UBUNTU-SRV (VM 208) en un clone complet (Full Clone), VM 210 nommée UBUNTU-SRV-CLONE.

![Clonage de UBUNTU-SRV](captures/J15_Clonage_Ubuntu-SRV.png)

Avant de démarrer le clone, nous l'avons isolé du réseau pour éviter un conflit avec l'original : dans Hardware > Network Device, nous avons mis la carte en "Disconnect" (link_down). Nous avons aussi vérifié que la MAC générée (`bc:24:11:84:7c:cf`) était distincte de celle de l'original.

![Matériel du clone : carte réseau (MAC distincte, déconnectée)](captures/J15_UBUNTU-SRV-matériel.png)

Puis, depuis la console du clone, nous avons changé son identité :

```bash
sudo hostnamectl set-hostname ubuntu-srv-clone
sudo nano /etc/netplan/00-installer-config.yaml   # 192.168.56.30 -> 192.168.56.130
sudo netplan apply
```

![Changement du nom d'hôte](captures/J15_Rename_Clone_Ubuntu-SRV.png)

![Configuration IP du clone (.130)](captures/J15_ConfigIP_Ubuntu-SRV-Clone.png)

Nous avons ensuite rebranché la carte (décoché "Disconnect") et vérifié.

### Preuve (clone fonctionnel sans IP dupliquée)

```bash
ip a                     # ens18 UP, 192.168.56.130/24, MAC bc:24:11:84:7c:cf
hostname                 # ubuntu-srv-clone
ping -c 4 192.168.56.30  # l'original repond, 0% packet loss
```

Le ping vers l'original (.30) répond sans perte : les deux machines coexistent sur le réseau sans conflit, avec des identités distinctes (nom, IP, MAC).

![Preuve : ip, hostname et ping vers l'original](captures/j15_clone_ip_ping.png)

### Précaution respectée

Nous n'avons jamais connecté le clone au réseau avec le même nom ou la même IP que l'original : nous avons d'abord isolé la carte, changé l'identité, puis rebranché.

## H3 - Modification réversible et restauration par snapshot

### Objectif

Provoquer un changement réversible, puis restaurer un snapshot et contrôler que le service est revenu à l'état d'origine.

### Déroulé (journal de restauration)

1. **État sain** : prise d'un snapshot du clone nommé `AVANT-TEST`, avant toute modification.

   ![Snapshot AVANT-TEST du clone](captures/J15-H3-snapshot_de_ubuntu_srv_clone.png)

2. **Modification** : changement du contenu de la page web servie par nginx.
   ```bash
   sudo nano /var/www/html/index.html
   ```
   Le titre est passé de "UBUNTU-SRV - 192.168.56.30 - lab.local" à "PAGE MODIFIEE - TEST H3".

   ![Page web du clone](captures/J15_PageWeb_Ubuntu-SRV-clone.png)

3. **Constat** : la page affiche bien le nouveau contenu modifié (vérifié via navigateur / curl).

   ![Test de la page web](captures/J15_TestWEB_Ubuntu-SRV-clone.png)

4. **Restauration** : rollback sur le snapshot `AVANT-TEST` dans Proxmox (VM 210 > Snapshots > Rollback).

5. **Contrôle** : la page réaffiche son contenu d'origine. Le service nginx fonctionne, l'état a bien été restauré.

### Ce que nous retenons

- Un **clone** sert aux essais isolés : c'est une copie indépendante, mais il faut impérativement lui donner une identité réseau distincte, sinon conflit avec l'original.
- Un **snapshot** sert au retour en arrière rapide sur une même machine : il fige un état, et le rollback y ramène la VM en quelques secondes.
- Les deux sont complémentaires : le clone pour tester sans toucher à l'original, le snapshot pour annuler un changement sur une machine donnée.

## Écart signalé

Le clonage a nécessité l'attribution du privilège Proxmox `VM.Clone` par l'administrateur, qui n'était pas donné au départ (l'option Clone n'apparaissait pas dans le menu). Une fois le droit accordé, le clone a pu être réalisé normalement.
