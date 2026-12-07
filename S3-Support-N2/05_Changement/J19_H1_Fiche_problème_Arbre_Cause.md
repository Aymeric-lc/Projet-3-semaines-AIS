# J19 — H1 | Gestion des problèmes : analyse des incidents DNS

**Projet :** Support N1/N2 et virtualisation — Formation AIS  
**Date de réalisation :** 07 décembre 2026  
**Environnement :** Proxmox VE 9.3.1 — domaine `lab.local`  
**Outil de suivi :** GLPI, `http://192.168.56.40`  
**Équipe :** Travail de groupe  
**Livrable :** Fiche problème, analyse des « 5 pourquoi » et arbre des causes

> **Périmètre du document.** Ce compte rendu décrit le travail réalisé au **J19, heure 1 (H1)**. Il ne présente ni la demande de changement (H2), ni son exécution (H3). Les causes proposées sont des **hypothèses de diagnostic** ; aucune cause racine du ticket étudié n'a été démontrée.

## 1. Objectif pédagogique

Étudier un incident de résolution de noms dans GLPI, ouvrir une **fiche Problème**, y associer le ticket concerné, documenter les symptômes, les impacts et les causes possibles, puis produire une analyse structurée.

Il faut distinguer :

| Terme | Finalité | Exemple dans le laboratoire |
|---|---|---|
| **Incident** | Rétablir un service perturbé | Un utilisateur ne parvient pas à accéder à une ressource par son nom DNS. |
| **Problème** | Rechercher la cause sous-jacente d'un ou de plusieurs incidents | Étudier pourquoi les échecs de résolution DNS se produisent. |
| **Changement** | Encadrer une modification planifiée et validée | Proposer ensuite un contrôle DNS ou une correction de configuration (H2/H3). |

**Point de méthode :** le caractère *récurrent* de l'incident reste à documenter. Une seule fiche de ticket DNS est formellement identifiée et associée dans les captures du H1. Des situations DNS rencontrées durant d'autres journées ne constituent pas automatiquement des incidents de même cause.

## 2. Infrastructure concernée

| Équipement | Adresse IP | Rôle |
|---|---|---|
| `SRV-AD` — VM 207 | `192.168.56.10` | Active Directory et serveur DNS du domaine `lab.local` |
| `PC-CLIENT` — VM 206 | `192.168.56.20` | Poste client de test |
| `GLPI-SRV` — VM 205 | `192.168.56.40` | Application GLPI et suivi des incidents/problèmes |

Le réseau de laboratoire utilise le plan d'adressage `192.168.56.0/24`.

## 3. Ticket étudié : incident n° 14

| Champ | Information constatée |
|---|---|
| Numéro GLPI | **14** |
| Titre | `J14 - Resolution DNS bugue avec le nom` (libellé saisi dans GLPI) |
| Catégorie | Réseau |
| Priorité | Haute |
| État observé au J19 | Clos |
| Ouverture | 27 novembre 2026 |
| Résolution | 30 novembre 2026 |
| Validation | Solution approuvée dans GLPI |

### Symptômes rapportés dans le ticket

- L'accès à certains sites et services internes devient intermittent.
- Des connexions par **nom DNS** échouent, alors que certaines connexions par **adresse IP** restent possibles.
- L'accès aux ressources de travail des utilisateurs concernés est perturbé.

**Limite des éléments disponibles :** le ticket est clos, mais les captures consultées ne précisent pas la cause racine démontrée de cet incident. Le test d'arrêt volontaire du service DNS réalisé lors du **J16** est un exercice distinct : il ne faut pas l'attribuer automatiquement au ticket n° 14.

## 4. Manipulations réalisées dans GLPI

1. Ouvrir GLPI avec un profil administrateur.
2. Consulter **Assistance → Tickets** et identifier le ticket DNS **n° 14**.
3. Ouvrir **Assistance → Problèmes**, puis cliquer sur **Ajouter**.
4. Renseigner la nouvelle fiche :
   - **Titre :** `J19 - Analyse des incidents de résolution DNS`
   - **Description :** recherche des causes possibles d'échecs de résolution des noms dans `lab.local`, avec la mention du ticket n° 14 et « cause racine à investiguer ».
   - **Catégorie :** Réseau.
   - **Statut initial :** Nouveau.
   - **Urgence / impact / priorité :** Moyenne / Moyen / Moyenne.
