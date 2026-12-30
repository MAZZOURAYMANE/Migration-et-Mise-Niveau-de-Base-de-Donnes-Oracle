**ATELIER 6     /     MIGRATION ET MISE À NIVEAU     /     ORACLE XE** 

**01  /  06** 

# **Migration et mise à niveau Oracle** 

Le cas d’une bibliothèque qui souhaite transférer son catalogue et conserver son historique de prêts. 

## **Que veut préserver la bibliothèque ?** 

Un lecteur doit retrouver ses emprunts en cours après le transfert. Le responsable veut aussi conserver les dates de retour et les liens entre chaque prêt et le bon livre. Le rôle du DBA consiste à prouver que la nouvelle copie répond à ces besoins. 

```
-- Jeu de données prévu
LIVRES      1 000 titres
PRETS      10 000 emprunts, dont 250 en cours
```

## **Migration logique : que déplace-t-on ?** 

Un schéma regroupe les objets qui appartiennent à un utilisateur Oracle. Dans ce TP, A6_SOURCE possède les tables d’origine. Oracle Data Pump en crée une copie sous le nom A6_CIBLE. Les deux schémas partagent XEPDB1, la même base enfichable. 

```
-- Objets avant et après le transfert
Source                     Cible
A6_SOURCE.LIVRES           A6_CIBLE.LIVRES
A6_SOURCE.PRETS            A6_CIBLE.PRETS
```

## **Mise à niveau : quelle version utilise la base ?** 

Lors d’une mise à niveau, Oracle adapte le dictionnaire interne de la base à une version plus récente du logiciel. Le transfert entre les deux schémas laisse le moteur en version 21.3. La page 6 explique comment préparer un changement de version. 

```
-- Identifier le moteur et la base de la session
SELECT banner_full FROM v$version;
SELECT SYS_CONTEXT('USERENV','CON_NAME') AS pdb FROM dual;
```

## **Où en est le projet ?** 

Le diagnostic et l’exercice de comparaison sans installation ont été exécutés sur le PC. Les pages suivantes indiquent les résultats attendus pour la migration complète, qui reste à valider. Aucun changement de version n’a eu lieu. 

**ÉQUIPE 6   /   ORACLE** 

Administration des bases de données 

**ATELIER 6     /     MIGRATION ET MISE À NIVEAU     /     ORACLE XE** 

**02  /  06** 

# **Diagnostic et préparation du laboratoire** 

Le script 01 examine la base. Le lanceur 02 prépare les schémas et coordonne les étapes du TP. 

## **01_diagnostic.sql   /   Identifier la base** 

Le conteneur doit être XEPDB1. Le mode READ WRITE autorise la création des objets et le chargement. La valeur COMPATIBLE indique le niveau de compatibilité des structures internes. 

```
SELECT name, open_mode FROM v$pdbs;
SELECT value FROM v$parameter WHERE name = 'compatible';
SELECT comp_id, status FROM dba_registry ORDER BY comp_id;
```

## **Comment interpréter le relevé du PC ?** 

Le diagnostic a confirmé Oracle XE 21.3, XEPDB1 ouverte en écriture et COMPATIBLE à 21.0.0. Quinze composants avaient le statut VALID. RAC indiquait OPTION OFF. La requête sur les objets invalides n’a renvoyé aucune ligne. 

### **`-- Espace libre actuel, en mégaoctets`** 

```
SELECT tablespace_name, ROUND(SUM(bytes)/1048576,1) AS mo_libres
FROM dba_free_space GROUP BY tablespace_name;
```

## **02_lancer.ps1   /   Préparer Windows et Oracle** 

Le lanceur utilise SQL*Plus et une connexion locale SYSDBA. Vérifier les chemins du client et du dossier serveur, le service XEPDB1 sur le port 1521 et les droits d’écriture du service Oracle. Depuis le dossier du TP, choisir un seul mode dans PowerShell. 

```
# Répétition avec pauses
.\02_lancer.ps1 -PasAPas
```

```
# Séance indépendante, avec les noms A6S_SOURCE et A6S_CIBLE
.\02_lancer.ps1 -Seance -PasAPas
```

## **Pourquoi deux modes ?** 

Le lanceur refuse de remplacer les objets existants. Chaque mode utilise des noms distincts pour ses deux comptes et son répertoire. Chaque compte reçoit un quota de 64 Mo sur USERS. Le quota fixe une limite et ne réserve pas d’espace disque. 

