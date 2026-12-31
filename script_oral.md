# Script Oral — Atelier 6 : Migration et Mise à Niveau (Upgrade) de Base de Données Oracle

> **Contexte :** Examen DBA Oracle • INFO5 UPF (2026-2027)  
> **Durée cible (partie théorique) :** 10 min 00 s (format global 30 min max, théorie suivie de la pratique)  
> **Alignement :** Ce script correspond mot pour mot aux notes présentateur de `presenter.html` et aux 10 slides de `index.html`.

---

## Slide 1 — Page de garde

**[Temps conseillé : ~0 min 45 s]**

> **💡 Image à retenir :** Passer d'une voiture fiable à un modèle nouvelle génération sans interrompre le trajet.

Bonjour à tous, et merci de votre attention. Dans le cadre de l’examen DBA Oracle INFO5 à l’UPF, je vais vous présenter la partie théorique de l’Atelier 6 consacré à la Migration et à la Mise à Niveau de Base de Données Oracle.

Comme vous le voyez sur la partie droite, notre fil conducteur est simple : passer sereinement d’une base source comme Oracle 19c vers une cible moderne comme Oracle 21c, tout en maîtrisant l’architecture et les risques. Nous disposons de dix minutes pour cette partie théorique avant de passer à la démonstration pratique, dans le respect du format de trente minutes.

**[Transition]** Pour commencer, voyons pourquoi une entreprise décide réellement de lancer une migration ou un upgrade.

---

## Slide 2 — Contexte & Enjeux Métier

**[Temps conseillé : ~1 min 00 s]**

> **💡 Image à retenir :** Une voiture qui n'a plus de pièces de rechange chez le constructeur (End of Life) : il faut changer avant la panne ou la faille de sécurité.

Une mise à niveau ou une migration n’est jamais un simple caprice technique. Elle répond à trois piliers que vous voyez à l’écran.

Le premier pilier, en rouge, c’est la fin de support : continuer sur une version obsolète signifie la fin des correctifs Oracle, un surcoût important pour le support étendu, et un vrai risque lors des audits de conformité.

Le deuxième pilier, en vert, concerne la sécurité et la performance : on récupère les patchs critiques CPU, un optimiseur SQL plus rapide et des fonctionnalités récentes comme le JSON natif ou l’IA.

Enfin, le troisième pilier, c’est l’évolution matérielle et le Cloud : remplacer des serveurs vieillissants, migrer vers OCI et réduire le coût total de possession.

**[Insister]** Quel que soit le déclencheur, l’objectif du DBA reste toujours le même en bas de la slide : continuité de service, risque maîtrisé et performance garantie.

**[Transition]** Maintenant que le pourquoi est clair, distinguons proprement deux termes qu’on confond souvent : Upgrade et Migration.

---

## Slide 3 — Upgrade vs Migration

**[Temps conseillé : ~1 min 00 s]**

> **💡 Image à retenir :** Rénover sa cuisine en restant chez soi (Upgrade) vs Déménager ses meubles dans une nouvelle maison (Migration).

Sur ce schéma comparatif côte à côte, la différence saute aux yeux.

À gauche, l’Upgrade, ou mise à niveau : on reste sur un serveur unique, avec le même OS, les mêmes datafiles et le même stockage. La flèche verte montre simplement le passage d’un ancien ORACLE_HOME vers un nouveau, par exemple de la 19c vers la 21c. Le temps d’arrêt est donc généralement plus court.

À droite, la Migration : on change d’environnement. Comme l’indique la flèche rouge, on transfère les données d’un ancien serveur On-Premise vers un nouvel hôte, souvent un nouvel OS Linux ou le Cloud OCI.

**[Insister]** Retenez bien le bandeau du bas : combiner un changement d’infrastructure et un changement de version logicielle augmente fortement la complexité. Le rôle du DBA est de bien cadrer la distinction dès le départ, notamment sur le double ORACLE_HOME.

**[Transition]** Pour sécuriser ces opérations, voyons la méthode standard que tout DBA applique en cinq étapes.

---

## Slide 4 — Le Cycle de Vie en 5 Étapes

**[Temps conseillé : ~1 min 00 s]**

> **💡 Image à retenir :** Une opération chirurgicale : analyses (Audit), poche de sang de secours (Backup), opération (Exécution), réveil (Post-upgrade) et feu vert du médecin (Validation).

Voici le cycle de vie complet sous forme de timeline horizontale.

Première étape, l’Audit et la pré-vérification : sans toucher à la base source, on contrôle la compatibilité, l’encodage AL32UTF8 et l’espace disque.