5. Enregistrer la fiche, qui reçoit le **numéro de problème n° 1**.
6. **Associer réellement le ticket n° 14 au problème n° 1** dans GLPI. L'interface affiche ensuite une entrée sous **Tickets** et une liaison ; la simple mention du numéro dans la description n'aurait pas suffi.
7. Ouvrir la section **Analyse** et compléter les champs **Impacts**, **Causes** et **Symptômes**.
8. Sauvegarder les modifications.

### Résultat enregistré

| Élément | Résultat |
|---|---|
| Fiche Problème | **n° 1 créée** |
| Titre | `J19 - Analyse des incidents de résolution DNS` |
| Ticket lié | **n° 14** |
| Champs d'analyse | **Impacts, Causes et Symptômes** renseignés |
| Cause racine définitive | **Non confirmée — investigation à poursuivre** |

## 5. Analyse du problème

### 5.1 Symptômes

Les utilisateurs concernés signalent une difficulté intermittente pour accéder à certaines ressources du domaine `lab.local` par leur nom. Certaines connexions directes par adresse IP demeurent possibles. Ces observations orientent vers une difficulté de résolution DNS **sans suffire à en déterminer l'origine**.

### 5.2 Impacts

- Perturbation de l'accès à certains sites et services internes.
- Difficultés pour les utilisateurs concernés dans la réalisation de leur travail.
- Sollicitations potentielles supplémentaires du support informatique.
- Risque d'indisponibilité des applications qui nécessitent la résolution de noms.

L'étendue exacte de l'incident et le nombre d'utilisateurs affectés n'ont pas été établis.

### 5.3 Causes possibles (non démontrées)

| Hypothèse | Vérification possible | Statut |
|---|---|---|
| Service DNS arrêté ou défaillant sur `SRV-AD` | `Get-Service DNS` ; journaux Windows | Non vérifiée pour le ticket n° 14 |
| DNS client mal configuré | `ipconfig /all` | Non vérifiée pour le ticket n° 14 |
| Enregistrement A/PTR absent ou incorrect | `Resolve-DnsName` ; console DNS | Non vérifiée pour le ticket n° 14 |
| Communication client–serveur DNS perturbée | `Test-NetConnection` ; tests DNS ciblés | Non vérifiée pour le ticket n° 14 |
| Problème de redirecteur DNS (*forwarder*) | Examiner les redirecteurs si des noms externes sont affectés | Hypothèse conditionnelle |

Le terme **connectivité réseau** est préféré à « connexion Internet », car la résolution des noms internes du domaine ne dépend pas nécessairement d'Internet.

## 6. Analyse des « 5 pourquoi » — branche hypothétique

Cette méthode sert ici à approfondir **une piste possible**, celle d'un service DNS indisponible. Les réponses aux questions 2 à 5 ne sont pas des faits établis pour le ticket n° 14.

| Question | Réponse / investigation |
|---|---|
| **1. Pourquoi** l'accès par nom échoue-t-il ? | Parce que la résolution du nom ne fournit pas toujours le résultat attendu, d'après le symptôme décrit. |
| **2. Pourquoi** la résolution échouerait-elle ? | **Hypothèse :** le serveur DNS n'a pas répondu correctement. |
| **3. Pourquoi** le serveur ne répondrait-il pas ? | **Hypothèse :** son service DNS est arrêté ou défaillant. |
| **4. Pourquoi** le service se serait-il arrêté ? | **À investiguer :** événements système, erreur de service, intervention d'administration, changement récent. |
| **5. Pourquoi** l'incident n'aurait-il pas été détecté plus tôt ? | **À vérifier :** présence de supervision, alertes et procédure de réaction. |

**Conclusion de l'analyse :** aucune chaîne causale complète n'est démontrée. Il est donc prématuré de conclure que l'absence de supervision ou l'arrêt du service explique réellement le ticket n° 14.

