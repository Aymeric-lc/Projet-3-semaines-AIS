# J17 H2 - Checklist de durcissement

**Rédaction :** ASLAM Zishan - travail de groupe (Bachelor AIS)  
**Date :** 02/12/2026  
**Semaine :** S3 - Support N2 et projet intégrateur  
**Environnement :** lab.local (Proxmox) - SRV-AD .10, PC-CLIENT .20, UBUNTU-SRV .30, GLPI-SRV .40   

## Objectif

Auditer et renforcer le durcissement des machines sur trois axes : mises à jour, pare-feu et comptes à privilèges. Les écarts sont corrigés quand c'est possible, ou justifiés.

---

## SRV-AD (Windows Server, .10)

| Axe | Constat | État |
|-----|---------|------|
| Mises à jour | Derniers correctifs de sécurité du 22/11/2026 | Conforme |
| Pare-feu | Profils Domain, Private, Public tous activés | Conforme |
| Comptes à privilèges | Admins du domaine = `Administrateur` uniquement | Conforme |

Derniers correctifs installés :

![Mises à jour Windows](captures/j17_h2_update_win.png)

Profils de pare-feu actifs :

![Pare-feu Windows](captures/j17_h2_firewall.png)

Membres des Admins du domaine :

![Admins du domaine](captures/j17_h2_groupe.png)

---

## UBUNTU-SRV (Ubuntu, .30)

| Axe | Constat | État |
|-----|---------|------|
| Mises à jour | `apt update` échoue (résolution dépôts impossible) | Écart justifié (réseau isolé) |
| Pare-feu | `ufw` inactif au départ, activé (22/80 seulement) | Corrigé |
| Ports en écoute | 22 (SSH), 80 (HTTP) exposés ; 62354 (agent GLPI) et 53 (résolveur) en local | Conforme |
| Comptes à privilèges | Groupe sudo : `adminlab`, `technicien` | À vérifier (technicien) |

Avant correction : pare-feu inactif et ports en écoute.

![ufw inactif et ports](captures/j17_h2_ufw_before.png)

Correction appliquée :
```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
```

Après correction : pare-feu actif, seuls 22 et 80 autorisés.

![ufw actif](captures/j17_h2_ufw_after.png)

Mises à jour (écart réseau isolé) et membres du groupe sudo :

![apt échec réseau isolé](captures/j17_h2_update_linux.png)

![Groupe sudo](captures/j17_h2_grpsudo.png)

---

## GLPI-SRV (Debian, .40)

| Axe | Constat | État |
|-----|---------|------|
| Mises à jour | Dépôts Debian joignables, tous les paquets à jour | Conforme |
| Pare-feu | `ufw` non installé au départ, installé et activé (22/80) | Corrigé |
| Ports en écoute | 22 (SSH), 80 (HTTP) exposés ; MariaDB sur 127.0.0.1:3306 (local uniquement) | Conforme |
| Comptes à privilèges | Groupe sudo : `adminlab` uniquement | Conforme |

Paquets à jour :

![GLPI-SRV à jour](captures/j17_glpi_update.png)

Ports en écoute : MariaDB bien en localhost (127.0.0.1:3306), non exposée.

![Ports GLPI-SRV](captures/j17_h2_glpi_ss_port_before.png)

Correction appliquée :
```bash
sudo apt install ufw -y
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
```

Après correction : pare-feu actif, 22/80 seulement.

![ufw actif GLPI-SRV](captures/j17_h2_ufw_glpi.png)

Membres du groupe sudo :

![Groupe sudo GLPI-SRV](captures/j17_h2_sudo_grp_glpi.png)

---

## Exceptions justifiées

- **Mises à jour UBUNTU-SRV non vérifiables en ligne** : le réseau du laboratoire est isolé par conception (pas de passerelle sur l'interface Host-Only). La mise à jour reste possible ponctuellement via l'adaptateur NAT secondaire. Ce n'est pas un oubli mais un choix d'architecture.
- **Port 3306 (MariaDB) sur GLPI-SRV** : nécessaire au fonctionnement de GLPI, mais restreint à `127.0.0.1` (localhost). La base n'est donc pas exposée au réseau, c'est la configuration sécurisée attendue.
- **Port 62354 sur UBUNTU-SRV** : port local de l'agent GLPI. Non critique ; pourrait être restreint à localhost pour durcir davantage.
- **Compte `technicien` dans le groupe sudo (UBUNTU-SRV)** : à confirmer. S'il n'a pas besoin des droits d'administration, le retirer pour respecter le moindre privilège.

## Synthèse

- Windows (SRV-AD) : déjà conforme sur les 3 axes.
- Linux : les deux serveurs n'avaient pas de pare-feu actif ; `ufw` a été installé/activé en n'autorisant que les ports utiles (22, 80). Les bases de données et services internes restent en local.
- Principe du moindre privilège respecté : listes d'administrateurs courtes, un seul point à vérifier (sudo `technicien`).
- Seul écart non corrigeable : les mises à jour d'UBUNTU-SRV, justifiées par l'isolement réseau du lab.
