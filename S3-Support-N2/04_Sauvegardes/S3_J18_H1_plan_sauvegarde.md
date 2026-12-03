# J18 H1 - Plan de sauvegarde GLPI

**Rédaction :** ASLAM Zishan - travail de groupe (Bachelor AIS)
**Date :** 03/12/2026
**Semaine :** S3 - Support N2 et projet intégrateur
**Environnement :** lab.local (Proxmox) - GLPI-SRV 192.168.56.40

## Objectif

Définir une stratégie de sauvegarde de GLPI (base de données, fichiers et configuration) permettant de restaurer le service en cas de panne ou de perte de données, avec des objectifs RPO/RTO pédagogiques.

## 1. Périmètre - ce que l'on sauvegarde

Trois éléments, complémentaires :

| Élément | Chemin / source | Contenu |
|---------|-----------------|---------|
| Base de données | MariaDB (base `glpi`) | tickets, utilisateurs, inventaire, SLA, base de connaissances |
| Fichiers applicatifs | `/var/www/glpi` | code, documents joints aux tickets, plugins |
| Configuration | `/var/www/glpi/config` | réglages, connexion à la base (fichier sensible) |

Sans les trois, la restauration est incomplète : la base seule ne suffit pas (il manque les documents joints), les fichiers seuls non plus (il manque les données).

## 2. Stratégie retenue : complète + différentielle

Nous combinons une sauvegarde complète périodique avec des sauvegardes différentielles entre deux, comme le recommandent les bonnes pratiques (une différentielle n'a de sens que reposée sur un full de référence).

| Fréquence | Type | Base MariaDB | Fichiers GLPI |
|-----------|------|--------------|---------------|
| Hebdomadaire (dimanche) | Complète (full) | Dump SQL complet | Archive complète de `/var/www/glpi` |
| Quotidienne (lundi à samedi) | Différentielle | Dump SQL complet | Fichiers modifiés depuis le full du dimanche |

Précision sur la base : un dump SQL (`mariadb-dump`) est par nature **complet** à chaque exécution. Comme la base du laboratoire est petite, nous faisons un dump complet quotidien (plus simple et plus sûr qu'une différentielle de base, qui nécessiterait les journaux binaires). La logique différentielle s'applique donc surtout aux **fichiers**, où elle fait économiser de l'espace.

Rappel du compromis de la différentielle : chaque différentielle contient tout ce qui a changé depuis le dernier full, donc elle grossit au fil de la semaine, mais la restauration ne demande que **deux éléments** (le full + la dernière différentielle), ce qui est plus simple et plus robuste qu'une chaîne incrémentale.

## 3. Objectifs RPO et RTO (pédagogiques)

| Objectif | Valeur | Signification |
|----------|--------|---------------|
| RPO (Recovery Point Objective) | 24 heures | perte de données maximale acceptée : une journée (sauvegarde quotidienne) |
| RTO (Recovery Time Objective) | 2 heures | délai maximal pour remettre le service en route après une panne |

Ce sont des valeurs de laboratoire, pas des engagements de production.

## 4. Rétention

- Conservation des **4 derniers fulls hebdomadaires**
- Conservation des **différentielles de la semaine en cours**
- Au-delà, les archives sont supprimées (rotation) pour limiter l'espace.

## 5. Stockage et règle 3-2-1

Conformément à la règle 3-2-1 (trois copies, deux supports, une hors site) :
- la sauvegarde ne reste **pas sur la VM GLPI** (sinon une panne de la VM emporte la sauvegarde avec elle)
- elle est copiée **hors VM** : sur l'hôte Proxmox ou un autre emplacement dédié
- une copie peut être déportée (support externe) pour simuler le "hors site"

## 6. Sécurité des sauvegardes

- Les archives contiennent la base, donc potentiellement des données sensibles et le mot de passe SQL (dans la config) : elles **ne doivent jamais être déposées dans le dépôt GitHub public**.
- Les archives sont protégées (droits restreints) et leur intégrité est vérifiée après création.
- Une sauvegarde non testée n'est pas une sauvegarde : un test de restauration est prévu (J18 H3).

## 7. Outils prévus (pour H2)

- Base : `mariadb-dump` (ou `mysqldump`) pour le dump complet
- Fichiers : `tar` / `rsync` pour la copie complète, et une différentielle des fichiers modifiés depuis le full (option `--listed-incremental` de tar ou sélection par date)
- Vérification : contrôle de la taille et de l'intégrité de l'archive
