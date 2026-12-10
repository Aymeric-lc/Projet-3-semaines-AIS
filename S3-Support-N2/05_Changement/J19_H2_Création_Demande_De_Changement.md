
# J19 – H2 | Demande de changement : redondance Active Directory / DNS

> **Formation :** Administrateur d'infrastructures sécurisées (AIS)  
> **Projet :** Support N1/N2 et virtualisation – Semaine 3  
> **Environnement :** Proxmox VE 9.3.1 – domaine `lab.local`  
> **Document :** Livrable de la séance J19 H2  
> **Date du compte rendu :** 10 décembre 2026  
> **État du changement :** **En attente de validation – non exécuté**

---

## 1. Objectif pédagogique

Préparer et soumettre une demande de changement en respectant les étapes de gestion du changement : justification, périmètre, risques, plan de mise en œuvre, tests, retour arrière et approbation préalable.

**Sujet choisi par le groupe :** proposition d'un deuxième contrôleur de domaine Windows Server disposant du rôle DNS, après le signalement d'une surcharge de `SRV-AD`.

> **Point de rigueur :** la surcharge de `SRV-AD` a été signalée par l'équipe. Les mesures de charge et la cause exacte ne figurent pas dans les preuves reçues pour ce compte rendu. Le ticket DNS n° 14 décrit un dysfonctionnement de résolution ; il ne démontre pas à lui seul que la surcharge en est la cause.

## 2. Situation initiale et infrastructure

| Équipement ou service | Désignation | Adresse / rôle |
|---|---|---|
| Domaine Active Directory | `lab.local` | Domaine de test |
| Serveur principal | VM 207 – `SRV-AD` | `192.168.56.10` – AD DS et DNS |
| Poste client | VM 206 – `PC-CLIENT` | `192.168.56.20` |
| Hyperviseur | Proxmox VE | Héberge les machines virtuelles du laboratoire |
| Serveur proposé | `SRV-AD02` (nom provisoire) | Contrôleur de domaine et DNS supplémentaires ; IP **non définie** |

Une deuxième VM sur le **même hôte Proxmox** permet de réduire la dépendance à un seul système invité, mais ne supprime pas le point de défaillance que constitue l'hôte physique.

## 3. Traçabilité dans GLPI

| Objet GLPI | Numéro | État / constat |
|---|---|---|
| Incident DNS | Ticket **n° 14** | Incident clôturé ; difficultés d'accès par nom signalées |
| Analyse du problème | Problème **n° 1** | Analyse des incidents DNS ; cause racine non confirmée |
| Demande de changement | Changement **n° 1** | « J19-H2 – Mettre en place une redondance suite à surcharge serveur » |
| Liaison | Ticket 14 ↔ Problème 1 ↔ Changement 1 | Association constatée dans les captures GLPI |
| Validation | Groupe **Administrateurs N2** | **En attente de validation**, demande datée du 7 décembre 2026 |

**Action réalisée :** depuis **Assistance → Changements**, l'équipe a créé la fiche, établi les liaisons et soumis une demande depuis l'onglet **Validations**.

**Action non réalisée :** approbation finale et exécution de la redondance. Aucune approbation du formateur n'est attestée ici.

## 4. Fiche de changement

### 4.1 Objectif et périmètre

Étudier puis, uniquement après autorisation, mettre en place un **deuxième contrôleur de domaine avec DNS** dans `lab.local`. Le but est d'améliorer la disponibilité de l'authentification et de la résolution DNS, et d'évaluer si cette architecture contribue à limiter la surcharge observée sur `SRV-AD`.

Il ne faut pas confondre **redondance** et **répartition automatique de charge** : des clients configurés avec plusieurs serveurs DNS ne répartissent pas forcément les requêtes à parts égales. Une mesure avant/après reste indispensable.

### 4.2 Éléments concernés

- VM 207 `SRV-AD` (contrôleur de domaine et DNS existants).
- Nouvelle VM Windows Server `SRV-AD02` (nom et IP à réserver).
- Zone DNS `lab.local`, réplication Active Directory et éventuelles zones DNS intégrées.
- Paramètres DNS des clients de test et ressources Proxmox.

### 4.3 Risques et impacts

| Risque ou impact | Conséquence possible | Mesure préventive |
|---|---|---|
| Erreur d'adresse IP ou de DNS | Résolution ou intégration au domaine défaillante | Réserver une IP libre et vérifier la configuration |
| Réplication AD/DNS incorrecte | Informations incohérentes, authentification perturbée | Contrôler la santé AD avant et après promotion |
| Défaut de capacité Proxmox | Surcharge accrue de l'hyperviseur | Vérifier CPU, mémoire, stockage et charge de l'hôte |
| Mauvaise modification des DNS clients | Panne de résolution côté poste | Modifier d'abord un poste pilote, conserver l'état initial |
| Intervention sur un service critique | Risque de perturbation temporaire | Fenêtre approuvée, sauvegarde et retour arrière préparés |
| Ressources matérielles et énergie | Coût supplémentaire en production | Chiffrer avant généralisation ; dans le lab, VM supplémentaire |

### 4.4 Pré-requis

