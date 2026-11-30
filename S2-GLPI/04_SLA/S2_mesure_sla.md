# J14 - Mesure des SLA (semaine 2)

**Auteur :** GROUPE
**Date :** 30/11/2026
**Projet :** Support N1/N2 et virtualisation - semaine 2 (GLPI)

## 1. Rappel des SLA définis (J11)

Les SLA pédagogiques définis lors de la mise en place du centre de services, par priorité. Deux objectifs par priorité : TTO (délai de prise en charge) et TTR (délai de résolution).

| Priorité | TTO (prise en charge) | TTR (résolution) |
|----------|-----------------------|------------------|
| P1 critique | [à compléter] | [à compléter] |
| P2 haute | [à compléter] | [à compléter] |
| P3 moyenne | [à compléter] | [à compléter] |
| P4 basse | [à compléter] | [à compléter] |

> À remplir avec les valeurs exactes paramétrées dans GLPI (Configuration > Niveaux de services).

## 2. Principe de la mesure

Pour chaque ticket, GLPI calcule une échéance à partir de la date d'ouverture et du délai du SLA associé à la priorité. Mesurer le SLA consiste à comparer cette échéance à la date réelle de prise en charge et de résolution :
- résolution avant l'échéance TTR : SLA respecté
- résolution après l'échéance TTR : SLA dépassé

## 3. Résultats de la simulation (J14)

| ID | Sujet | Priorité | Échéance TTR | Résolu le | SLA TTR |
|----|-------|----------|--------------|-----------|---------|
| 14 | Résolution DNS | Haute | 28/11 | 30/11 | Dépassé |
| 13 | Agent GLPI | Basse | 02/12 | 30/11 | Respecté |
| 11 | Compte désactivé | Moyenne | 29/11 | 30/11 | Dépassé |
| 12 | Site web nginx | Basse | 02/12 | 30/11 | Respecté |
| 10 | Imprimante non détectée | Moyenne | - | escaladé, en cours | Non applicable |

**Synthèse :** 2 SLA respectés / 2 dépassés sur les 4 tickets résolus. Le ticket 10 est encore en traitement au N2, son SLA n'est pas encore clôturé.

## 4. Analyse

Les deux dépassements concernent les tickets de priorité la plus élevée (haute et moyenne), dont les délais TTR étaient les plus courts (échéances des 28 et 29/11). Ces échéances sont arrivées à terme pendant le week-end, avant la reprise du traitement de la file le 30/11. Cela illustre le point clé du support : les tickets prioritaires doivent être pris en charge rapidement, car ce sont eux qui ont le moins de marge sur les délais.

## 5. Preuves

### Vue d'ensemble de la file

Avant traitement (tous les tickets en cours) :

![Liste des tickets avant traitement](../03_Tickets_N1/captures/5ticketglpi.png)

Après traitement (résolus et escaladés) :

![Liste des tickets après traitement](../03_Tickets_N1/captures/5ticketglpiapres.png)

### Statut SLA par ticket

![SLA ticket DNS](captures/Stat-DNS-bug.png)

![SLA ticket agent GLPI](captures/Stat-glpi-agent.png)

![SLA ticket compte désactivé](captures/Stat-compte-desactive.png)

![SLA ticket site web nginx](captures/Stat-nginx.png)

![SLA ticket imprimante non détectée](captures/Stat-imprimante-non-detectee.png)
