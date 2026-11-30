# Rapport de semaine 2 - GLPI et centre de services

**Auteur :** ASLAM Zishan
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

Le détail complet des tickets (suivis, solutions, historique horodaté) est dans `03_Tickets_N1/`, avec les exports CSV.

### Mesure des SLA

Rappel des SLA définis au J11 (calendrier 24h/24, 7j/7) :

| Priorité | TTO (prise en charge) | TTR (résolution) |
|----------|-----------------------|------------------|
| P1 critique | 15 minutes | 4 heures |
| P2 haute | 30 minutes | 8 heures |
| P3 moyenne | 2 heures | 2 jours |
| P4 basse | 1 jour | 5 jours |

Résultat de la simulation :

| ID | Priorité | Échéance TTR | Résolu le | SLA TTR |
|----|----------|--------------|-----------|---------|
| 14 | Haute (P2) | 28/11 | 30/11 | Dépassé |
| 13 | Basse (P4) | 02/12 | 30/11 | Respecté |
| 11 | Moyenne (P3) | 29/11 | 30/11 | Dépassé |
| 12 | Basse (P4) | 02/12 | 30/11 | Respecté |
| 10 | Moyenne (P3) | - | escaladé, en cours | Non applicable |

**Synthèse SLA : 2 respectés / 2 dépassés** sur les 4 tickets résolus. Les deux dépassements concernent les priorités les plus élevées (haute et moyenne), dont les délais TTR étaient les plus courts et sont arrivés à terme pendant le week-end, avant la reprise du traitement le 30/11. Le détail et les preuves SLA sont dans `04_SLA/`.

## 4. Difficultés rencontrées

- Incident I-05 (site web) : plusieurs allers-retours sur la configuration nginx avant d'identifier que le bloc actif était le bloc par défaut, et qu'une ligne de configuration décommentée par erreur bloquait le redémarrage du service. La lecture de `nginx -t` a été décisive pour localiser l'erreur.
- Délais SLA courts sur les priorités hautes : la file n'ayant pas été traitée immédiatement, deux SLA ont été dépassés. Cela illustre l'importance de la prise en charge rapide des tickets prioritaires.

## 5. Ce que je retiens

- Le réflexe diagnostic (constater, vérifier à la source, corriger, valider avec l'utilisateur) fonctionne pour tous les incidents, Windows comme Linux.
- Sur les incidents, distinguer les chaines techniques évite de conclure trop vite (agent vs serveur, service actif vs bon port).
- Le centre de services ne se juge pas au volume de tickets fermés, mais à la traçabilité : suivis horodatés, solution documentée, escalade justifiée.
- L'escalade n'est pas un échec : c'est passer la main au bon moment avec un dossier complet.

## 6. Snapshots de fin de semaine 2

Un snapshot `S2-VALIDE` a été pris le 30/11/2026 sur les quatre VMs, pour figer l'état validé de fin de semaine 2 et servir de point de restauration avant la semaine 3.

| VM | ID | Snapshot |
|----|----|----------|
| GLPI-SRV | 205 | S2-VALIDE |
| PC-CLIENT | 206 | S2-VALIDE |
| SRV-AD | 207 | S2-VALIDE |
| UBUNTU-SRV | 208 | S2-VALIDE |

![Snapshot GLPI-SRV](Captures/snap1.png)

![Snapshot PC-CLIENT](Captures/snap2.png)

![Snapshot SRV-AD](Captures/snap3.png)

![Snapshot UBUNTU-SRV](Captures/snap4.png)

## 7. Livrables de la semaine

```
S2-GLPI/
├── 01_Installation_GLPI
├── 02_Exports_inventaire
├── 03_Tickets_N1         (fiches J12, J13, J14 + exports CSV + captures)
├── 04_SLA                (mesure des SLA + captures)
├── 05_Base_Connaissances (2 articles KB + preuve de publication)
└── 06_Rapport_S2         (ce rapport + captures snapshots)
```
Aucun mot de passe ni jeton ne figure dans les livrables.
