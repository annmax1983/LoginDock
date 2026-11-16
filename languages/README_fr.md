# LoginDock - Pages de connexion en un clic

[English](../README.md) | [中文](README_zh.md) | [Español](README_es.md) | [Deutsch](README_de.md) | [日本語](README_ja.md) | Français

Un gestionnaire de favoris pour pages de connexion. Enregistrez n'importe quelle page de connexion en un clic et, à l'ouverture, laissez **le gestionnaire de mots de passe du navigateur** remplir les identifiants. LoginDock ne voit, ne stocke et ne transmet jamais vos mots de passe.

## Points forts

- **Enregistrement en un clic** —— capture la page de connexion actuelle (titre, icône, URL) dans votre liste d'entrées, depuis le popup, le menu clic droit ou avec Alt+Shift+D.
- **Ouvrir et remplir** —— à l'ouverture d'une entrée, le champ identifiant reçoit le focus et le menu des mots de passe enregistrés du navigateur apparaît ; les sites à compte unique se remplissent généralement au chargement.
- **Ouverture rapide via la barre d'adresse** —— tapez `ld` + espace, puis un nom de site.
- **Réutiliser l'onglet ouvert** —— facultatif : à l'ouverture d'une entrée, son onglet existant est rechargé au lieu d'en ouvrir un nouveau.
- **Export / import** —— sauvegardez vos entrées en JSON et restaurez-les sur n'importe quel navigateur (gratuit).
- **Pro : sélection automatique du compte** —— souris et clavier simulés choisissent votre compte dans le menu natif (Chrome/Edge, l'autorisation de débogueur est déclarée à l'installation). Avec calibration par relecture : l'identifiant choisi est vérifié, et la position suivante est essayée si l'ordre du menu a changé.
- **Pro : clic de vérification humaine** —— un clic best-effort sur les cases « Je ne suis pas un robot ». Ne résout jamais les CAPTCHA visuels.
- **Pro : synchronisation entre appareils** —— les entrées restent identiques entre appareils via le stockage de synchronisation de votre compte navigateur. Entrées uniquement — jamais de mots de passe.
- **Connexion : c'est vous qui cliquez** —— LoginDock ne soumet jamais le formulaire à votre place.
- **Mémoire de compte** —— retient le dernier identifiant rempli pour chaque entrée.

## Gratuit vs Pro

| | Gratuit | Pro |
|---|---|---|
| Entrées enregistrées | 5 | Illimitées |
| Ouverture + remplissage natif | ✅ | ✅ |
| Barre d'adresse / clic droit / réutilisation d'onglet | ✅ | ✅ |
| Export & import JSON | ✅ | ✅ |
| Sélection automatique du compte (avec calibration) | — | ✅ |
| Clic sur la case de vérification | — | ✅ |
| Synchronisation des entrées entre appareils | — | ✅ |

Une clé de licence active deux navigateurs. Retirer la licence libère la place. La validation est limitée à ~toutes les 2 heures et fonctionne hors ligne avec la licence en cache ; un échec de validation ne verrouille jamais les fonctions.

## Fonctionnement

1. Ouvrez une page de connexion et cliquez sur **Enregistrer la page de connexion** dans le popup.
2. Plus tard, cliquez sur l'entrée. LoginDock ouvre la page et place le focus sur le champ de connexion.
3. Le gestionnaire de mots de passe du navigateur propose vos comptes enregistrés (ou les remplit automatiquement).
4. Avec la sélection auto Pro activée, LoginDock choisit le compte à la position configurée (modifier l'entrée → position du compte), relit l'identifiant rempli et essaie la position suivante s'il ne correspond pas au compte mémorisé.
5. Vérifiez les champs remplis et cliquez vous-même sur **Connexion**.

## Confidentialité

- Les mots de passe restent dans le gestionnaire du navigateur. LoginDock ne relit que l'**identifiant** (pour mémoriser votre dernier compte) et le succès du remplissage.
- Entrées et paramètres vivent dans `chrome.storage.local`. Aucune analyse, aucune télémétrie.
- La synchronisation Pro facultative ne téléverse que **les entrées** (titre, URL, icône, identifiant mémorisé) via le stockage de synchronisation de votre compte navigateur — le même canal que Chrome/Edge utilisent pour les favoris. Les mots de passe n'entrent jamais dans le stockage, donc ne sont jamais synchronisés. Désactiver la synchronisation supprime la copie dans le cloud.
- Seules requêtes réseau : activation/validation de licence vers `api.annmax1983.com`.

## Autorisations

| Autorisation | Raison |
|---|---|
| `storage` | Enregistrer entrées, paramètres et état de licence localement ; la synchronisation Pro utilise le stockage de synchronisation du navigateur |
| `contextMenus` | L'action clic droit « Enregistrer cette page de connexion dans LoginDock » |
| `scripting` + `activeTab` | Injecter le script d’assistance dans la page que vous enregistrez et dans celle ouverte depuis une entrée |
| Accès par site (facultatif) | Demandé site par site, à la première ouverture d’une entrée ; jamais d’accès à tous les sites |
| `debugger` | La sélection auto et le clic de vérification Pro exigent de vrais événements d'entrée, que seule l'interface de débogage du navigateur fournit. Déclarée à l'installation ; attachée à un seul onglet pendant la sélection puis détachée aussitôt, avec une brève bannière « débogage » entre-temps. Chrome/Edge uniquement. |

## Navigateurs pris en charge

Chrome et Edge (Manifest V3, Chrome 116+). Support Firefox prévu ; les fonctions de débogueur sont Chromium-only par conception.

## Développement

```bash
npm install        # dev uniquement : terser
npm test           # node --test (logique + mocks de la couche messages)
npm run build      # minification + zip → publish/logindock-v{version}.zip
```

Chargez la racine du dépôt comme extension non empaquetée (`chrome://extensions` → mode développeur) pour l'essayer.

## Liens

- Site : https://annmax1983.com
- Licence et tarifs : https://annmax1983.com/checkout?plugin=logindock