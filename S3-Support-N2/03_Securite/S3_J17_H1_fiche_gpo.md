# J17 H1 - Sécurisation : GPO de verrouillage de session et mot de passe

**Rédaction :** ASLAM Zishan - travail de groupe (Bachelor AIS)
**Date :** 02/12/2026
**Semaine :** S3 - Support N2 et projet intégrateur
**Environnement :** lab.local (Proxmox) - SRV-AD 192.168.56.10, PC-CLIENT 192.168.56.20

## Objectif

Mettre en place, via des stratégies de groupe (GPO), un verrouillage de session automatique et des paramètres de mot de passe appropriés, en les testant sur une OU dédiée pour ne pas impacter tout le domaine.

## Précaution appliquée

Conformément aux bonnes pratiques, nous n'avons pas touché à la politique par défaut du domaine. Nous avons créé une OU de test dédiée, `testgpo`, et y avons placé un compte de test (Minjhtest) ainsi que l'ordinateur PC-CLIENT. Les GPO sont liées uniquement à cette OU.

## 1. Création des GPO

Deux GPO ont été créées et liées à l'OU `testgpo` :
- `gpo-verrouillage-session` : verrouillage automatique de la session
- `gpo-parametrage-mdp` : paramètres de mot de passe et de verrouillage de compte

![GPO liées à l'OU testgpo](captures/j17_h1_gpo.png)

## 2. Paramètres - verrouillage de session

Configuration ordinateur > Paramètres de sécurité > Options de sécurité :
- **Ouverture de session interactive : limite d'inactivité de l'ordinateur** = 20 secondes (valeur courte volontairement, pour démontrer le verrouillage immédiatement ; en production on mettrait 300 à 600 secondes).

![Limite d'inactivité de session](captures/j17_h1_gpo_session_limite.png)

## 3. Paramètres - mot de passe et verrouillage de compte

Configuration ordinateur > Paramètres de sécurité > Stratégies de comptes :
- **Longueur minimale du mot de passe** = 8 caractères
- **Le mot de passe doit respecter des exigences de complexité** = Activé
- **Seuil de verrouillage du compte** = 5 tentatives non valides

![Paramètres de mot de passe](captures/j17_h1_gpo_mdp.png)

![Seuil de verrouillage du compte](captures/j17_h1_gpo_verouillage_session.png)

## 4. Portée et filtrage de sécurité

Les deux GPO sont en Configuration ordinateur : leurs paramètres s'appliquent aux ordinateurs de l'OU, pas aux utilisateurs. Pour que PC-CLIENT puisse les appliquer, le filtrage de sécurité doit inclure l'ordinateur. Nous avons donc placé PC-CLIENT$ (le compte ordinateur) dans le filtrage de sécurité.

![Filtrage de sécurité sur PC-CLIENT$](captures/j17_h1_gpo_computer.png)

## 5. Preuve d'application (gpresult)

Après avoir déplacé PC-CLIENT dans l'OU, corrigé le filtrage et redémarré le poste, nous vérifions l'application en PowerShell administrateur sur PC-CLIENT :

```powershell
gpupdate /force
gpresult /r /scope computer
```

La section Configuration ordinateur liste les GPO appliquées : `gpo-parametrage-mdp`, `gpo-verrouillage-session` et la Default Domain Policy.

![Rapport gpresult, section ordinateur](captures/j17_h1_gpresult_ordi.png)

## 6. Points de compréhension (écarts et nuances)

- **Portée ordinateur vs utilisateur** : une GPO en Configuration ordinateur s'applique aux ordinateurs de l'OU ; une GPO en Configuration utilisateur s'applique aux utilisateurs. Nos paramètres étant en Configuration ordinateur, c'est l'ordinateur PC-CLIENT qui devait être dans l'OU et dans le filtrage, pas seulement l'utilisateur.
- **Déplacement d'ordinateur** : après avoir déplacé un ordinateur dans une nouvelle OU, un redémarrage est nécessaire pour qu'il récupère les GPO de sa nouvelle OU (le contexte ordinateur est évalué au démarrage).
- **Mot de passe par utilisateur du domaine** : une politique de mot de passe dans une GPO liée à une OU ne s'applique qu'aux comptes locaux des machines, pas aux comptes du domaine. Pour imposer une politique de mot de passe à un utilisateur du domaine précis, il faut une stratégie de mot de passe affinée (PSO), configurée dans le Centre d'administration Active Directory, et non une GPO.
