# Finance locale — versions

Ce dépôt contient uniquement les **versions prêtes à installer** de Finance locale, un logiciel de gestion de finances personnelles pour Windows.
Le code du logiciel n'est pas ici, et aucune donnée personnelle non plus.

## Ce que fait Finance locale

- Il lit vos relevés bancaires (CSV, OFX, PDF, captures d'écran) et range vos dépenses par catégorie.
- Il montre où va votre argent : graphiques, budgets, prévisionnel, patrimoine, projets.
- **Tout reste sur votre ordinateur.** Vos relevés, vos montants et vos factures ne sont jamais envoyés sur Internet.

## Installer

1. Ouvrez la page **[Releases](../../releases/latest)** et téléchargez le fichier `FinanceLocale-<version>.zip`.
2. Décompressez-le dans un dossier de votre choix.
3. Lancez `FinanceLocale.exe`.

Le logiciel n'a pas encore de certificat de signature Windows. Au premier lancement, Windows peut afficher
« Windows a protégé votre ordinateur » : cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

Configuration : Windows 10 ou 11.

## Mises à jour

Une fois installé, Finance locale vérifie lui-même s'il existe une nouvelle version (Paramètres › Mise à jour).
Pour cela, il lit seulement le petit fichier `latest.json` de la dernière version publiée ici : il n'envoie rien.

- Chaque version est **signée** par l'éditeur. Une version non signée, ou modifiée en route, est refusée.
- Avant d'installer, le logiciel fait une **copie de sécurité** de vos données.
- Si la nouvelle version ne démarre pas, l'ancienne est **remise automatiquement**.

## Contenu de chaque version

| Fichier | Rôle |
|---|---|
| `FinanceLocale-<version>.zip` | le logiciel complet, prêt à fonctionner |
| `latest.json` | le numéro de version, les nouveautés, la taille, l'empreinte et la signature du `.zip` |
