<div align="center">

<img src="docs/Winhanceport.png" alt="Logo de Winhance Portable" width="180">

# Winhance Portable

**Créez un `autounattend.xml` pour Windows depuis n'importe quel appareil, directement dans votre navigateur.**

[🇬🇧 English](README.md) · [🇫🇷 Français](READMEfr.md)

🌐 **[Ouvrir Winhance Portable](https://kevinr99089.github.io/Winhance-Portable/)**

</div>

---

## Qu'est-ce que Winhance Portable ?

Winhance Portable est une page HTML unique et autonome qui prolonge l'idée de [Winhance](https://github.com/memstechtips/Winhance) sur davantage d'appareils. Ouvrez-la sur un téléphone, une tablette ou un ordinateur, choisissez vos réglages Windows et vos applications, puis téléchargez le résultat :

- un fichier `autounattend.xml`, pour une nouvelle installation de Windows ;
- un fichier `.bat` ou `.ps1`, pour un PC où Windows est déjà installé.

**Rien n'est exécuté sur l'appareil où vous ouvrez la page.** Elle fabrique uniquement un fichier. Les changements ont lieu plus tard, quand vous installez Windows avec le XML ou quand vous lancez vous-même le script.

## Pourquoi Winhance Portable ?

Winhance est un excellent outil, mais il fonctionne sous Windows. Winhance Portable permet de préparer le même type de configuration depuis n'importe où :

- **Tous les appareils** : Android, iOS, tablette, Linux, macOS ou Windows. Un navigateur récent suffit.
- **Pensé d'abord pour le téléphone** : grandes zones tactiles, barre flottante en bas de l'écran et catégories en tuiles.
- **Aucune installation, aucun serveur** : c'est une seule page `.html`, hébergée sur GitHub Pages. Vous pouvez aussi l'enregistrer et l'utiliser hors ligne.
- **Confidentialité** : vos choix restent dans le stockage local de votre navigateur et ne sont jamais envoyés ailleurs.

## Fonctionnalités

- **Plus de 900 options** réparties en 4 familles, avec une recherche instantanée. Touchez un résultat pour aller directement à l'option. Celles qui dépendent d'un autre réglage s'affichent en grisé, sous le réglage qui les débloque.
- **Mode guidé** : une visite facultative, étape par étape, pour les débutants.
- **Applications et fonctionnalités Windows** : gardez ou retirez les applications intégrées et les capacités, et activez ou retirez des fonctionnalités comme Hyper-V, le Bac à sable ou WSL.
- **Logiciels externes** : plus de 220 programmes, installés avec `winget`, et pour quelques-uns avec le Microsoft Store, Chocolatey ou un téléchargement direct.
- **Des ajouts absents de Winhance**, comme Bitwarden, NordPass, Signal, Quick Share, Docker Desktop, CPU-Z, GPU-Z, HWMonitor, OCCT, CrystalDiskMark, balenaEtcher, TranslucentTB, Logitech G HUB, SteelSeries GG et Corsair iCUE. Ils sont signalés par un astérisque rouge dans la page.
- **Des réglages absents de Winhance**, eux aussi : une sélection issue de [WinUtil](https://github.com/ChrisTitusTech/winutil), et des réglages de confidentialité qui bloquent l'accès des applications à vos données personnelles, limitent la synchronisation et réduisent ce qu'Edge envoie. Ils portent le même astérisque rouge.
- **Des descriptions claires** : quand ce n'est pas évident, le texte dit ce que bloque un réglage désactivé ou activé.
- **Optimisations** : confidentialité et sécurité (dont les fonctions d'IA de Windows, Edge et Office), alimentation (sur secteur et sur batterie), jeux, mises à jour, notifications et son.
- **Personnalisation** : thème, barre des tâches, menu Démarrer, Explorateur, menu contextuel, heure, région et langue.
- **Installation de Windows** : édition et clé de produit, écrans de première configuration, comptes, partitionnement du disque, nom de l'ordinateur, vos propres installateurs et scripts PowerShell.
- **Préréglages** pour une catégorie ou pour toutes : **Recommandé Winhance** ou **Défaut Windows**.
- **Import** d'un fichier `.winhance`, `.xml`, `.bat` ou `.ps1` pour repartir de celui-ci : la page reconnaît le type toute seule. Pour les `.bat` et `.ps1`, seuls ceux créés avec WinHance Portable sont pris en charge, et ils ne contiennent pas les options propres à l'installation de Windows. Les commandes et scripts que la page ne sait pas afficher sont conservés, et vous pouvez décocher ceux dont vous ne voulez pas.
- **Détection des contradictions** : quand vous touchez **Télécharger**, avant le choix du format, la page cherche les choix qui se gênent, comme retirer Edge alors qu'aucun autre navigateur n'est coché. Elle les liste dans une seule fenêtre : cochez ceux à corriger, puis touchez **Continuer**.
- **Profils** : enregistrez plusieurs configurations dans votre navigateur.
- **Interface en français et en anglais**, choisie selon la langue de l'appareil.
- **Thèmes clair et sombre** qui suivent le réglage du système.

## Utilisation

1. Ouvrez [Winhance Portable](https://kevinr99089.github.io/Winhance-Portable/), ou une copie enregistrée de la page.
2. Choisissez une famille dans la barre du bas (**Logiciels**, **Optimiser**, **Personnaliser**, **Installer**), puis une catégorie dans les tuiles. Vous pouvez aussi utiliser la recherche, ou lancer le **Mode guidé** depuis le menu.
3. Faites vos choix :
   - **Applications Windows** : cochée = conservée, décochée = retirée.
   - **Fonctionnalités de Windows** : choisissez **Inchangé**, **Activer** ou **Retirer** dans la liste.
   - **Logiciels externes** : coché = installé, décoché = rien n'est installé.
   - **Réglages** : utilisez l'interrupteur ou choisissez une option dans la liste. Un repère bleu signale ce que vous avez modifié.
4. Ouvrez le **Menu** et touchez **Télécharger**. Si la page trouve des contradictions, cochez celles à corriger. Choisissez ensuite un format :

| Fichier | Quand l'utiliser | Comment |
| --- | --- | --- |
| `autounattend.xml` | Nouvelle installation de Windows | Placez-le à la racine de votre clé USB d'installation de Windows, puis démarrez le PC dessus |
| `WinHance-Apply.bat` (recommandé) | Windows déjà installé | Double-clic |
| `WinHance-Apply.ps1` | Windows déjà installé | Clic droit, puis exécuter avec PowerShell |

Les fichiers `.bat` et `.ps1` demandent les droits d'administrateur et une confirmation. Ils ignorent tout ce qui n'a de sens que pendant l'installation, comme les disques, les comptes, l'édition et les écrans de première configuration. Windows peut afficher un avertissement au lancement, car ils ne sont pas signés.

## Les catégories en un coup d'œil

| Famille | Catégories |
| --- | --- |
| Logiciels | Applications et fonctionnalités Windows, Logiciels externes |
| Optimiser | Confidentialité & Sécurité, Alimentation, Jeux et Performances, Mise à jour, Notifications, Son |
| Personnaliser | Thème Windows, Barre des tâches, Menu Démarrer, Explorateur, Menu contextuel, Heure, région et langue |
| Installer | Windows, Écrans, Compte, Disque, Ordinateur, Nettoyage, Programmes, Scripts |

## À savoir

> [!WARNING]
> Les options de disque de la famille **Installer** effacent tout le disque choisi, sans demander. Rien n'est effacé si vous ne les activez pas.

> [!IMPORTANT]
> Les mots de passe et les clés de produit sont écrits en clair dans le fichier généré. Ne le partagez pas.

- **Testez toujours dans une machine virtuelle avant un vrai PC.** Ces ajustements modifient des réglages profonds du système.
- Seuls les réglages que vous modifiez sont ajoutés au fichier, sauf quelques-uns dont la valeur d'origine dépend du PC, de la région ou de la version de Windows.
- **Défaut Windows** retire vos choix du fichier. Sur un PC déjà modifié, les fichiers `.bat` et `.ps1` ne remettent donc pas les valeurs d'origine.
- Par défaut, le XML sélectionne Windows Famille avec une clé générique, qui n'active pas Windows, et accepte le contrat de licence. Les deux se changent dans **Installer**.
- Les réglages utilisateur (HKCU) s'appliquent au **premier compte qui se connecte**, ou au compte qui lance le script.
- L'installation des logiciels externes demande une connexion Internet et App Installer (`winget`). Si vous l'avez retiré, la page vous propose de le conserver.
- La détection des contradictions ne connaît que les cas prévus dans la page, et elle ne lit pas vos propres scripts.

## Crédits

Winhance Portable s'inspire de [Winhance](https://github.com/memstechtips/Winhance) ([winhance.net](https://winhance.net/index.html)) de memstechtips, et en réutilise des parties. Certains réglages viennent de [WinUtil](https://github.com/ChrisTitusTech/winutil) de Chris Titus Tech. Il s'agit d'un projet indépendant, sans affiliation ni approbation des auteurs originaux ou de Microsoft.

Réalisé avec l'aide d'une IA (Claude). Conçu et dirigé par moi.

## Licence

Les parties originales de ce projet sont sous licence MIT. Les parties issues de Winhance restent sous [PolyForm Shield License 1.0.0](https://polyformproject.org/licenses/shield/1.0.0/), et celles issues de WinUtil sous sa licence MIT. Les détails sont dans [LICENCE.md](LICENCE.md).

## Avertissement

Cet outil est fourni tel quel, sans aucune garantie. Vous êtes responsable de la configuration que vous générez et de son test avant de l'utiliser.
