# Finance locale — versions

Ce dépôt contient uniquement les **versions prêtes à installer** de Finance locale, un logiciel de gestion de finances personnelles pour Windows.
Le code du logiciel n'est pas ici, et aucune donnée personnelle non plus.

## Ce que fait Finance locale

- Il lit vos relevés bancaires (CSV, OFX, PDF, captures d'écran) et range vos dépenses par catégorie.
- Il montre où va votre argent : graphiques, budgets, prévisionnel, patrimoine, projets.
- **Tout reste sur votre ordinateur.** Vos relevés, vos montants et vos factures ne sont jamais envoyés sur Internet.

## Installer

1. Téléchargez l'installateur : **[FinanceLocale-installation.exe](../../releases/latest/download/FinanceLocale-installation.exe)** (toujours la dernière version).
2. Lancez-le : aucun droit administrateur n'est demandé. Finance locale s'ajoute au menu Démarrer (et au Bureau si vous le voulez)
   et apparaît dans « Applications installées » de Windows.
3. Pour le désinstaller : Paramètres de Windows › Applications. **Vos données sont conservées** sur l'ordinateur.

Sans installateur : téléchargez `FinanceLocale-<version>.zip` sur la page **[Releases](../../releases/latest)**, décompressez-le, puis lancez `FinanceLocale.exe`.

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
| `FinanceLocale-installation.exe` | l'installateur, pour une première installation (depuis la 1.2.2) |
| `FinanceLocale-<version>.zip` | le logiciel complet, prêt à fonctionner |
| `latest.json` | le numéro de version, les nouveautés, la taille, l'empreinte et la signature du `.zip` |

## Historique des versions

Le détail de chaque version (nouveautés et corrections) est sur sa page : **[toutes les versions](../../releases)**.

- **[1.2.3](../../releases/tag/v1.2.3)** (8 décembre 2026) : suggérer une modification, signaler un problème et les envoyer en un clic ; licence d'utilisation ; la mise à jour depuis le logiciel fonctionne (depuis la 1.2.1 ou la 1.2.2 : installer avec l'installateur).
- **[1.2.2](../../releases/tag/v1.2.2)** (7 décembre 2026) : installateur, espaces avec code PIN, tutoriel, raccourcis clavier ; 4 corrections.
- **[1.2.1](../../releases/tag/v1.2.1)** (4 décembre 2026) : mises à jour depuis le logiciel, sécurité renforcée.
