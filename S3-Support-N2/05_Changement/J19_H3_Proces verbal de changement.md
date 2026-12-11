# J19 – H3 : Procès-verbal de changement

**Formation :** Administrateur d'Infrastructures Sécurisées (AIS)  
**Date :** 11 décembre 2026  
**Infrastructure :** Proxmox – Domaine lab.local  
**Changement GLPI :** n° 1  
**Problème associé :** n° 1  
**Ticket associé :** n° 14

## 1. Objet du changement

Le changement proposé consiste à mettre en place un deuxième contrôleur de domaine Active Directory avec le rôle DNS.

L'objectif est d'améliorer la disponibilité des services AD/DNS du domaine lab.local et de réduire la dépendance au serveur SRV-AD (192.168.56.10).

Cette proposition fait suite à des dysfonctionnements DNS étudiés dans GLPI et à une surcharge du serveur signalée par l'équipe.

## 2. État de la validation

La demande de changement a été soumise au groupe Administrateurs N2.

Au moment de la séance J19-H3, son statut est toujours **« En attente de validation »**.

Aucune autorisation d'exécution n'a été confirmée.

## 3. Décision prise

En l'absence de validation, l'équipe décide de ne pas déployer le second contrôleur de domaine.

Aucune modification de l'infrastructure AD/DNS n'est réalisée au titre de ce changement.

Une note expliquant cette décision a été préparée dans GLPI pour assurer la traçabilité.

## 4. Opérations non réalisées

- Création du serveur AD/DNS secondaire.
- Promotion en contrôleur de domaine supplémentaire.
- Configuration des postes avec un second DNS.
- Tests de réplication et de continuité de service.

Ces opérations restent conditionnées à une autorisation préalable.

## 5. Risques évités

La décision de ne pas intervenir sans approbation évite notamment les risques de mauvaise configuration réseau, de réplication Active Directory défaillante et d'interruption des services existants.

## 6. Résultat et conclusion

**Statut final de la séance : changement non exécuté – validation en attente.**

La demande de changement a été documentée dans GLPI et associée au problème DNS n° 1 ainsi qu'au ticket n° 14.

La mise en œuvre et les tests techniques devront être réalisés ultérieurement, uniquement après validation et préparation des mesures de sécurité nécessaires.
