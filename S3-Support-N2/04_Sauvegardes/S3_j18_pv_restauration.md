# J18 H3 - Procès-verbal de restauration

**Rédaction :** Travail de groupe (Bachelor AIS)  
**Date :** 07/12/2026  
**Semaine :** S3 - Support N2 et projet intégrateur  
**Environnement :** lab.local (Proxmox) - GLPI-SRV 192.168.56.40  

## Objectif

Vérifier qu'une sauvegarde de la base GLPI est réellement exploitable, en la restaurant dans un environnement de test isolé et en validant la présence des données, sans toucher à la base de production.

## Sauvegarde testée

- Fichier : `sauvegarde-mariadb.sql` (dump produit au J18 H2)
- Taille : environ 4 Mo
- Nature : dump multi-bases (contient la base `glpi` et la base système `mysql`), avec ses propres directives `CREATE DATABASE` et `USE`.

## Environnement de test

Une base isolée `glpi_test` a été créée sur GLPI-SRV, à côté de la base de production `glpi`, pour recevoir la restauration sans aucun risque pour la prod.

```bash
sudo mariadb -e "CREATE DATABASE glpi_test;"
```

## Procédure de restauration (et difficultés rencontrées)

1. **Première tentative directe** : l'import du dump dans `glpi_test` n'a rien créé dans cette base. Cause identifiée : le dump contenant `USE \`glpi\`;`, l'import repartait automatiquement dans la base `glpi`, pas dans `glpi_test`.

2. **Extraction de la section de la base glpi** : nous avons isolé la partie correspondant à la base `glpi`, puis retiré les directives qui forcent la base, pour pouvoir importer dans `glpi_test`.
   ```bash
   sed -n '/Current Database.*glpi/,/Current Database.*mysql/p' sauvegarde-mariadb.sql > glpi_section.sql
   sed -i '/^CREATE DATABASE/d; /^USE /d' glpi_section.sql
   sudo mariadb glpi_test < glpi_section.sql
   ```

3. **Attribution des droits** : pour qu'une application accède à la base restaurée, l'utilisateur applicatif doit avoir les privilèges dessus.
   ```bash
   sudo mariadb -e "GRANT ALL PRIVILEGES ON glpi_test.* TO 'glpi'@'localhost'; FLUSH PRIVILEGES;"
   ```

## Validation des données

Comptage des données restaurées dans la base de test :

```bash
sudo mariadb glpi_test -e "SELECT COUNT(*) FROM glpi_tickets;"
sudo mariadb glpi_test -e "SELECT COUNT(*) FROM glpi_users;"
```

Résultat : **14 tickets** et **7 utilisateurs** retrouvés. Les données de la sauvegarde sont bien présentes et cohérentes.

![Validation : tickets et utilisateurs restaurés dans glpi_test](Captures/j18h3.png)

## Conclusion

La sauvegarde est **exploitable** : elle a pu être restaurée dans une base de test isolée, et les données (tickets, utilisateurs) sont intactes. Le test confirme que la stratégie de sauvegarde du J18 permet bien une reprise en cas de perte de données.

## Leçons retenues (N2)

- **Un dump multi-bases (`--all-databases`) est autonome pour un full restore** (il recrée la base tout seul via `sudo mariadb < dump.sql`), mais il est **pénible à restaurer de façon isolée** : il faut extraire la section de la base voulue. Pour faciliter des restaurations ciblées, mieux vaut faire un **dump par base** (sans `--databases`).
- **Restaurer une base ne suffit pas** : l'utilisateur applicatif doit aussi avoir les **droits** sur la base restaurée.
- **Après un test sur une base annexe, il faut remettre la configuration** de l'application sur la base de production.

## Scénario de reprise réelle (pour mémoire)

En cas de perte réelle de la base de production, la restauration est plus simple : on importe le dump tel quel, il recrée la base `glpi` et ses tables.
```bash
sudo mariadb < sauvegarde-mariadb.sql
```
Si toute la VM est perdue, on reconstruit dans l'ordre : VM (snapshot ou réinstallation), fichiers `/var/www/glpi`, puis la base, puis vérification de `config_db.php` et test d'accès.

## Nettoyage

La base de test a été supprimée après validation :
```bash
sudo mariadb -e "DROP DATABASE glpi_test;"
```
