# J17 H3 - Audit GLPI, secrets et journal des actions de sécurité

**Rédaction :** ASLAM Zishan - travail de groupe (Bachelor AIS)
**Date :** 03/12/2026
**Semaine :** S3 - Support N2 et projet intégrateur
**Environnement :** lab.local (Proxmox) - GLPI-SRV 192.168.56.40

## Objectif

Auditer les profils et comptes GLPI, protéger les secrets (identifiants de la base), et tenir un journal des actions de sécurité.

---

## 1. Audit des comptes et profils GLPI

Dans Administration > Utilisateurs, nous avons passé en revue les comptes et leur état.

![Comptes GLPI avant correction](captures/j17_h3_glpi_users.png)

Constat : le compte d'installation par défaut **`glpi`** (Super-Admin, mot de passe par défaut connu) était **encore actif**. C'est la vulnérabilité la plus courante sur GLPI : un compte Super-Admin avec un mot de passe public permet à n'importe qui de prendre la main.

Les autres comptes sont légitimes :
- `Administrateur` : compte Super-Admin réel, conservé
- `Technicien` : compte métier, conservé
- `Test` : compte de test pour les démonstrations, conservé
- `glpi-system` : compte système de GLPI (inventaire natif), conservé (le désactiver casserait l'inventaire)

### Correction

Nous avons **désactivé** le compte `glpi` (plutôt que supprimé, pour garder la trace et pouvoir revenir en arrière). Le compte `Administrateur` existant assure la continuité de l'accès Super-Admin.

![Compte glpi désactivé](captures/j17_h3_glpi_user_disabled.png)

---

## 2. Protection des secrets

Le mot de passe de la base de données GLPI se trouve dans `/var/www/glpi/config/config_db.php` sur GLPI-SRV.

Constat : le fichier était en **`-rw-r--r--`** (644), donc **lisible par tous les utilisateurs** de la machine. Le mot de passe SQL était exposé.

![Permissions config_db.php avant](captures/j17_h3_glpi_base.png)

### Correction

```bash
sudo chmod 640 /var/www/glpi/config/config_db.php
```

Le fichier passe en **`-rw-r-----`** (640) : seuls le propriétaire (www-data, le serveur web) et son groupe peuvent le lire. GLPI continue de fonctionner, mais le secret n'est plus exposé aux autres utilisateurs.

![Permissions config_db.php après](captures/j17_h3_glpi_after.png)

Règle complémentaire respectée : aucun mot de passe (SQL, compte, token) ni fichier de configuration sensible n'est versionné dans le dépôt GitHub, qui est public.

---

## 3. Traçabilité

Les modifications effectuées dans GLPI (dont la désactivation du compte `glpi`) sont enregistrées dans Administration > Journaux, horodatées et attribuées à l'auteur. Côté système, les changements de permissions et de pare-feu sont visibles dans les journaux des machines.

---

## Journal des actions de sécurité (J17)

| Date | Action de sécurité | Machine | Objectif |
|------|--------------------|---------|----------|
| 02/12/2026 | GPO de verrouillage de session + politique de mot de passe (OU de test) | SRV-AD / PC-CLIENT | Limiter l'accès aux sessions inactives, renforcer les mots de passe |
| 02/12/2026 | Vérification des mises à jour (Windows à jour, Linux selon réseau) | Toutes | Réduire la surface de vulnérabilités |
| 02/12/2026 | Activation du pare-feu ufw (22/80 seulement) | UBUNTU-SRV | Fermer les ports non nécessaires |
| 02/12/2026 | Installation et activation du pare-feu ufw (22/80 seulement) | GLPI-SRV | Fermer les ports non nécessaires |
| 02/12/2026 | Audit des comptes à privilèges (admins domaine, groupe sudo) | Toutes | Principe du moindre privilège |
| 03/12/2026 | Désactivation du compte GLPI par défaut `glpi` (Super-Admin) | GLPI (appli) | Supprimer un accès par défaut connu |
| 03/12/2026 | Restriction des permissions de config_db.php (644 vers 640) | GLPI-SRV | Protéger le mot de passe de la base |

## Synthèse

L'audit GLPI a révélé le point le plus critique de la journée : un compte Super-Admin par défaut encore actif, désormais désactivé. La protection des secrets a été renforcée en restreignant l'accès au fichier contenant le mot de passe de la base. L'ensemble des actions de sécurité de la journée (GPO, pare-feu, comptes, secrets) est consigné ci-dessus, daté et traçable.
