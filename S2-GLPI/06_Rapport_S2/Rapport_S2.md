# Rapport de semaine 2 - GLPI et centre de services

**Auteur :** GROUPE
**Date :** 30/11/2026
**Projet :** Support N1/N2 et virtualisation (21 jours)
**Environnement :** lab.local (Proxmox) - SRV-AD 192.168.56.10, PC-CLIENT 192.168.56.20, Ubuntu 192.168.56.30, GLPI 192.168.56.40

## 1. Contexte

La semaine 2 est consacrée à la mise en place d'un centre de services avec GLPI et au traitement d'incidents de support N1/N2. J'ai construit la structure du centre de services (J11), traité des incidents ciblés Windows/AD et Linux (J12, J13), capitalisé en base de connaissances, puis participé à la simulation de helpdesk en conditions réelles (J14).

## 2. Déroulé par journée

### J09 - Installation de GLPI
GLPI déployé et accessible sur le serveur (192.168.56.40). Jeu de données de démonstration en place. (Réalisé par un membre du groupe.)

### J11 - Centre de services et qualification N1
Création des catégories ITIL, des groupes N1/N2, de la matrice impact/urgence/priorité et des SLA pédagogiques P1 à P4. Ouverture de tickets tests qualifiés.

### J12 - Incidents Windows et AD
Trois incidents traités en avant/après, sans mot de passe dans les tickets :
- I-01 : résolution de nom glpi.lab.local (enregistrement DNS A manquant, créé)
- I-02 : compte désactivé dans l'AD (réactivation)
- I-03 : accès refusé à un partage (compte non membre du groupe ayant les droits, ajout au groupe)

### J13 - Incidents Linux et GLPI Agent
- I-04 : agent GLPI arrêté, plus de remontée d'inventaire (redémarrage + remontée forcée)
- I-05 : site web Ubuntu injoignable, nginx à l'écoute sur un mauvais port (rétablissement du port 80)
- Deux articles de base de connaissances rédigés et publiés dans GLPI, avec critères d'escalade N2.

### J14 - Simulation de helpdesk
Traitement d'une file de 5 demandes variées de bout en bout : qualification, priorisation, affectation, résolution ou escalade, puis mesure des SLA.

## 3. Bilan de la simulation (J14)

### Tableau qualité du support

| Indicateur | Valeur |
|-----------|--------|
| Tickets reçus | 5 |
| Tickets résolus au N1 | 3 |
| Tickets escaladés au N2 | 2 |
| Tickets résolus au total (N1 + N2) | 4 |
| Tickets encore en cours | 1 (escaladé, en traitement N2) |

### Détail des tickets

| ID | Sujet | Priorité | Traitement | Statut |
|----|-------|----------|-----------|--------|
| 14 | Résolution DNS | Haute | Résolu N1 | Résolu |
| 13 | Agent GLPI à l'arrêt | Basse | Résolu N1 | Résolu |
| 11 | Compte utilisateur désactivé | Moyenne | Résolu N1 | Résolu |
| 12 | Site web nginx inaccessible | Basse | Escaladé N2 puis résolu | Résolu |
| 10 | Imprimante non détectée | Moyenne | Escaladé N2 | En cours |

### Mesure des SLA

Comparaison entre l'échéance TTR (délai de résolution défini par le SLA) et la date réelle de résolution.

| ID | Priorité | Échéance TTR | Résolu le | SLA TTR |
|----|----------|--------------|-----------|---------|
| 14 | Haute | 28/11 | 30/11 | Dépassé |
| 13 | Basse | 02/12 | 30/11 | Respecté |
| 11 | Moyenne | 29/11 | 30/11 | Dépassé |
| 12 | Basse | 02/12 | 30/11 | Respecté |
| 10 | Moyenne | - | escaladé, en cours | Non applicable |

**Synthèse SLA :** 2 respectés / 2 dépassés sur les 4 tickets résolus.

Les deux dépassements concernent les tickets de priorité haute et moyenne, dont les délais TTR étaient plus courts (échéances des 28 et 29/11) et sont arrivés à terme pendant le week-end, avant la reprise du traitement le 30/11.

## 4. Difficultés rencontrées

- Incident I-05 (site web) : plusieurs allers-retours sur la configuration nginx avant d'identifier que le bloc actif était le bloc par défaut, et qu'une ligne de configuration décommentée par erreur bloquait le redémarrage du service. La lecture de `nginx -t` a été décisive pour localiser l'erreur.
- Délais SLA courts sur les priorités hautes : la file n'ayant pas été traitée immédiatement, deux SLA ont été dépassés. Cela illustre l'importance de la prise en charge rapide des tickets prioritaires.

## 5. Ce que je retiens

- Le réflexe diagnostic (constater, vérifier à la source, corriger, valider avec l'utilisateur) fonctionne pour tous les incidents, Windows comme Linux.
- Sur les incidents, distinguer les chaines techniques évite de conclure trop vite (agent vs serveur, service actif vs bon port).
- Le centre de services ne se juge pas au volume de tickets fermés, mais à la traçabilité : suivis horodatés, solution documentée, escalade justifiée.
- L'escalade n'est pas un échec : c'est passer la main au bon moment avec un dossier complet.

## 6. Livrables de la semaine

```
S2-GLPI/
├── 01_Installation_GLPI
├── 02_Exports_inventaire
├── 03_Tickets_N1        (fiches J12, J13, J14 + captures)
├── 04_SLA               (mesure des SLA, export tickets)
├── 05_Base_Connaissances (2 articles KB + preuve de publication)
└── 06_Rapport_S2        (ce rapport)
```
Aucun mot de passe ni jeton ne figure dans les livrables.
