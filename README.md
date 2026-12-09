# Finance locale

> **English:** free personal-finance software for Windows 10/11 that keeps all your data on your computer. [Download the installer](../../releases/latest/download/FinanceLocale-installation.exe) (the app and the installer also run in English; this page is in French). Windows may show "Windows protected your PC" because the software is not yet code-signed: click **More info**, then **Run anyway**.

**Vos comptes, clairs et rangés. Sur votre ordinateur, et nulle part ailleurs.**

Finance locale lit vos relevés bancaires, range vos dépenses par catégorie et vous montre où va votre argent.
Gratuit, sans compte à créer, sans publicité : **vos relevés et vos montants ne quittent jamais votre ordinateur.**

<p align="center">
  <a href="../../releases/latest/download/FinanceLocale-installation.exe"><b>Télécharger Finance locale pour Windows</b></a><br>
  <sub>Windows 10 ou 11 · environ 60 Mo · gratuit · toujours la dernière version</sub>
</p>

> [!NOTE]
> **Windows va afficher un avertissement au moment d'installer : c'est normal.**
> Finance locale n'a pas encore de *certificat de signature* (un certificat payant, environ 200 € par an pour un particulier).
> Sans lui, Windows ne connaît pas l'éditeur et affiche « Windows a protégé votre ordinateur ».
> Il suffit de cliquer sur **Informations complémentaires**, puis **Exécuter quand même**.
> Tout est expliqué [pas à pas plus bas](#installer-pas-à-pas), avec des captures, et vous pouvez [vérifier le fichier](#vérifier-que-le-fichier-est-sain) avant de le lancer.

---

## Aperçu

<p align="center">
  <img src="images/apercu-agenda.png" alt="L'agenda des dépenses et des rentrées du mois, avec le solde de chaque compte" width="900"><br>
  <sub>Le mois en un coup d'œil : chaque dépense et chaque rentrée, le solde de vos comptes, les remboursements attendus.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="images/apercu-import.png" alt="Import d'un relevé PDF : le document à gauche, les lignes lues à droite"></td>
    <td width="50%"><img src="images/apercu-analyse.png" alt="Répartition des dépenses par catégorie, en anneau"></td>
  </tr>
  <tr>
    <td><sub><b>Importer un relevé</b> : PDF, CSV, Excel, OFX ou simple capture d'écran. Les soldes sont vérifiés et les doublons écartés.</sub></td>
    <td><sub><b>Analyser</b> : où part l'argent, catégorie par catégorie, mois par mois.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/apercu-flux.png" alt="Diagramme de flux : des revenus vers chaque catégorie de dépenses et ce qui reste"></td>
  </tr>
  <tr>
    <td colspan="2"><sub><b>Le flux du mois</b> : ce qui rentre, où ça va, ce qui reste.</sub></td>
  </tr>
</table>

<sub>Toutes les captures sont faites avec des données fictives.</sub>

## Ce que fait Finance locale

- **Lit vos relevés** tels que votre banque les donne : PDF, CSV, Excel, OFX, et même une capture d'écran de l'application de la banque.
  Vous pouvez aussi les envoyer depuis votre téléphone (même Wi-Fi) ou les déposer dans un dossier.
- **Range vos dépenses** par catégorie, automatiquement, avec des règles que vous choisissez.
- **Vous montre où va votre argent** : agenda, analyses, budgets avec alertes, charges fixes, prévisionnel, patrimoine, projets.
- **Vérifie tout** : les soldes de chaque relevé sont recalculés, les doublons sont détectés, rien n'est inventé.
- **Garde tout chez vous** : pas de compte, pas de serveur, pas de connexion à votre banque.

---

## Avant de commencer

| | |
|---|---|
| **Système** | Windows 10 ou Windows 11, 64 bits |
| **Place** | environ 60 Mo à télécharger, 170 Mo une fois installé |
| **Droits administrateur** | **aucun** : le logiciel s'installe pour vous seul et ne touche pas au système |
| **Compte, inscription, carte bancaire** | aucun |
| **Prix** | gratuit pour un usage personnel |

---

## Installer pas à pas

Comptez deux minutes. Les captures montrent exactement ce que vous allez voir ; l'endroit où cliquer est entouré.

### Étape 1 : télécharger

Cliquez sur **[Télécharger Finance locale](../../releases/latest/download/FinanceLocale-installation.exe)**.
Le fichier `FinanceLocale-installation.exe` arrive dans votre dossier **Téléchargements**.

Le navigateur peut prévenir que ce fichier « n'est pas fréquemment téléchargé » : c'est le cas de tout logiciel nouveau et peu connu.

- **Microsoft Edge** : passez la souris sur le téléchargement, cliquez sur **…**, puis **Conserver**, puis **Afficher plus** et **Conserver quand même**.
- **Google Chrome** : cliquez sur **Conserver** (ou **Télécharger quand même**) dans la liste des téléchargements.
- **Firefox** : en général, aucun message.

<p align="center"><img src="images/installation/01-telechargement.png" alt="L'avertissement du navigateur et le bouton pour conserver le fichier" width="375"></p>

> [!NOTE]
> Avant d'ouvrir le fichier, vous pouvez [vérifier qu'il est sain](#vérifier-que-le-fichier-est-sain) en une minute.

### Étape 2 : l'avertissement de Windows

Double-cliquez sur `FinanceLocale-installation.exe`. Windows affiche une fenêtre de couleur vive : **« Windows a protégé votre ordinateur »**.

**Pourquoi ?** Windows reconnaît les éditeurs de logiciels grâce à un certificat de signature, que Finance locale n'a pas encore.
Ce message ne dit pas que le fichier est dangereux : il dit que Windows ne connaît pas son éditeur.

Cliquez sur **Informations complémentaires**, le petit lien sous le texte :

<p align="center"><img src="images/installation/02-smartscreen.png" alt="La fenêtre « Windows a protégé votre ordinateur » et le lien Informations complémentaires" width="530"></p>

Vérifiez que l'application s'appelle bien **FinanceLocale-installation.exe**, puis cliquez sur **Exécuter quand même** :

<p align="center"><img src="images/installation/03-smartscreen-executer.png" alt="Le bouton Exécuter quand même, sous le nom de l'application" width="530"></p>

> [!NOTE]
> Windows ne demande **pas** de droits administrateur : pas de fenêtre « Voulez-vous autoriser cette application à apporter des modifications ? ».
> Finance locale s'installe dans votre dossier personnel et ne modifie rien d'autre.

### Étape 3 : accepter la licence

L'installation s'ouvre en français. Lisez la licence d'utilisation, cochez **Je comprends et j'accepte les termes du contrat de licence**, puis cliquez sur **Suivant**.

<p align="center"><img src="images/installation/04-licence.png" alt="La page de la licence d'utilisation dans l'installateur" width="560"></p>

### Étape 4 : le raccourci, puis installer

La case **Créer une icône sur le Bureau** est cochée : décochez-la si vous n'en voulez pas. Cliquez sur **Suivant**,
puis sur **Installer** à la page suivante. Finance locale s'ajoute aussi au **menu Démarrer**.

<p align="center"><img src="images/installation/05-raccourci.png" alt="La case pour créer une icône sur le Bureau" width="560"></p>

### Étape 5 : c'est prêt

Laissez cochée la case **Exécuter Finance locale** et cliquez sur **Terminer**.

<p align="center"><img src="images/installation/06-termine.png" alt="La dernière page de l'installation, avec la case pour lancer Finance locale" width="560"></p>

L'avertissement de Windows ne reviendra pas : il ne concerne que le fichier téléchargé.

### Étape 6 : premiers pas

1. L'écran d'accueil propose **Découvrir en 8 minutes** : un tutoriel interactif, sur des données d'exemple.
2. Importez un premier relevé : **Depuis l'ordinateur**, en haut à gauche, ou glissez le fichier dans la fenêtre.
3. Le **guide** complet, avec des captures, s'ouvre avec le bouton **?** en haut à droite, ou la touche **F1**.

---

## Vérifier que le fichier est sain

Une phrase ne suffit pas à prouver qu'un logiciel est sain. Voici donc de quoi le vérifier vous-même.

### 1. L'analyse par environ 70 antivirus (VirusTotal)

Chaque version est analysée sur [VirusTotal](https://www.virustotal.com), un service qui passe un fichier au crible
d'environ 70 antivirus. Le lien vers le rapport figure sur la **[page de chaque version](../../releases)**.
Vous pouvez aussi y déposer vous-même le fichier téléchargé.

> [!NOTE]
> Il arrive qu'un ou deux antivirus peu connus signalent le fichier. C'est un faux positif fréquent pour les logiciels
> écrits en Python et empaquetés en un seul programme, surtout sans certificat de signature. Si **Microsoft Defender**,
> l'antivirus de Windows, le signalait un jour, merci de [le faire savoir](#signaler-un-problème-ou-proposer-une-idée).

### 2. L'empreinte du fichier (SHA-256)

L'empreinte est l'« empreinte digitale » d'un fichier : si un seul octet change, elle change complètement.
Elle est indiquée sur la **[page de la version](../../releases/latest)**, à côté de chaque fichier.

Pour calculer celle du fichier téléchargé, ouvrez **PowerShell** (menu Démarrer, tapez « PowerShell ») et collez :

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\FinanceLocale-installation.exe"
```

Les deux empreintes doivent être identiques, caractère pour caractère. Sinon, ne lancez pas le fichier et
téléchargez-le à nouveau depuis cette page.

### 3. Des mises à jour signées

Le premier téléchargement n'est pas signé, mais **toutes les mises à jour le sont** : chaque nouvelle version est signée
avec une clé que seul l'éditeur possède, et le logiciel installé **refuse** toute mise à jour non signée ou modifiée en route.
Même si cette page était piratée, personne ne pourrait faire installer une fausse version aux personnes déjà équipées.

### 4. Télécharger uniquement ici

La seule adresse officielle est cette page : **github.com/BuckBpt/Finance_locale-versions**.
Si vous trouvez Finance locale ailleurs, ne le téléchargez pas.

---

## Vos données et Internet

### Ce que le logiciel ne fait jamais

- envoyer vos relevés, vos montants, vos comptes ou votre nom sur Internet ;
- se connecter à votre banque ou vous demander vos identifiants bancaires ;
- mesurer votre utilisation : aucune télémétrie, aucune statistique, aucune publicité ;
- vous demander de créer un compte.

### Les seules connexions, et ce qu'elles envoient

Finance locale fonctionne **hors ligne**. Seules ces fonctions utilisent le réseau, et chacune se coupe dans les Paramètres
(onglets **Internet** et **Mise à jour**).

| Fonction | À qui | Ce qui part | Quand |
|---|---|---|---|
| Vérifier les mises à jour | GitHub (cette page) | rien : le logiciel lit seulement un petit fichier « dernière version » | une fois par jour au plus |
| Cours des cryptos, ETF et métaux (page Patrimoine) | Binance, Yahoo Finance | uniquement le **symbole** (par exemple `BTC`), jamais vos quantités ni vos montants | seulement si vous avez des placements |
| Taux de change | Yahoo Finance | uniquement la paire de devises (euro → dollar, par exemple) | seulement si vous affichez une autre devise que l'euro, une fois par jour au plus |
| Recevoir depuis votre téléphone | personne : votre Wi-Fi seulement | vos captures, du téléphone vers l'ordinateur, sans passer par Internet | seulement quand la fenêtre de réception est ouverte |

> [!NOTE]
> La première fois que vous recevez depuis votre téléphone, Windows peut demander s'il faut autoriser Finance locale sur le réseau :
> c'est normal, choisissez **Réseaux privés**. Sans cette autorisation, le téléphone ne peut pas joindre l'ordinateur.

Deux fonctions passent par des services que **vous** choisissez, jamais par le logiciel lui-même :

- **Dossier de dépôt** : si vous choisissez un dossier synchronisé (OneDrive, Google Drive…), vos fichiers passent par ce service, comme vos photos synchronisées.
- **Signaler un problème, suggérer une idée** : le logiciel ouvre **votre** messagerie avec le message prêt. Rien ne part sans que vous cliquiez sur Envoyer.

### Où sont vos données ?

Dans votre dossier personnel Windows : `%APPDATA%\FinanceLocale`. Collez cette adresse dans la barre de l'Explorateur de fichiers pour l'ouvrir.

- **Sauvegarder** : Paramètres › Données › **Sauvegarder mes données** (un fichier `.zip` avec la base et vos justificatifs).
- **Restaurer** : au même endroit, **Restaurer une sauvegarde**.
- La base est protégée par votre session Windows, mais **elle n'est pas chiffrée**. Pour plus de sûreté, activez le chiffrement de l'appareil de Windows (BitLocker).

---

## Mises à jour

Une fois installé, Finance locale vérifie lui-même s'il existe une nouvelle version (**Paramètres › Mise à jour**) et vous la propose.

- Chaque version est **signée** : une version non signée, ou modifiée en route, est refusée.
- Avant d'installer, le logiciel fait une **copie de sécurité** de vos données.
- Si la nouvelle version ne démarre pas, l'ancienne est **remise automatiquement**.
- Les nouveautés s'affichent dans **Quoi de neuf**, au même endroit.

## Désinstaller

**Paramètres de Windows › Applications › Applications installées › Finance locale › Désinstaller.**

Le logiciel est retiré, mais **vos données sont conservées** sur l'ordinateur : vous les retrouvez si vous réinstallez.
Pour tout effacer, supprimez aussi le dossier `%APPDATA%\FinanceLocale`, après une sauvegarde si besoin.

---

## Questions fréquentes

<details>
<summary><b>Pourquoi le logiciel n'est-il pas signé ?</b></summary>

Un certificat de signature coûte environ 200 € par an à un particulier, et les solutions moins chères de Microsoft
ne sont pas encore ouvertes aux particuliers en France. Finance locale est gratuit : la signature viendra quand le nombre
d'utilisateurs le justifiera. En attendant, vous pouvez [vérifier le fichier](#vérifier-que-le-fichier-est-sain) vous-même,
et les mises à jour, elles, sont déjà signées.
</details>

<details>
<summary><b>« Windows a protégé votre ordinateur » : est-ce qu'il y a un virus ?</b></summary>

Non. Cet écran (appelé « SmartScreen ») s'affiche pour **tout** programme que Windows ne connaît pas encore, parce qu'il n'est pas signé
ou encore peu téléchargé. Ce n'est pas le résultat d'une analyse antivirus : l'antivirus de Windows (Microsoft Defender) analyse
le fichier séparément.
</details>

<details>
<summary><b>Mon antivirus bloque le fichier. Que faire ?</b></summary>

Regardez d'abord le rapport VirusTotal de la version (lien sur la [page de la version](../../releases/latest)). Si seul votre
antivirus le signale, c'est très probablement un faux positif : signalez-le à votre antivirus et
[prévenez-nous](#signaler-un-problème-ou-proposer-une-idée). Ne désactivez jamais votre antivirus pour installer quoi que ce soit.
</details>

<details>
<summary><b>Le logiciel fonctionne-t-il sans Internet ?</b></summary>

Oui, entièrement. Sans Internet, seuls les cours des placements et les taux de change ne se mettent pas à jour
(le dernier connu est gardé), et la recherche de mises à jour attend la prochaine connexion.
</details>

<details>
<summary><b>Quelles banques sont reconnues ?</b></summary>

Toutes celles qui fournissent un relevé en CSV, Excel, OFX ou PDF. La lecture des PDF et des captures d'écran a été vérifiée
notamment sur La Banque Postale et Revolut. Si un relevé de votre banque est mal lu, [signalez-le](#signaler-un-problème-ou-proposer-une-idée) :
c'est souvent vite corrigé.
</details>

<details>
<summary><b>Existe-t-il une version Mac, Linux ou téléphone ?</b></summary>

Non, Finance locale fonctionne uniquement sous Windows : il utilise la lecture de texte intégrée à Windows pour les captures d'écran.
Le téléphone sert seulement à envoyer des relevés vers l'ordinateur.
</details>

<details>
<summary><b>Le code source est-il public ?</b></summary>

Non. Cette page contient uniquement les versions prêtes à installer, sans aucune donnée personnelle. Les moyens de vérification
décrits [plus haut](#vérifier-que-le-fichier-est-sain) ne demandent pas de lire le code.
</details>

<details>
<summary><b>Installer sans l'installateur ?</b></summary>

Téléchargez `FinanceLocale-<version>.zip` sur la **[page de la dernière version](../../releases/latest)**, décompressez-le,
puis lancez `FinanceLocale.exe`. L'avertissement de Windows s'affiche alors au premier lancement de `FinanceLocale.exe` :
même démarche, **Informations complémentaires**, puis **Exécuter quand même**.
</details>

---

## Signaler un problème ou proposer une idée

Directement depuis le logiciel, en bas du menu de gauche :

- **Suggérer une modification** ;
- **Signaler un problème**.

Le message est préparé pour vous et s'envoie depuis votre propre messagerie (Gmail, Outlook.com ou celle de votre ordinateur).

---

## Historique des versions

Le détail de chaque version (nouveautés, corrections, empreintes, analyse antivirus) est sur sa page : **[toutes les versions](../../releases)**.

- **[1.2.4](../../releases/tag/v1.2.4)** (9 décembre 2026) : le logiciel s'ouvre agrandi, F11 pour le plein écran ; sur portable, les pages tiennent dans la largeur de l'écran, le menu de gauche se réduit tout seul et la molette défile aussi sur le côté ; fenêtres et messages toujours entièrement accessibles sur petit écran.
- **[1.2.3](../../releases/tag/v1.2.3)** (8 décembre 2026) : suggérer une modification, signaler un problème et les envoyer en un clic ; licence d'utilisation ; la mise à jour depuis le logiciel fonctionne (depuis la 1.2.1 ou la 1.2.2 : installer avec l'installateur).
- **[1.2.2](../../releases/tag/v1.2.2)** (7 décembre 2026) : installateur, espaces avec code PIN, tutoriel, raccourcis clavier ; 4 corrections.
- **[1.2.1](../../releases/tag/v1.2.1)** (4 décembre 2026) : mises à jour depuis le logiciel, sécurité renforcée.

<details>
<summary>Contenu de chaque version</summary>

| Fichier | Rôle |
|---|---|
| `FinanceLocale-installation.exe` | l'installateur, pour une première installation (depuis la 1.2.2) |
| `FinanceLocale-<version>.zip` | le logiciel complet, prêt à fonctionner, sans installateur |
| `latest.json` | utilisé par les mises à jour : numéro de version, nouveautés, taille, empreinte et signature du `.zip` |
</details>

## Licence

Finance locale est gratuit pour un usage personnel. La licence d'utilisation s'affiche pendant l'installation et reste
consultable dans le logiciel (**Paramètres › Mise à jour › Mentions et licences**), avec les licences des composants libres qu'il utilise.
