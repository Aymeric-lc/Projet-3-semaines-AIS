# J18 H2 - Sauvegarde de la base GLPI et stockage hors VM

**Rédaction :** Travail de groupe (Bachelor AIS)  
**Date :** 07/12/2026  
**Semaine :** S3 - Support N2 et projet intégrateur  
**Environnement :** lab.local (Proxmox) - GLPI-SRV 192.168.56.40  

## Objectif

Réaliser la sauvegarde de la base de données GLPI, vérifier l'archive produite, puis la stocker hors de la VM GLPI (conformément à la règle 3-2-1 : la sauvegarde ne doit pas rester sur la machine qu'elle protège).

## 1. Dump de la base de données

Sur GLPI-SRV, nous exportons la base `glpi` avec `mariadb-dump`. L'utilisation de `sudo` (authentification par socket) évite de saisir le mot de passe SQL en clair, donc aucun secret n'apparait à l'écran.

```bash
mkdir -p ~/backup-glpi
cd ~/backup-glpi
sudo mariadb-dump glpi > glpi_db_$(date +%F).sql
```

## 2. Vérification de l'archive

Nous vérifions que le dump a bien été produit et qu'il n'est pas vide :

```bash
ls -lh glpi_db_*.sql
```

Le fichier de dump est présent et contient les données (taille non nulle). Une sauvegarde vide ne vaut rien, cette vérification fait partie du processus.

![Présence de la sauvegarde de la base GLPI](Captures/presence-BDD-glpi.png)

## 3. Stockage hors VM (transfert SCP)

Pour respecter la règle 3-2-1, l'archive ne reste pas sur la VM GLPI : elle est transférée vers un poste Windows via SCP (SSH). Ainsi, une panne de la VM GLPI n'emporte pas la sauvegarde avec elle.

![Transfert SCP vers le poste Windows](Captures/Scp-glpi-windows.png)

L'archive est bien reçue et présente sur le poste Windows, hors de la VM :

![Récupération de la sauvegarde sur Windows](Captures/recup-BDD-windows.png)

## 4. Sécurité de l'archive

- Le dump contient toutes les données de GLPI (tickets, utilisateurs, inventaire) : il est **sensible** et ne doit **jamais** être déposé dans le dépôt GitHub public. Seules les captures de preuve (sans contenu sensible) y figurent.
- Le mot de passe SQL n'apparait pas dans les commandes (authentification par socket via `sudo`).
- L'archive est conservée hors VM, sur un support distinct.

## Synthèse

La base GLPI a été sauvegardée (`mariadb-dump`), l'archive a été vérifiée (présente et non vide), puis déportée hors de la VM vers un poste Windows via SCP. Les trois exigences du H2 sont couvertes : archive produite, vérifiée, stockée hors VM. Le test de restauration de cette sauvegarde fait l'objet du H3.
