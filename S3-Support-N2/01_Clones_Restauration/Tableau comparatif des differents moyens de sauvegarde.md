## 1. Objectif de la fiche

Comparer les **snapshots**, **clones complets**, **clones liés** et **exports OVA**, préciser leurs avantages, leurs limites et justifier une méthode de test sûre dans notre laboratoire.

## 2. Tableau comparatif

| Critère | Snapshot (instantané) | Clone complet | Clone lié | Export OVA |
|---|---|---|---|---|
| **Principe** | Enregistre l’état de la VM à un instant donné. | Crée une VM avec copie indépendante des disques. | Crée une VM dépendant d’une image ou d’un modèle de base. | Regroupe la description OVF et les disques dans un paquet portable. |
| **Usage** | Retour arrière après un changement. | Essais isolés sur une VM autonome. | Création rapide de nombreuses copies similaires. | Transport vers un hyperviseur compatible. |
| **Indépendance** | Non : dépend de la VM et de son stockage. | Oui : disques distincts. | Non : dépend du modèle de base. | Fichier transportable ; compatibilité à vérifier après import. |
| **Espace / temps** | Économe au départ ; peut grossir. | Plus d’espace et souvent plus de temps. | Moins d’espace ; souvent plus rapide. | Potentiellement volumineux ; export/import parfois longs. |
| **Atout** | Retour arrière rapide. | Isolement et autonomie. | Économie de stockage. | Portabilité. |
| **Limite majeure** | N’est pas une sauvegarde indépendante. | Risque de nom/IP dupliqués si clone connecté sans préparation. | Dépendance de l’image de base et du stockage compatible. | Compatibilité parfois imparfaite ; n’est pas un remplacement de sauvegardes. |
| **Usage dans le J15** | H3 : snapshot du clone avant modification. | **H2 : méthode préconisée.** | À étudier si compatible, non nécessaire. | Étudié en H1, sans export requis. |

## 3. Choix justifié pour notre laboratoire

**H2 — Clone complet :** sous réserve des permissions et de l’espace disponible, créer un clone complet de **VM 208 – UBUNTU-SRV (192.168.56.30)**, initialement **isolé du réseau commun**. Un clone complet possède ses propres disques et permet de tester indépendamment de la VM source.

**H3 — Snapshot :** sur le **clone uniquement**, créer un instantané avant une modification de test réversible. Restaurer l’instantané puis vérifier le fonctionnement des services.

Cette combinaison associe **indépendance du clone** et **rapidité du retour arrière**. Elle ne remplace pas une sauvegarde indépendante.

## 4. Précautions indispensables

1. Ne pas connecter le clone au réseau partagé avec la même IP (`192.168.56.30`) ou le même nom d’hôte que sa source.
2. Vérifier l’**ID de VM**, l’**adresse MAC**, le **hostname**, et l’**adresse IP** avant toute connexion au réseau du laboratoire.
3. Laisser la carte réseau du clone déconnectée lors du premier démarrage, ou utiliser un réseau virtuel de test dédié.
4. Vérifier l’espace de stockage, les fonctionnalités disponibles et les droits Proxmox ; demander l’accord du responsable du laboratoire collectif.
5. Ne pas toucher à **SRV-AD** ni **GLPI-SRV** pour cette démonstration ; n’effectuer les modifications que sur le clone.
6. Ne pas confondre snapshot, export OVA et sauvegarde ; une sauvegarde indépendante repose sur une solution dédiée (par exemple `vzdump` ou Proxmox Backup Server).
