# LoginDock - Gestionnaire de connexions multi-comptes

[English](../README.md) | [中文](README_zh.md) | [Español](README_es.md) | [Deutsch](README_de.md) | [日本語](README_ja.md) | Français

Un gestionnaire de favoris pour les pages de connexion, qui sait qu’un site signifie souvent plusieurs comptes. Enregistrez la page une fois, gardez un profil par compte et ouvrez celui que vous voulez d’un clic. L’identifiant est saisi par LoginDock ; **le mot de passe est fourni par le gestionnaire de mots de passe de votre navigateur**. LoginDock ne voit, ne stocke et ne transmet jamais de mots de passe.

## Points clés

- **Une connexion, plusieurs profils** — une entrée GitHub peut contenir *Personnel*, *Travail* et *Client* côte à côte. Cliquer sur une entrée à plusieurs profils demande lequel ouvrir ; un clic plus tard, l’identifiant est dans le champ.
- **Enregistrement en un clic** — capturez la page de connexion depuis le popup, le menu contextuel ou avec `Alt+Shift+D`. Réenregistrer la même page alors qu’un autre compte est affiché crée ce compte comme nouveau profil.
- **Le panneau n’affiche que ce site** — il ne liste que les connexions enregistrées pour le site courant : une longue liste ne cache jamais celle que vous cherchez. La ligne de totaux en bas (ex. *6 connexions · 9 profils de compte*) ouvre **Toutes les connexions**, où vous cherchez, renommez et gérez les comptes.
- **Ouvrir et remplir** — ouvrir un profil écrit son identifiant dans le champ de compte et le focalise, pour que le menu des mots de passe enregistrés apparaisse aussi. Les champs de mot de passe ne sont jamais remplis, et le formulaire n’est jamais soumis à votre place.
- **Ouverture rapide depuis la barre d’adresse** — tapez `ld` + espace, puis un nom de site ou de profil.
- **Réutiliser les onglets ouverts** — facultatif : ouvrir une entrée recharge son onglet existant au lieu d’en créer un nouveau.
- **Export / import** — export JSON ; import depuis JSON, CSV (`url, username, label`), une liste d’URL ou un fichier HTML de favoris.
- **Pro : jusqu’à 2 000 connexions, 50 profils chacune** — bien au-delà des 5 × 1 gratuites, plus un import en masse affranchi des limites gratuites, la sélection automatique du compte dans la liste de mots de passe du navigateur, un clic sur « Je ne suis pas un robot » et la synchronisation entre appareils.
- **Pro : synchronisation entre appareils** — connexions et profils restent alignés via le stockage de synchronisation de votre compte navigateur. Des noms seulement, jamais de mots de passe, et les suppressions se propagent au lieu de revenir.
- **C’est toujours vous qui cliquez sur Se connecter.**

## Gratuit vs Pro

| | Gratuit | Pro |
|---|---|---|
| Connexions enregistrées | 5 | Jusqu’à 2 000 |
| Profils par connexion | 1 | Jusqu’à 50 |
| Ouverture + remplissage natif du navigateur | ✅ | ✅ |
| Barre d’adresse, enregistrement par clic droit, réutilisation d’onglet | ✅ | ✅ |
| Export JSON | ✅ | ✅ |
| Sélection automatique dans la liste de mots de passe | — | ✅ |
| Un clic sur « Je ne suis pas un robot » | — | ✅ |
| Import | Dans la limite gratuite | En masse, jusqu’aux mêmes plafonds |
| Synchronisation entre appareils (connexions + profils) | — | ✅ |

La version gratuite est un vrai outil, pas un essai : cinq connexions avec un compte chacune restent gratuites, et vos données sont toujours exportables. Une clé active deux navigateurs ; la retirer libère la place. La validation est limitée à ~toutes les 2 heures et fonctionne hors ligne avec la licence en cache. Seul un refus explicite du serveur de licences (401/403) retire Pro : une panne réseau ou une erreur serveur ne vous enferme jamais hors de vos propres données.

## Comment ça marche

1. Ouvrez une page de connexion et cliquez sur **Enregistrer la page de connexion actuelle** (ou clic droit → enregistrer, ou `Alt+Shift+D`).
2. Ouvrir une entrée, c’est un clic : l’accès aux sites est accordé à l’installation, donc aucune demande d’autorisation ne s’interpose. Ensuite la page s’ouvre et le champ de compte est focalisé.
3. LoginDock saisit l’identifiant du profil choisi ; le gestionnaire de mots de passe du navigateur propose le mot de passe enregistré correspondant.
4. Vérifiez les champs et cliquez vous-même sur **Se connecter**.

