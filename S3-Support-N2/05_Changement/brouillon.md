# Procédure de diagnostic et dépannage DNS – Version 2

**Formation :** Administrateur d'Infrastructures Sécurisées (AIS)  
**Projet :** J19 – H3  
**Domaine :** lab.local  
**Serveur DNS :** SRV-AD – 192.168.56.10  
**Problème GLPI :** n° 1  
**Ticket associé :** n° 14  
**Changement proposé :** n° 1 – Redondance AD/DNS

## 1. Objectif

Cette procédure permet de diagnostiquer les dysfonctionnements de résolution DNS et d'identifier leurs causes possibles.

Elle est destinée aux techniciens N1 et aux administrateurs N2.

## 2. Symptômes

- Ressources accessibles par adresse IP, mais pas par nom DNS.
- Résolution de noms intermittente.
- Difficultés d'accès à certains services internes.
- Messages d'erreur liés à la résolution de noms.

## 3. Diagnostic sur le poste client

Ouvrir PowerShell et exécuter :

`ipconfig /all`

Vérifier que le poste utilise le serveur DNS interne attendu : 192.168.56.10.

Tester ensuite la résolution :

`Resolve-DnsName -Name lab.local -Server 192.168.56.10`

Résultat attendu : une réponse DNS contenant notamment l'adresse 192.168.56.10.

Si la commande échoue, relever le message d'erreur et poursuivre les investigations.

## 4. Diagnostic sur le serveur DNS

Sur SRV-AD, ouvrir PowerShell en administrateur.

Vérifier le service DNS :

`Get-Service -Name DNS`

Résultat attendu : `Running`.

Vérifier une nouvelle fois la résolution :

`Resolve-DnsName -Name lab.local -Server 192.168.56.10`

Contrôler également les journaux du serveur DNS dans l'Observateur d'événements Windows.

## 5. Causes possibles

- Service DNS arrêté ou défaillant.
- Configuration DNS incorrecte sur le poste client.
- Enregistrement DNS absent ou erroné.
- Problème de connectivité entre client et serveur.
- Surcharge ou manque de ressources sur le serveur.

Ces causes doivent être vérifiées par des tests techniques.

## 6. Actions correctives

**Niveau N1 :**
- Vérifier les paramètres réseau du poste.
- Tester la résolution DNS.
- Collecter les erreurs et les transmettre au N2 si nécessaire.

**Niveau N2 :**
- Vérifier les services et journaux DNS.
- Contrôler les zones et enregistrements.
- Examiner les performances du serveur.
- Réaliser uniquement les corrections autorisées.

Ne pas redémarrer les services critiques ni modifier la configuration du domaine sans évaluer les impacts et respecter les autorisations applicables.

## 7. Prévention et amélioration

Le changement GLPI n° 1 propose de déployer un second contrôleur de domaine avec DNS pour améliorer la disponibilité de l'infrastructure.

Cette demande reste en attente de validation.

La redondance ne remplace pas les sauvegardes et ne garantit pas, à elle seule, la résolution d'une surcharge.

## 8. Vérifications après intervention

- Tester la résolution directe.
- Tester l'accès aux ressources par leur nom.
- Vérifier le fonctionnement des services AD/DNS.
- Confirmer le résultat depuis un poste client.
- Documenter les tests et les actions dans GLPI.

## 9. Traçabilité

**Ticket n° 14 :** incident de résolution DNS.

**Problème n° 1 :** analyse des dysfonctionnements DNS. Cause racine non définitivement confirmée.

**Changement n° 1 :** proposition de redondance AD/DNS, non exécutée faute de validation.

**Version 2 pédagogique :** procédure enrichie avec diagnostic, précautions, prévention et traçabilité.
