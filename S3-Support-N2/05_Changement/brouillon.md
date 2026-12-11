# J19 – H3 | Base de connaissances – Diagnostic et dépannage DNS (v2 pédagogique)

**Formation :** AIS – Projet Support N1/N2 et virtualisation  
**Date :** 11 décembre 2026  
**Article créé dans GLPI :** n° **4** – *J19_Diagnostique et dépannage DNS_Procédure*  
**Domaine :** `lab.local`  
**Serveur DNS étudié :** `SRV-AD` – `192.168.56.10`  
**Poste client du laboratoire :** `PC-CLIENT` – `192.168.56.20`  
**Références :** ticket DNS n° 14, problème n° 1, changement n° 1.



## 1. Objectif

Aider un technicien de support N1 ou un administrateur N2 à diagnostiquer une impossibilité d'accéder à une ressource par **nom DNS**, à vérifier la résolution et à transmettre des éléments précis avant une intervention sur le serveur.

## 2. Symptômes à reconnaître

- Un site ou un partage est parfois accessible par son IP mais pas par son nom.
- La résolution de certains noms est intermittente.
- L'utilisateur signale des erreurs de recherche de nom ou d'accès aux ressources internes.
- Le comportement peut toucher un poste ou plusieurs ; **le périmètre doit être vérifié**.

**Attention :** un symptôme ressemblant à une panne DNS ne prouve pas automatiquement que le service DNS est arrêté. Les causes possibles incluent les paramètres du client, le réseau, les enregistrements et les performances du serveur.

## 3. Diagnostic de premier niveau (poste Windows)

### 3.1 Contrôler la configuration réseau

Ouvrir PowerShell :

```powershell
ipconfig /all
```

Noter l'adresse IPv4, le masque, les DNS configurés et le domaine de recherche. Dans le laboratoire, le DNS interne connu est `192.168.56.10`.

### 3.2 Interroger explicitement le DNS interne

```powershell
Resolve-DnsName -Name lab.local -Server 192.168.56.10
```

Pour notre domaine, une réponse de type A vers `192.168.56.10` a déjà été observée lors des contrôles précédents. Pour un autre nom, le résultat attendu dépend de l'enregistrement réellement présent dans la zone.

### 3.3 Comparer avec la résolution utilisée par défaut

```powershell
Resolve-DnsName -Name lab.local
```

Si la requête explicite fonctionne et pas la requête par défaut, examiner les paramètres DNS réellement utilisés par le poste. Si les deux échouent, poursuivre le diagnostic réseau et côté serveur.

### 3.4 Vérifier l'accès au port DNS (TCP)

```powershell
Test-NetConnection 192.168.56.10 -Port 53
```

Un échec indique un problème possible sur le chemin TCP ou le service, mais **un succès TCP ne garantit pas à lui seul que les requêtes UDP 53 fonctionnent**. Il faut toujours compléter avec une véritable requête DNS.

## 4. Diagnostic N2 sur SRV-AD

Sur le serveur Windows, dans PowerShell avec les droits nécessaires :

```powershell
Get-Service -Name DNS
```

Le statut `Running` signifie que le service est démarré ; `Stopped` indique qu'il est arrêté. Le test doit ensuite être confirmé par une requête DNS :

```powershell
Resolve-DnsName -Name lab.local -Server 192.168.56.10
```

Selon les droits, inspecter les journaux liés au service DNS et les événements système. Contrôler la zone `lab.local`, les enregistrements A/PTR utiles, les erreurs réseau et la charge CPU/mémoire si une surcharge est suspectée.

**Précaution :** ne pas redémarrer les services AD/DNS ni modifier les zones, les redirecteurs ou les paramètres du domaine sans analyse des impacts et autorisation appropriée.

## 5. Arbre des hypothèses