Deuxième étape, la Sauvegarde : c’est notre assurance vie, avec un backup RMAN complet et un Guaranteed Restore Point Flashback, suivis d’un test de restauration.

Troisième étape, l’Exécution : c’est la bascule effective via AutoUpgrade, Data Pump ou Transportable Tablespaces, en surveillant les logs en temps réel.

Quatrième étape, le Post-Upgrade : on recompile les objets invalides avec utlrp.sql, on rafraîchit les statistiques et on sécurise les plans SQL avec SPM.

Cinquième étape, la Validation finale : on vérifie dba_registry, on passe les tests métiers et on ouvre la production.

**[Insister]** Notez l’encadré vert en bas : de l’étape deux à l’étape cinq, toute l’opération reste protégée par notre plan de rollback RMAN et Flashback.

**[Transition]** À l’étape trois, nous avons plusieurs outils possibles. Regardons la matrice qui permet de choisir la bonne stratégie en deux secondes.

---

## Slide 5 — Les 4 Stratégies de Migration & Upgrade

**[Temps conseillé : ~1 min 15 s]**

> **💡 Image à retenir :** 4 façons de déménager un immeuble : clé en main (AutoUpgrade), par cartons (Data Pump), par camion-grue (TTS), ou par immeuble clone synchronisé en direct (GoldenGate / Data Guard).

Cette matrice compare les quatre grandes stratégies selon le volume, le downtime et la flexibilité.

Première ligne, AutoUpgrade : c’est l’outil automatisé recommandé par défaut par Oracle. Il gère du gigaoctet au téraoctet avec un temps d’arrêt moyen, mais impose de rester sur le même OS. Il couvre à lui seul environ quatre-vingts pour cent des mises à niveau courantes.

Deuxième ligne, Data Pump avec expdp et impdp : c’est une approche logique très flexible, idéale pour changer d’OS ou filtrer des données, mais sa jauge rouge rappelle un downtime élevé dès que le volume grossit.

Troisième ligne, Transportable Tablespaces, ou TTS : on copie directement les datafiles, ce qui permet de déplacer plusieurs téraoctets avec un temps d’arrêt faible.

Quatrième ligne, Zero Downtime avec GoldenGate ou Data Guard : la jauge verte montre une coupure quasi nulle, en quelques secondes. C’est la solution pour les systèmes critiques en SLA 24/7.

**[Insister]** En résumé, si le downtime est critique et le volume important, on s’oriente vers Zero Downtime ou TTS ; sinon, AutoUpgrade reste le réflexe numéro un.

**[Transition]** Avec les versions récentes d’Oracle, une autre architecture change complètement la donne : le Multitenant CDB et PDB.

---

## Slide 6 — Architecture Multitenant (CDB / PDB)

**[Temps conseillé : ~1 min 05 s]**

> **💡 Image à retenir :** Une clé USB (PDB) qu'on éjecte de l'ancien PC (Unplug de CDB 19c) pour la brancher dans le nouveau (Plug dans CDB 21c).

Sur ce schéma à gauche, vous voyez le principe très élégant de la méthode Unplug/Plug PDB.

On prend une base pluggable, ici PDB_PROD, on la débranche d’une CDB 19c en générant un simple fichier descriptif manifest.xml. Les datafiles restent inchangés. Puis on la rebranche directement dans une CDB 21c avec la commande CREATE PLUGGABLE DATABASE USING. C’est rapide, modulaire et totalement isolé.

**[Insister]** Et à droite, le bloc sombre rappelle un point clé de l’examen lié à l’Atelier 3 : l’architecture classique Non-CDB a été définitivement supprimée à partir d’Oracle 21c. La conversion Non-CDB vers PDB, via le script noncdb_to_pdb.sql ou automatiquement avec AutoUpgrade, est donc obligatoire vers la 21c et la 23ai.

**[Transition]** Avant de lancer la moindre commande d’upgrade, vérifions maintenant les chemins supportés et les prérequis techniques critiques.

---

## Slide 7 — Chemins d’Upgrade & Prérequis Critiques

**[Temps conseillé : ~1 min 00 s]**

> **💡 Image à retenir :** Un vol direct (19c → 21c) contre un vol avec escale obligatoire (11gR2 → 19c → 21c) — et garder ses anciennes chaussures dans le placard (double ORACLE_HOME).

En haut de la slide, deux chemins possibles. Le Direct Upgrade permet d’aller en une seule étape de la 19c vers la 21c. En revanche, depuis une ancienne version comme la 11gR2, on est obligé de passer par un Indirect Upgrade avec un palier intermédiaire en 19c.