## Confidentialité

- Les mots de passe restent dans le gestionnaire de mots de passe du navigateur. LoginDock n’écrit que l’**identifiant** du profil choisi et indique si le champ a été rempli. Il ne lit, ne stocke et ne saisit aucun mot de passe, et ne pilote le navigateur via le débogueur que pendant les secondes de la sélection Pro, avec de vrais événements souris et clavier, jamais sur le champ du mot de passe.
- Les connexions et les réglages vivent dans `chrome.storage.local`. Aucune analyse, aucune télémétrie.
- Un champ de « mot de passe révélé » (un `type=text` dont le nom contient `password`) est traité comme un champ de mot de passe, jamais comme un champ de compte : il ne peut donc pas être capturé par erreur.
- Les URL sont normalisées avant stockage : les identifiants `user:pass@`, les paramètres de session ou de jeton et les ancres sont retirés. Les fragments de route SPA comme `#/login` sont conservés, car c’est là que se trouve la page de connexion.
- La synchronisation Pro facultative n’envoie **que les connexions et les profils** (titre, URL, icône, libellés et identifiants des comptes) via le stockage de synchronisation de votre compte navigateur, le même canal que Chrome/Edge utilisent pour les favoris. Les mots de passe n’entrent jamais dans le stockage, donc ils ne sont jamais synchronisés. Désactiver la synchronisation l’arrête et laisse la copie cloud intacte ; **Supprimer la copie cloud** la retire explicitement.
- Les requêtes réseau servent uniquement à l’activation et à la validation de la licence auprès de `api.annmax1983.com`.

## Autorisations

| Autorisation | Pourquoi |
|---|---|
| `storage` | Connexions, profils, réglages et état de licence en local ; la synchronisation Pro utilise le stockage de synchronisation du navigateur |
| `contextMenus` | L’action « Enregistrer cette page de connexion » du clic droit |
| `scripting` + `activeTab` | Injecter le script d’aide dans la page que vous enregistrez et dans une page ouverte depuis une entrée |
| `debugger` (Pro) | Ouvrir la liste de mots de passe du navigateur, envoyer de vraies touches et cocher la case robot ; connecté uniquement pendant la sélection, puis coupé aussitôt |
| Accès aux pages (accordé à l’installation) | Accordé à l’installation pour qu’un clic ne demande jamais rien ; restreignable par site dans `chrome://extensions` quand vous voulez |

Pas d’autorisation `tabs` ; l’accès aux pages couvre uniquement http(s), jamais `file://` ni les pages internes du navigateur. `debugger` est déclaré, mais ne se connecte que pendant les secondes de la sélection Pro, puis se déconnecte aussitôt. Pas de content script déclaratif non plus : rien ne s’exécute sur une page avant que vous n’enregistriez une de ses URL ou n’ouvriez une entrée qui y mène.

## Navigateurs pris en charge

Chrome et Edge (Manifest V3, Chrome 116+), plus une version Firefox distincte (140+) sur Firefox Add-ons. Les deux partagent le même format d’entrées : un export JSON de l’une s’importe dans l’autre. Les deux fonctions qui reposent sur les entrées de confiance de Chrome — sélection automatique du compte et clic sur la case de vérification — n’existent que sur Chrome/Edge ; sous Firefox, vous choisissez le compte dans la liste du navigateur.

## Développement

```bash
npm install        # dépendance de développement uniquement : terser
npm test           # node --test (fonctions pures + mocks de la couche messages)
npm run build      # minifier + zipper → publish/logindock-v{version}.zip
npm run icons      # régénérer icons/*.png (et assets/icon-master.png)
```

Chargez la racine du dépôt comme extension non empaquetée dans `chrome://extensions` avec le mode développeur activé.

## Format de stockage

Les entrées sont stockées sous `ld_entries` en schéma v2 :

```js
{
  id, url, title, favicon,
  accounts: [{ id, username, label, slot, added, lastUsed, updatedAt, deletedAt }],
  defaultAccountId, added, updatedAt, lastUsed, deletedAt
}
```

Les enregistrements v1 (`username` + `accountIndex` sur l’entrée) sont migrés à la première lecture vers une entrée à un seul profil, pour qu’une mise à jour ne perde jamais un identifiant mémorisé. Les suppressions sont des pierres tombales (`deletedAt`) conservées 90 jours afin de se propager par la synchronisation au lieu d’être renvoyées par un autre appareil.

## Liens

- Site : https://annmax1983.com
- Code source : https://gitee.com/annmax1983/LoginDock
- Licence et tarifs : https://annmax1983.com/checkout?plugin=logindock