```mermaid
flowchart TD
  A[Accès par nom DNS impossible ou intermittent]
  A --> B[Service DNS]
  A --> C[Configuration du client]
  A --> D[Zone et enregistrements]
  A --> E[Connectivité réseau]
  A --> F[Performance serveur]
  B --> B1[Service arrêté ou défaillant]
  C --> C1[Mauvais DNS configuré]
  D --> D1[Enregistrement absent ou erroné]
  E --> E1[Flux DNS perturbé]
  F --> F1[Charge CPU mémoire ou latence à mesurer]
```

Ces branches sont des **hypothèses**. 

## 6. Démarche « 5 pourquoi » – exemple de piste, pas conclusion

1. **Pourquoi** le service n'est-il pas accessible par nom ? La résolution échoue sur certains essais.
2. **Pourquoi** la résolution échoue-t-elle ? Un serveur DNS pourrait être indisponible ou répondre trop lentement.
3. **Pourquoi** serait-il indisponible ? Son service pourrait être arrêté, son réseau perturbé ou ses ressources insuffisantes.
4. **Pourquoi** le défaut apparaîtrait-il ? Il faut examiner les journaux, la configuration, les changements et les mesures de performance.
5. **Pourquoi** aurait-il été détecté tardivement ? Vérifier l'existence de contrôles, d'alertes et de procédures d'escalade.

Cette analyse guide les tests ; elle ne remplace pas leur réalisation.

## 7. Actions et escalade

| Niveau | Actions autorisées dans la procédure |
|---|---|
| N1 | Recueillir le symptôme, identifier les utilisateurs touchés, relever `ipconfig /all`, effectuer les tests DNS, joindre résultats et horaires au ticket |
| N2 | Vérifier le service DNS, les zones et enregistrements, les événements, les performances, la connectivité et les changements récents ; préparer les corrections sous contrôle |

Pour toute modification critique, ouvrir ou référencer une demande de changement et obtenir les validations requises.

## 8. Prévention et changement proposé

La **demande de changement GLPI n° 1** envisage l'installation d'un **second contrôleur de domaine avec DNS** pour le domaine `lab.local`. Elle vise à améliorer la disponibilité et à réduire la dépendance à un seul serveur. Elle reste **en attente de validation**, et n'a pas été mise en œuvre dans le J19-H3.

Un second DC n'est pas une sauvegarde. La redondance ne supprime pas automatiquement une surcharge ni ne protège contre la défaillance d'un hôte Proxmox unique. Une étude de capacité et des sauvegardes adaptées restent nécessaires.

## 9. Validation après intervention future

Si une correction est autorisée et réalisée, recueillir les preuves suivantes :

- statut du service DNS après intervention ;
- résolution des noms attendus depuis le serveur et un poste client ;
- accès réel à la ressource utilisateur ;
- événements et heures avant/après ;
- confirmation utilisateur et mise à jour du ticket GLPI ;
- pour une redondance autorisée, santé de la réplication et résolution sur chacun des DNS.

Aucun résultat non exécuté ne doit être indiqué comme « réussi ».

## 10. Traçabilité et limites

- **Ticket n° 14 :** symptôme de résolution DNS signalé, incident clos.
- **Problème n° 1 :** symptômes, impacts, causes possibles et analyse consignés ; cause racine non définitivement établie.
- **Changement n° 1 :** redondance AD/DNS proposée et soumise au groupe Administrateurs N2 ; validation toujours en attente pendant le H3.
- **Article n° 4 :** nouvelle procédure DNS créée et visible dans la base de connaissances GLPI le 11 décembre 2026.

**Nota éditorial :** le titre affiché dans GLPI emploie « Diagnostique ». Pour une future correction orthographique, préférer « Diagnostic et dépannage DNS – Procédure v2 ».

## 11. Preuves à déposer

- capture de l'article GLPI n° 4 et de son titre ;
- capture des sections de diagnostic et de prévention si souhaité ;
- capture de la validation du changement n° 1 montrant le statut en attente ;
- références du ticket et du problème.

Ne jamais intégrer de secrets ou de données personnelles à un dépôt GitHub public.