En bas, deux prérequis qu’un DBA ne néglige jamais.

**[Insister]** À gauche, l’encodage ou Character Set : il faut vérifier NLS_CHARACTERSET dans nls_database_parameters pour viser AL32UTF8, le standard Unicode d’Oracle, afin d’éviter toute troncature ou corruption de caractères.

**[Insister]** À droite, la gestion du double ORACLE_HOME : l’ancien binaire 19c et le nouveau binaire 21c cohabitent dans deux répertoires séparés. Cette isolation binaire rend la bascule propre et sécurise le retour arrière.

**[Transition]** Justement, parlons maintenant du filet de sécurité indispensable si quelque chose tourne mal le jour J.

---

## Slide 8 — Filet de Sécurité & Plan de Rollback

**[Temps conseillé : ~1 min 10 s]**

> **💡 Image à retenir :** Sauvegarder avant un boss de jeu vidéo : Flashback est le bouton 'Charger la partie', et monter COMPATIBLE revient à écraser définitivement sa vieille sauvegarde.

Ce diagramme en haut résume la stratégie zéro perte de données.

Sur le chemin normal, on commence toujours par un backup RMAN complet avec les archivelogs, puis on pose un Guaranteed Restore Point grâce à Oracle Flashback avant de lancer l’upgrade.

Si une anomalie apparaît pendant l’upgrade ou les tests, la flèche verte en pointillés montre notre filet de sécurité : un rollback instantané en quelques minutes via Flashback Database, sans avoir à restaurer des téraoctets de datafiles.

**[Insister]** Mais regardez bien le panneau rouge qui clignote à droite : le paramètre COMPATIBLE est le point de non-retour. Tant qu’on ne le relève pas, le retour arrière Flashback reste possible. Dès qu’on le monte en 21.0.0, le flashback est bloqué et le changement devient irréversible. C’est pourquoi on attend toujours une à deux semaines de production validée avant de le relever.

**[Transition]** Une fois l’upgrade terminé et la base ouverte, le travail du DBA n’est pas fini : il faut stabiliser et valider la performance.

---

## Slide 9 — Stabilité & Performance Post-Upgrade

**[Temps conseillé : ~0 min 55 s]**

> **💡 Image à retenir :** Un GPS qui garde en mémoire ton ancien itinéraire rapide (SPM), un mécanicien qui resserre les vis (utlrp.sql), et le tableau de bord tout au vert (dba_registry = VALID).

Trois réflexes post-upgrade sont présentés ici.

D’abord, les objets et les statistiques : on exécute utlrp.sql pour recompiler tous les objets invalides, puis on met à jour les statistiques système et dictionnaire via DBMS_STATS.

**[Insister]** Ensuite, la protection des requêtes avec SQL Plan Management, ou SPM : on capture les baselines avant l’upgrade pour bloquer toute régression de performance SQL et n’adopter les nouveaux plans d’exécution que de façon contrôlée.

**[Insister]** Enfin, la vérification finale en bas : deux requêtes SQL incontournables, SELECT sur v$version pour confirmer la nouvelle version, et SELECT sur dba_registry pour vérifier que tous les composants affichent bien le statut VALID.

**[Transition]** Pour conclure cette partie théorique, résumons les trois règles d’or à retenir avant de passer à la pratique.

---

## Slide 10 — Conclusion & Transition vers la Pratique

**[Temps conseillé : ~0 min 50 s]**

> **💡 Image à retenir :** Un bon DBA ne parie jamais sur la chance : il prépare son parachute avant de sauter, puis il vérifie ses instruments à l'atterrissage.

Si vous ne devez retenir que trois règles d’or du DBA pour réussir une migration ou un upgrade, les voici à gauche :

Un, auditer et répéter sur un clone : on vérifie l’encodage AL32UTF8 et les prérequis avant de toucher à la production.

Deux, sécuriser le rollback : backup RMAN, Guaranteed Restore Point Flashback, et on garde le paramètre COMPATIBLE bas tant que tout n’est pas validé.

Trois, stabiliser et valider : statistiques, SPM et contrôle de dba_registry à VALID.

**[Transition]** Comme l’indique le panneau de droite, la partie théorique est maintenant terminée dans le temps imparti. Passons immédiatement à la démonstration pratique en direct pour vérifier l’environnement ORACLE_HOME, exécuter la procédure et contrôler v$version et dba_registry. Je vous remercie.
