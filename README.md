# Gestion de comptes — JKL Corporation

Application gratuite et portable de gestion de comptes bancaires et de prévision budgétaire pour Windows 64 bits.

## Téléchargement

Les versions sont distribuées dans la rubrique [Releases](https://github.com/JKL93sang/gestion-de-comptes/releases). La version v0.22c1 est la première version candidate à la distribution, dont le démarrage Windows a été validé. Le fichier EXE n'est pas signé : Windows SmartScreen peut afficher un avertissement. Vérifiez la somme SHA-256 avant exécution.

## Fonctionnalités

- Comptes courant, charges et épargne, synthèse globale.
- Journal mensuel, revenus, charges fixes, dépenses quotidiennes.
- Paiements fractionnés et prêts, regroupés dans un seul poste ; deux modes de saisie des prêts.
- Prévisionnel sur 12 mois, virements internes, archivage réversible.
- Thèmes clair et sombre, sauvegardes automatiques, import/export JSON et CSV.

## Utilisation et confidentialité

Téléchargez l'EXE depuis les Releases et lancez-le. Microsoft Edge est requis pour l'affichage en mode application. Pas d'installation de l'application, de connexion bancaire, de compte en ligne ni de télémétrie intégrée.

Les données sont stockées localement dans `Documents\JKL Corporation\Gestion de comptes` (`donnees.json`, préférences, sauvegardes et journal de démarrage). Elles ne sont pas chiffrées. Exportez régulièrement une sauvegarde JSON, notamment avant une mise à jour. Le format v4 est incompatible avec les anciennes versions après migration.

## État de validation

Le lancement de v0.22c1 sous Windows a été confirmé. Les calculs ont été testés sur des scénarios synthétiques ; les corrections CSV, prêts et compte charges ont passé les tests de non-régression. Une recette exhaustive en utilisation réelle reste à réaliser. Ce logiciel fournit des estimations budgétaires, pas des relevés bancaires ni des tableaux d'amortissement certifiés.

## Sources et compilation

Les sources complètes de la version sont destinées à être jointes à la release sous forme d'archive ZIP. Le projet utilise Go et une interface HTML/CSS/JavaScript embarquée. La procédure de compilation figure dans le README de l'archive.

## Licence

[MIT](LICENSE) — Copyright (c) 2026 JKL.
