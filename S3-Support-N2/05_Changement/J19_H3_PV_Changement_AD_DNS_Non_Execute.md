# J19 – H3 | Procès-verbal de changement AD/DNS non exécuté

**Formation :** Administrateur d'infrastructures sécurisées (AIS)  
**Projet :** Support N1/N2 et virtualisation – J19 H3  
**Date du constat :** 11 décembre 2026  
**Environnement :** Proxmox – domaine `lab.local`  
**Serveur existant :** VM 207 `SRV-AD` – `192.168.56.10`  
**Demande de changement GLPI :** n° 1 – *J19-H2 – Mettre en place une redondance suite à une surcharge serveur*  
**Problème associé :** n° 1 – *J19 – Analyse des incidents de résolution DNS*  
**Ticket lié :** n° 14 – incident de résolution DNS  
**Statut :** **non exécuté – validation en attente**

## 1. Objet de la demande

L'équipe a proposé l'ajout d'un deuxième contrôleur de domaine Windows Server disposant du rôle DNS, afin d'améliorer la disponibilité du domaine `lab.local` et de réduire la dépendance au serveur `SRV-AD`.

Cette proposition a été formulée après le signalement de dysfonctionnements DNS et d'une **surcharge du serveur rapportée par l'équipe**. Les mesures chiffrées attestant de cette surcharge ne sont pas incluses dans les preuves examinées ici : son intensité et son éventuel lien de causalité avec le ticket n° 14 restent **à démontrer**.

Une redondance AD/DNS ne constitue ni une sauvegarde ni un mécanisme automatique de répartition de charge.

## 2. Traçabilité dans GLPI

| Objet | Référence | Situation constatée |
|---|---|---|
| Incident DNS | Ticket n° 14 | Ticket clos, lié au problème |
| Analyse des causes | Problème n° 1 | Créé au J19-H1, causes techniques encore à confirmer |
| Demande de redondance | Changement n° 1 | Créée au J19-H2, liée au problème et au ticket |
| Validation | Groupe **Administrateurs N2** | Demande transmise le **7 décembre 2026** ; statut encore « En attente de validation » lors du contrôle |
| Note de traçabilité H3 | Changement n° 1, rubrique **Notes** | Texte de non-exécution préparé et saisi ; conserver la capture après enregistrement comme preuve |
| Documentation | Article de base de connaissances n° 4 | Nouvelle procédure DNS créée le **11 décembre 2026** |

**Important :** aucune approbation par le responsable habilité ou le formateur n'est attestée dans les captures. La fenêtre initialement envisagée le 8 décembre 2026 est désormais dépassée et devra être replanifiée si le changement est autorisé.

## 3. Décision de non-exécution

L'équipe a choisi de **ne pas déployer** le deuxième contrôleur de domaine tant que l'autorisation exigée par l'exercice n'est pas obtenue.

En conséquence, dans le cadre du J19-H3 :

- aucune nouvelle VM AD/DNS n'a été créée ou promue au titre de ce changement ;
- aucun paramètre DNS de poste client n'a été modifié au titre de cette demande ;
- aucun test de réplication ou de bascule entre deux contrôleurs de domaine n'a été effectué ;
- aucun succès technique de redondance n'est revendiqué.

Cette décision respecte la précaution prévue dans la documentation du formateur : **un changement non validé est documenté comme une proposition**.

## 4. Opérations prévues, mais non effectuées

1. Examiner les preuves de surcharge (processeur, mémoire, temps de réponse DNS, journaux, période d'observation).
2. Vérifier la capacité Proxmox, la santé du domaine, la réplication existante et les sauvegardes AD adaptées.
3. Créer une VM Windows Server indépendante avec une adresse IP libre et un nom distinct.
4. La joindre au domaine `lab.local` puis installer les rôles nécessaires.
5. Promouvoir la nouvelle VM en contrôleur de domaine supplémentaire avec DNS, selon une procédure validée.
6. Contrôler la réplication AD et DNS ainsi que les résolutions sur chaque serveur.
7. Introduire progressivement le DNS secondaire sur un poste pilote.
8. Réaliser les tests de continuité autorisés, puis documenter les résultats.

Ces opérations constituent **un plan de mise en œuvre**, pas un compte rendu d'exécution.

## 5. Risques et mesures de maîtrise

| Risque | Mesure prévue |
|---|---|
| Réplication AD/DNS défaillante | Contrôles de santé et tests de réplication avant et après changement |
| Mauvais adressage ou DNS des clients | IP réservée/libre, validation sur poste pilote, retour aux DNS initiaux si besoin |
| Interruption de l'authentification ou de la résolution | Fenêtre validée, information des utilisateurs et contrôle de continuité |
| Surcharge de l'hôte Proxmox | Vérification préalable de la capacité disponible |
| Retour arrière mal maîtrisé | Procédure de rétrogradation du second DC, sans suppression brutale ni restauration de snapshot AD comme méthode habituelle |
| Confusion avec une sauvegarde | Conservation d'une vraie sauvegarde indépendante du domaine |

**Limite d'architecture :** deux contrôleurs de domaine situés sur le **même hôte Proxmox** ne protègent pas contre une panne de cet hôte.

## 6. Plan de retour arrière préparé (non testé)

- Conserver le fonctionnement du contrôleur de domaine initial `SRV-AD`.
- Si des paramètres DNS ont été modifiés sur les postes pilotes, rétablir les paramètres initiaux documentés.
- En cas d'échec après promotion d'un deuxième DC, organiser une **rétrogradation propre** selon l'état du domaine et les procédures Microsoft applicables.
- Contrôler ensuite les métadonnées AD, les enregistrements DNS et le fonctionnement du DC d'origine.

**Aucun retour arrière n'a été effectué pendant la séance**, puisque le changement n'a pas été exécuté.

## 7. Tests prévus (non exécutés)

| Test | Commande ou méthode indicative | Statut |
|---|---|---|
| Disponibilité DNS initiale | `Get-Service DNS` | Prévu |
| Résolution via DC initial | `Resolve-DnsName lab.local -Server 192.168.56.10` | Prévu |
| Santé du domaine | `dcdiag` | Prévu |
| Réplication AD | `repadmin /replsummary` | Prévu après ajout autorisé du DC |
| Résolution via second DNS | `Resolve-DnsName lab.local -Server <IP_DNS_SECONDAIRE>` | Prévu après déploiement |
| Authentification pilote | Connexion d'un utilisateur de test | Prévu |
| Continuité de service | Test d'indisponibilité contrôlé et autorisé | Prévu |
| Effet sur la surcharge | Comparaison des métriques avant/après | Prévu |

Ne pas renseigner de résultats « OK » avant l'exécution effective et la collecte de preuves.

## 8. Résultat final / clôture de séance

**Conclusion : le changement n° 1 reste à l'état de proposition, non exécuté faute de validation.**

La traçabilité GLPI est constituée et une procédure de base de connaissances DNS a été rédigée. La séance H3 peut être justifiée par sa documentation, **mais la partie pratique « exécuter un changement autorisé » n'a pas été réalisée**. Cet écart doit être signalé explicitement au formateur.

## 9. Preuves à conserver dans GitHub

Déposer uniquement des captures **non sensibles**, notamment :

- le changement n° 1 et ses associations avec le problème n° 1 et le ticket n° 14 ;
- l'écran **Validations** montrant « En attente de validation » et le groupe Administrateurs N2 ;
- la note de non-exécution **après enregistrement**, si disponible ;
- l'article KB n° 4 créé pour la procédure DNS.

Ne pas publier de secrets, mots de passe, sauvegardes AD, exports SQL ou données d'authentification.