## 7. Arbre des causes — hypothèses

Le schéma ci-dessous peut être affiché directement sur GitHub (Mermaid).

```mermaid
flowchart TD
    A["Symptôme : accès par nom DNS intermittent ou impossible"]
    A --> B["Serveur DNS"]
    A --> C["Configuration du client"]
    A --> D["Données DNS"]
    A --> E["Connectivité réseau"]
    B --> F["Service DNS arrêté ou défaillant ?"]
    C --> G["Serveur DNS incorrect sur le poste ?"]
    D --> H["Enregistrement absent ou erroné ?"]
    E --> I["Communication vers le port 53 perturbée ?"]
```

**Lecture :** chaque branche constitue une piste à vérifier ; le diagramme ne prétend pas identifier la cause racine.

## 8. Plan de vérification proposé

Ces commandes sont des **tests envisageables**, pas des manipulations toutes effectuées pendant le H1.

### Sur Windows Server `SRV-AD`

```powershell
Get-Service -Name DNS
Resolve-DnsName -Name lab.local -Server 192.168.56.10
```

### Sur un poste Windows concerné

```powershell
ipconfig /all
Resolve-DnsName -Name lab.local -Server 192.168.56.10
Test-NetConnection -ComputerName 192.168.56.10 -Port 53
```

Le test de connectivité TCP sur le port 53 ne démontre pas à lui seul que les requêtes DNS **UDP** fonctionnent. Pour un diagnostic complet, comparer également des requêtes DNS effectives et les journaux côté serveur.

Pour établir une cause racine, il faudrait corréler **l'heure du symptôme**, les journaux du serveur et les résultats côté client, puis confirmer le fonctionnement après correction.

## 9. Preuves à conserver dans le dépôt GitHub

Les captures ont été réalisées pendant le TP. À déposer dans un répertoire `preuves/` du dossier J19 H1, avec des noms explicites, par exemple :

| Preuve | Contenu attendu |
|---|---|
| `01_tickets_glpi.png` | Liste des tickets où apparaît le ticket n° 14 |
| `02_ticket_14_dns.png` | Détail et clôture du ticket n° 14 |
| `03_probleme_1_liaison.png` | Fiche Problème n° 1 et association effective du ticket n° 14 |
| `04_analyse_impacts.png` | Champ Impacts renseigné |
| `05_analyse_causes.png` | Champ Causes et analyse des « 5 pourquoi » |
| `06_analyse_symptomes.png` | Champ Symptômes renseigné, si la capture existe |

**Important :** ces noms constituent une **proposition d'organisation**. Ne pas ajouter de liens vers des captures qui ne sont pas encore déposées et ne pas annoncer une preuve non produite. Masquer les identifiants, secrets ou données personnelles éventuellement visibles.

## 10. Bilan du H1 et suites du J19

| Exigence H1 | Bilan |
|---|---|
| Identifier et analyser un ticket | Réalisé : ticket n° 14 |
| Créer une fiche Problème GLPI | Réalisé : problème n° 1 |
| Associer le ticket au problème | Réalisé |
| Décrire symptômes et impacts | Réalisé |
| Rechercher des causes possibles | Réalisé sous forme d'hypothèses |
| Présenter un arbre des causes | Inclus dans ce document |
| Démontrer une cause racine | **Non réalisé : éléments insuffisants** |
| Démontrer plusieurs incidents récurrents identiques | **Non établi à ce stade** |

**H2 — à réaliser séparément :** préparer une demande de changement soumise à validation, avec évaluation des risques, tests et retour arrière.

**H3 — à réaliser séparément :** uniquement après autorisation, effectuer le changement dans un environnement protégé, vérifier son résultat et mettre à jour la base de connaissances (KB v2).

---

### Conclusion

Le J19 H1 a permis de passer d'un **incident clos** à une **démarche structurée de gestion des problèmes** dans GLPI. La fiche problème n° 1, associée au ticket n° 14, centralise les symptômes, impacts et hypothèses de causes. L'analyse et l'arbre des causes sont documentés, tandis que la cause racine reste explicitement **à confirmer** par des investigations techniques supplémentaires.