**ÉQUIPE 6   /   ORACLE** 

Administration des bases de données 

**ATELIER 6     /     MIGRATION ET MISE À NIVEAU     /     ORACLE XE** 

**03  /  06** 

# **Création du catalogue et des prêts** 

Le script 03_donnees.sql construit les deux tables du schéma source avant l’export. 

## **Une ligne par livre, plusieurs prêts possibles** 

ID_LIVRE identifie un livre de manière unique. La table PRETS reprend cet identifiant pour relier chaque emprunt au catalogue. La clé étrangère FK_LIVRE empêche de créer un prêt pour un livre absent. 

- **`-- Extrait de la structure de la table PRETS`** 

- `CREATE TABLE prets (` 

- `id_pret NUMBER(8) CONSTRAINT pk_prets PRIMARY KEY,` 

- `id_livre NUMBER(6) NOT NULL CONSTRAINT fk_livre REFERENCES livres(id_livre),` 

- `date_pret DATE NOT NULL,` 

- `date_retour DATE,` 

- `CONSTRAINT ck_dates CHECK` 

- `(date_retour IS NULL OR date_retour >= date_pret) );` 

## **Pourquoi accepter une date de retour vide ?** 

Une date de retour NULL indique un prêt en cours. La contrainte CK_DATES autorise cet état et interdit un retour antérieur au prêt. L’index IX_PRETS_LIVRE facilite la recherche de tous les prêts associés à un livre. 

```
CREATE INDEX ix_prets_livre ON prets(id_livre);
```

## **Comment le script produit-il 10 000 prêts ?** 

LEVEL génère les numéros de lignes. MOD répartit les prêts sur les 1 000 livres en dix cycles. Les 9 750 premiers prêts ont une date de retour. Les 250 derniers restent ouverts. Le COMMIT rend les lignes visibles pour l’export. 

```
-- COUNT(date_retour) ignore les dates NULL
SELECT COUNT(*) AS total,
       COUNT(date_retour) AS rendus,
       COUNT(*) - COUNT(date_retour) AS en_cours
FROM prets;
```

## **Résultat attendu** 

Le calcul donne 10 000 moins 9 750, soit 250 prêts ouverts. Après l’import, la cible doit fournir les mêmes nombres et les mêmes lignes. 

**ÉQUIPE 6   /   ORACLE** 

Administration des bases de données 

**ATELIER 6     /     MIGRATION ET MISE À NIVEAU     /     ORACLE XE** 

**04  /  06** 

# **Export et import avec Oracle Data Pump** 

Les extraits PL/SQL ci-dessous appartiennent aux blocs complets des scripts 04 et 05. 

## **Où se trouvent les fichiers ?** 

A6_DIR est un objet Oracle qui désigne un dossier du serveur. Le fichier .dmp contient les données et les définitions des objets. Chaque opération produit son propre journal .log. Le lanceur transmet le même horodatage aux deux scripts avec le paramètre &1. 

```
-- Fichiers associés à un même passage
a6_<horodatage>.dmp
export_<horodatage>.log       import_<horodatage>.log
```

## **04_export.sql   /   Copier le schéma source** 

Le paquet DBMS_DATAPUMP pilote le moteur utilisé par expdp et impdp. OPEN crée un travail et renvoie son identifiant h. ADD_FILE déclare le fichier. METADATA_FILTER limite le périmètre à A6_SOURCE. 

```
h := DBMS_DATAPUMP.OPEN('EXPORT','SCHEMA');
DBMS_DATAPUMP.ADD_FILE(h,'a6_&1..dmp','A6_DIR');
DBMS_DATAPUMP.METADATA_FILTER(
  h,'SCHEMA_EXPR','IN (''A6_SOURCE'')');
DBMS_DATAPUMP.START_JOB(h);
DBMS_DATAPUMP.WAIT_FOR_JOB(h,etat);
```

## **05_import.sql   /   Changer le propriétaire** 

Le script vérifie que les deux tables sont absentes de la cible. Il relit le même dump et affecte les objets à A6_CIBLE avec REMAP_SCHEMA. Les tables originales restent accessibles chez A6_SOURCE. 

```
-- Extrait du travail d’import, avant START_JOB
```

```
DBMS_DATAPUMP.METADATA_REMAP(
```

```
  h,'REMAP_SCHEMA','A6_SOURCE','A6_CIBLE');
```

