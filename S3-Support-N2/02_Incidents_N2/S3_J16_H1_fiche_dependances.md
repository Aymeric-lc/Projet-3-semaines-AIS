# J16 H1 - Cartographie des dépendances de services

**Rédaction :** Travail de groupe (Bachelor AIS)  
**Date :** 02/12/2026  
**Semaine :** S3 - Support N2 et projet intégrateur  
**Environnement :** lab.local (Proxmox) - réseau 192.168.56.0/24  

## Objectif

Cartographier les dépendances entre les services du laboratoire (AD, DNS, HTTP, SQL, GLPI Agent) et identifier les ports applicatifs mis en jeu, afin de comprendre l'impact en cascade d'une panne pour le diagnostic N2.

## Schéma de flux

![Schéma de flux et dépendances des services](captures/j16_schema_dependances.png)

## Matrice de dépendances

| Machine / service | Dépend de | Flux (port) | Rôle du flux |
|-------------------|-----------|-------------|--------------|
| PC-CLIENT (.20) | SRV-AD | DNS 53, Kerberos 88, LDAP 389 | Résolution de noms et authentification au domaine |
| PC-CLIENT (.20) | GLPI-SRV | HTTP 80 | Accès à l'interface GLPI |
| UBUNTU-SRV (.30) | SRV-AD | DNS 53 | Résolution de noms |
| GLPI-SRV (.40) | SRV-AD | DNS 53 | Résolution de noms |
| GLPI (application) | MariaDB (local) | SQL 3306 | L'interface web interroge sa base de données |
| GLPI Agent (postes/serveurs) | GLPI-SRV | HTTP 80 | Remontée de l'inventaire vers le serveur |
| Admin | UBUNTU-SRV | SSH 22 | Administration à distance du serveur |

## Analyse

- **SRV-AD est le point central.** Toutes les machines en dépendent pour le DNS (port 53). Si le service DNS de SRV-AD tombe, la résolution de noms échoue partout : accès à GLPI par son nom, remontée des agents, authentification des postes. C'est une panne en cascade.
- **PC-CLIENT a une dépendance plus large** vers SRV-AD : étant membre du domaine, il a besoin du DNS mais aussi de l'authentification (Kerberos 88, LDAP 389), là où les serveurs Linux ne consomment que le DNS.
- **GLPI a une dépendance interne critique** : son application web ne sert rien sans sa base MariaDB (port 3306). Si MariaDB s'arrête, l'interface GLPI tombe alors que le serveur web peut sembler actif. C'est un point d'attention typique pour un diagnostic N2.
- **Le sens des flux compte** : la flèche pointe toujours vers la machine qui héberge le service, et le port est celui de ce service. L'agent GLPI pousse vers le serveur (le serveur ne va jamais chercher l'information).

## Ports applicatifs retenus

| Service | Port | Protocole |
|---------|------|-----------|
| DNS | 53 | UDP/TCP |
| Kerberos (auth domaine) | 88 | TCP/UDP |
| LDAP (annuaire) | 389 | TCP |
| HTTP (web GLPI, inventaire) | 80 | TCP |
| SQL (MariaDB) | 3306 | TCP |
| SSH (administration) | 22 | TCP |