1. Obtenir **l'accord explicite du formateur / responsable habilité** et une fenêtre d'intervention actualisée.
2. Collecter les mesures de surcharge (processeur, mémoire, disque, événements, temps de réponse DNS).
3. Vérifier la santé de `SRV-AD` et du domaine, ainsi que l'état des sauvegardes **System State / Active Directory**.
4. Confirmer les ressources Proxmox et réserver un nom et une IP distincts pour le serveur secondaire.
5. Définir les critères de réussite, les rôles de l'équipe et le responsable du retour arrière.

### 4.5 Plan de mise en œuvre *proposé, non exécuté*

1. Créer une VM Windows Server indépendante sur Proxmox.
2. Configurer le réseau et une adresse IP libre, puis vérifier sa connectivité vers `SRV-AD`.
3. Joindre la nouvelle machine au domaine `lab.local`.
4. Installer **AD DS** et **DNS**, puis promouvoir la VM comme **contrôleur de domaine supplémentaire** du domaine existant.
5. Contrôler la réplication Active Directory et, si applicable, la réplication des zones DNS intégrées à AD.
6. Configurer progressivement **PC-CLIENT** avec les deux résolveurs DNS, après validation du plan.
7. Mesurer les résultats et réaliser un test de continuité de service **autorisé et contrôlé**.

### 4.6 Tests de validation prévus

| Test | Outil / méthode | Résultat recherché |
|---|---|---|
| Santé du domaine | `dcdiag` | Pas d'anomalie bloquante |
| Réplication | `repadmin /replsummary` | Réplication sans erreur |
| Résolution via serveur principal | `Resolve-DnsName lab.local -Server 192.168.56.10` | Réponse DNS correcte |
| Résolution via serveur secondaire | `Resolve-DnsName lab.local -Server <IP_DNS_SECONDAIRE>` | Réponse DNS correcte |
| Authentification | Connexion d'un compte de test | Session ouverte avec succès |
| Continuité | Test de défaillance convenu avec l'équipe | Services conservés ou repris selon les critères définis |
| Charge | Mesures comparées avant/après | Effet mesuré ; pas d'amélioration supposée sans données |

Ces commandes et tests sont **prévus** : le document ne prétend pas qu'ils ont été exécutés au H2.

### 4.7 Plan de retour arrière

1. Si les tests échouent, **ne pas généraliser** les paramètres DNS du nouveau serveur.
2. Rétablir les paramètres DNS initiaux du ou des postes pilotes.
3. Vérifier la disponibilité et l'intégrité de `SRV-AD` ainsi que l'authentification et la résolution DNS.
4. Si nécessaire, **rétrograder proprement** le contrôleur de domaine secondaire selon la procédure AD DS, contrôler l'annuaire et les enregistrements DNS, puis seulement supprimer sa VM.
5. Conserver les journaux de diagnostic et consigner la décision dans GLPI.

> Un snapshot Proxmox ou une simple suppression de VM ne constitue **pas** à lui seul un plan de retour arrière sûr pour un contrôleur de domaine Active Directory.

### 4.8 Date, fenêtre et autorisation

- **Fenêtre initialement envisagée :** 8 décembre 2026 en début de soirée.
- **Situation au 10 décembre 2026 :** cette date est passée ; **nouvelle fenêtre à fixer**.
- **Validation GLPI :** demande adressée au groupe **Administrateurs N2** le **7 décembre 2026**.
- **Statut observé :** **En attente de validation**.
- **Validation du formateur :** non attestée dans les éléments disponibles ; indispensable avant exécution suivant les consignes du J19.

## 5. Démarche GLPI réellement effectuée

1. Ouverture de **Assistance → Changements → Ajouter**.
2. Création du changement **n° 1**, avec le contexte, la redondance proposée, les risques, les impacts, la procédure et le plan de retour arrière.
3. Vérification du lien avec le **ticket n° 14**.
4. Association du **problème DNS n° 1** depuis l'onglet **Problèmes**.
5. Consultation de l'onglet **Validations** : état initial « Non soumis à validation ».
6. Ouverture du formulaire de validation et soumission d'une demande au groupe **Administrateurs N2**.
7. Vérification du nouvel état global **« En attente de validation »**.

## 6. Preuves à joindre sur GitHub

Ajouter les captures **après anonymisation si nécessaire** dans `J19/H2/preuves/` :

| Capture recommandée | Ce qu'elle démontre |
|---|---|
| `01_changement_cree.png` | Changement n° 1, titre et description |
| `02_lien_probleme.png` | Liaison entre changement n° 1 et problème n° 1 |
| `03_liaisons_probleme.png` | Ticket n° 14 et changement n° 1 associés au problème |
| `04_validation_attente.png` | Demande soumise au groupe Administrateurs N2, état « En attente de validation » |
| `05_mesures_surcharge.png` *(si disponible)* | Mesures CPU/RAM/DNS étayant la surcharge signalée |

**Ne pas déposer** de mots de passe, de secrets de configuration AD/DNS ou d'archives sensibles dans le dépôt GitHub.

## 7. Conclusion et état de fin de H2

La fiche de changement **n° 1** a été créée dans GLPI, liée au problème **n° 1** et au ticket **n° 14**. La demande d'approbation a été transmise au groupe **Administrateurs N2** ; son statut est **« En attente de validation »**.

Le livrable demandé au **J19 H2 – Fiche de changement soumise à validation** est donc constitué. **Le changement technique n'est pas encore autorisé ni exécuté.** Le J19 H3 devra respecter la décision du valideur et l'accord du formateur ; en leur absence, il sera documenté comme une proposition non déployée.