## **Comment savoir si le transfert a réussi ?** 

Le lanceur attend l’état COMPLETED et recherche les codes ORA et UDE dans les journaux. Il faut aussi contrôler le contenu des tables. Toute écriture sur la source après l’export nécessite une synchronisation avant la bascule. 

**ÉQUIPE 6   /   ORACLE** 

Administration des bases de données 

**ATELIER 6     /     MIGRATION ET MISE À NIVEAU     /     ORACLE XE** 

**05  /  06** 

# **Validation et détection des écarts** 

Deux catalogues peuvent compter 1 000 livres chacun et contenir des titres différents. 

## **06_validation.sql   /   Comparer les deux schémas** 

La cible doit contenir 1 000 livres, 10 000 prêts et 250 prêts ouverts. Le script contrôle aussi quatre contraintes nommées, trois index valides et l’absence d’objets invalides. Il compare ensuite les lignes de chaque table dans les deux sens. 

```
-- Lignes de la source absentes de la cible
SELECT * FROM a6_source.livres
MINUS
SELECT * FROM a6_cible.livres;
```

```
-- Lignes de la cible absentes de la source
SELECT * FROM a6_cible.livres
MINUS
SELECT * FROM a6_source.livres;
```

## **07_test_anomalie.sql   /   Modifier un seul titre** 

Le script place un point de sauvegarde, modifie le titre du livre 1 sur la cible et détecte une ligne source sans équivalent. Il annule ensuite la modification. Le lanceur relance 06 pour confirmer le retour à zéro écart. 

```
-- Principe du test, dans une même transaction
SAVEPOINT test_a6;
UPDATE a6_cible.livres SET titre = 'Titre altere' WHERE id_livre = 1;
-- Le script compare les titres avant d’annuler la modification.
ROLLBACK TO test_a6;
```

## **09_exercice_sans_installation.sql   /   Essai en lecture seule** 

Une seule requête simule les deux catalogues. Le test local a trouvé un écart dans chaque sens. Le titre original manque dans la cible et le titre modifié manque dans la source. Ces deux écarts correspondent au même livre. 

```
-- Exercice 09 : résultats du contrôle des titres
Condition        Source - cible     Cible - source     Verdict
id_livre = 1           1                  1            NO GO
id_livre = 0           0                  0            CONFORME (attendu)
```

**ÉQUIPE 6   /   ORACLE** 

Administration des bases de données 

**ATELIER 6     /     MIGRATION ET MISE À NIVEAU     /     ORACLE XE** 

**06  /  06** 

# **Préparer une mise à niveau Oracle** 

Étude de décision pour Oracle Database 21c. Les scripts du TP ne changent pas la version de XE. 

## **1. Vérifier le chemin de version** 

Pour une destination Oracle Database 21c, la matrice Oracle autorise le passage direct depuis 19c. Depuis 11.2.0.4, il faut étudier une version intermédiaire compatible ou un transfert logique vers une nouvelle base. Vérifier aussi l’édition et la plateforme. 

```
-- Deux cas pédagogiques du script 01
19c         vers 21c       Chemin direct possible sous conditions
11.2.0.4    vers 21c       Passage direct non pris en charge
```

## **2. Préparer le retour arrière** 

Définir la durée maximale d’interruption et la perte de données acceptable. Tester la restauration d’une sauvegarde sur une copie isolée. Un dump Data Pump contient les objets exportés. À lui seul, il ne permet pas de restaurer physiquement toute la base. 

## **3. Répéter avant la mise en service** 

Préparer le nouvel environnement Oracle. Pour une configuration compatible, AutoUpgrade en mode Analyze identifie les prérequis. Traiter les anomalies et répéter la procédure sur une copie. Réserver le mode Deploy au créneau approuvé après validation. 

## **4. Décider de la bascule** 

Vérifier la version, les composants, les journaux et les objets invalides. Pour la bibliothèque, tester une recherche de livre, un prêt puis son retour. Si une clé étrangère manque, reporter la bascule. Si la cible a reçu de nouvelles écritures, les réconcilier avant tout retour vers la source. 

## **Question du jury : un ROLLBACK suffit-il ?** 

Non. Le ROLLBACK du script 07 annule une modification de données encore ouverte. Pour récupérer une base après un échec de mise à niveau, le DBA doit disposer d’une procédure de reprise adaptée et déjà testée. 

**ÉQUIPE 6   /   ORACLE** 

Administration des bases de données 

