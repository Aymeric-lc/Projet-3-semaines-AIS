# J16 H2 - Incident N2 : résolution DNS côté serveur

**Rédaction :** ASLAM Zishan - travail de groupe (Bachelor AIS)
**Date :** 02/12/2026
**Semaine :** S3 - Support N2 et projet intégrateur
**Environnement :** lab.local (Proxmox) - SRV-AD 192.168.56.10, PC-CLIENT 192.168.56.20, GLPI 192.168.56.40

## Contexte (role-play N1 / N2)

Un collègue jouant le N1 a provoqué une panne sans nous en indiquer la cause. Le symptôme remonté : un utilisateur n'arrive plus à accéder à une page web par son nom habituel. Le N1 n'ayant pas identifié la cause, le ticket a été escaladé au N2 (notre rôle), chargé de trouver la cause racine par une démarche d'isolation reproductible.

## Symptôme

Depuis PC-CLIENT, la résolution de nom échoue :

```powershell
nslookup glpi.lab.local
```
Résultat : `DNS request timed out`, `Serveur : UnKnown`, `Address: 192.168.56.10`. La requête part bien vers le serveur DNS (.10) mais reste sans réponse.

![Symptôme : nslookup en timeout](captures/j16_h2_nslookup_timeout.png)

## Démarche de diagnostic N2 (isolation)

Nous avons isolé la cause en écartant les pistes une par une, dans l'ordre.

### 1. L'enregistrement

Le message est `DNS request timed out`, et non `Non-existent domain`. Ce n'est donc pas un enregistrement manquant : le serveur ne répond pas du tout. Le problème est global (tous les noms), pas lié à une entrée précise.

### 2. La route et la disponibilité du serveur

```powershell
ping 192.168.56.10
```
Le serveur répond, 0% de perte. Le serveur est allumé et joignable, le réseau fonctionne. **La route est écartée.**

![Ping du serveur DNS](captures/j16_h2_ping_serveur.png)

### 3. La configuration du client

`ipconfig /all` (et l'adresse remontée par nslookup) confirme que le client interroge bien le serveur DNS attendu, `192.168.56.10`. **Le client est écarté.**

### 4. Le service DNS sur le serveur

Sur SRV-AD, le Gestionnaire DNS s'ouvre mais n'affiche aucun serveur (la console ne parvient pas à se connecter au service), premier indice. Confirmation en PowerShell :

```powershell
Get-Service DNS
```
Résultat : `Status: Stopped`.

## Cause racine

Le service **DNS Server (Serveur DNS) était arrêté sur SRV-AD**. Le serveur était joignable (ping OK) mais ne répondait à aucune requête DNS, d'où les timeouts côté clients et l'impossibilité d'accéder aux pages web par leur nom.

## Remédiation

Sur SRV-AD :
```powershell
Start-Service DNS
Get-Service DNS
```
Le service repasse en `Status: Running`.

![Service DNS : Stopped puis Running](captures/j16_h2_service_stopped_running.png)

## Validation

Depuis PC-CLIENT :
```powershell
nslookup glpi.lab.local
```
Résultat : le serveur répond (`Serveur : SRV-AD.lab.local`), et `glpi.lab.local` résout vers `192.168.56.40`. L'accès aux pages web par leur nom est rétabli.

![Validation : nslookup qui résout](captures/j16_h2_nslookup_ok.png)

## Diagnostic reproductible (synthèse)

| Étape | Test | Résultat | Conclusion |
|-------|------|----------|------------|
| Enregistrement | message nslookup | timeout (pas "non-existent") | ce n'est pas un enregistrement manquant |
| Route / serveur | ping 192.168.56.10 | répond | réseau et serveur joignables |
| Client | ipconfig /all | DNS = .10 | config client correcte |
| Service | Get-Service DNS (sur SRV-AD) | Stopped | **cause racine** |

La règle N2 retenue : face à un timeout DNS (et non un "non-existent domain"), on remonte du client vers le serveur en écartant la route puis la config, pour arriver à l'état du service côté serveur. Un serveur qui "pingue" n'est pas un serveur dont le service répond.
