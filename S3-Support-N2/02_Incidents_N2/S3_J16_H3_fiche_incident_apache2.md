
# Projet AIS - J16 / H3 - Incident Apache2 et restauration de GLPI

**Date :** 2 décembre 2026  
**Infrastructure :** Proxmox VE 9.3.1 ; VM 205 `GLPI-SRV` (192.168.56.40) ; VM 206 `PC-CLIENT`.  
**Statut :** exercice technique réalisé. **Ticket GLPI escaladé N2 : non créé (étape passée volontairement).**

## Objectif officiel

Simuler une panne SQL/Apache GLPI, lire les journaux, identifier la cause et rétablir le service. Livrables attendus : ticket N2 escaladé et preuves avant/après. Référence : *Documentation Trois Semaines.pdf*, J16, H3.

## Situation et résultat

Avant la panne, les services `apache2` et `mariadb` étaient actifs. Le snapshot Proxmox `J16_H3_AvantPanne` a été créé le 02/12/2026 à **15:13:44** (mémoire incluse). Un arrêt volontaire d'Apache2 a rendu GLPI inaccessible depuis PC-CLIENT ; le navigateur affichait **ERR_CONNECTION_REFUSED**. Les commandes de diagnostic ont montré l'absence d'écoute du port TCP 80, tandis que MariaDB restait en écoute localement.

**Cause racine du scénario :** arrêt volontaire du service `apache2`.  
**Correction :** `sudo systemctl start apache2`.  
**Validation :** Apache2 de nouveau `active (running)` et tableau de bord GLPI affiché depuis Windows.

## Journal chronologique

| Étape | Action / commande | Résultat observé |
|---|---|---|
| État initial | `systemctl status apache2` et `systemctl status mariadb` | Services actifs |
| 15:13:44 | Création du snapshot `J16_H3_AvantPanne` | Point de retour disponible |
| 15:15:24 | `sudo systemctl stop apache2` | Journal : arrêt réussi |
| Pendant la panne | Navigateur `http://192.168.56.40` | ERR_CONNECTION_REFUSED |
| Diagnostic | `sudo curl -I http://192.168.56.40` ; `ss -lntp` | HTTP TCP 80 inaccessible, absence d'écoute Apache |
| 15:27:09 | `sudo systemctl start apache2` | Journal : démarrage réussi |
| Contrôle final | `systemctl status apache2` + navigateur | Apache actif et GLPI accessible |

**Durée entre les événements d'arrêt et de reprise :** 11 min 45 s. Ce calcul ne constitue pas un SLA mesuré.

## Analyse des journaux

```text
02 déc. 15:15:24  Stopping apache2.service
02 déc. 15:15:24  apache2.service: Deactivated successfully.
02 déc. 15:15:24  Stopped apache2.service
02 déc. 15:27:09  Starting apache2.service
02 déc. 15:27:09  Started apache2.service
```

La combinaison des journaux, des tests de port TCP et de l'erreur navigateur permet de localiser le composant défaillant sans attribuer à tort l'incident à MariaDB.

## Dossier de preuves

**P1 - Snapshot de sécurité :**

![Snapshot Proxmox](preuves/02_snapshot.png)

**P2 - Arrêt volontaire d'Apache2 :**

![Commande stop](preuves/03_stop_apache.png)

**P3 - Panne visible sur PC-CLIENT :**

![Erreur navigateur](preuves/04_erreur_glpi.png)

**P4 - Journaux d'arrêt et de reprise :**

![Journaux Apache](preuves/05_journal_arret_reprise.png)

**P5 - Apache2 redémarré :**

![Service Apache](preuves/06_start_apache.png)

**P6 - GLPI de nouveau accessible :**

![Interface GLPI](preuves/07_glpi_retabli.png)

## Validation / limites

- **Réalisé :** snapshot, simulation, symptôme navigateur, diagnostic Apache2, lecture des logs, redémarrage et validation de GLPI.
- **Non réalisé :** création et escalade d'un ticket GLPI au groupe N2. Le document ne prétend pas que cette preuve existe.
- **Sécurité :** le snapshot constitue un point de retour ; il ne remplace pas une sauvegarde cohérente de MariaDB. Aucun rollback n'a été nécessaire.

**Conclusion :** exercice technique H3 réussi, avec traçabilité des commandes et preuves avant/après, sous réserve du ticket N2 manquant.
