# Sorted

Sorted est une app native pour Mac qui rassemble tous vos dépôts GitHub, de plusieurs comptes
et organisations, au même endroit. Elle regroupe plusieurs dépôts en un projet (par exemple le
code d'une app et le dépôt de son site), affiche pour chacun l'état du site, la dernière
version publiée, les pull requests et les issues ouvertes, et permet de modifier description,
adresse du site et topics sans ouvrir github.com. Favoris, recherche, filtres, notes en
tableau, fil d'activité et notifications. Sans compte sur un serveur de Sorted, sans
publicité, sans pisteur.

**Site : https://feltrincyril.github.io/Sorted-releases/**

Ce dépôt sert à distribuer l'application : les images disque (Releases) et le site. Il ne
contient aucune ligne du code de l'app.

## Télécharger

Aucune version n'est publiée pour l'instant : la première arrive bientôt. Elle apparaîtra sur
la page des [Releases](https://github.com/FELTRINCyril/Sorted-releases/releases), fichier
`Sorted-<version>.dmg`, et le site affichera alors de lui-même son bouton de téléchargement.

Sorted exige macOS 26 ou plus récent, sur un Mac Apple Silicon ou Intel.

## Installer

Sorted n'est pas sur le Mac App Store : il se télécharge ici, en image disque.

1. Ouvrez l'image disque téléchargée.
2. Faites glisser Sorted sur le dossier Applications, puis éjectez l'image disque.
3. Ouvrez Sorted et connectez votre compte GitHub : Sorted affiche un code, à saisir sur
   github.com. Choisissez ensuite les comptes et organisations dont Sorted peut voir les
   dépôts.

Sorted est signé par son développeur et validé par Apple (notarisé) : aucun réglage de sécurité
à modifier.

## Ce que Sorted peut faire sur GitHub

Sorted se connecte par une app GitHub nommée "Sorted for repos". Il ne demande jamais l'accès
en écriture à votre code, et ne peut ni supprimer, ni renommer, ni transférer un dépôt, ni
changer sa visibilité. Les favoris, les projets, les notes et les dépôts masqués n'existent
que dans l'app : ils ne sont jamais écrits sur GitHub. Les jetons d'accès sont rangés dans le
Trousseau de macOS.

## Mises à jour

Téléchargez l'image disque de la nouvelle version et remplacez Sorted dans le dossier
Applications, comme la première fois. Vos projets, vos notes et vos réglages sont gardés.

## Retours

Les retours passent par les issues de ce dépôt :

- [Signaler un problème](https://github.com/FELTRINCyril/Sorted-releases/issues/new?template=probleme.yml)
- [Proposer une idée ou une amélioration](https://github.com/FELTRINCyril/Sorted-releases/issues/new?template=idee.yml)
- [Poser une question](https://github.com/FELTRINCyril/Sorted-releases/issues/new?template=question.yml)

**Les issues sont publiques.** Sorted affiche vos dépôts GitHub : n'y mettez jamais de jeton
d'accès ni de mot de passe, ni le nom d'un dépôt privé ou d'un projet que vous ne voulez pas
rendre public, même dans une capture d'écran.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html`, `versions.html`, `assets/` | Le site (GitHub Pages, branche `main`, racine) et sa page des versions. |
| `assets/captures/` | Captures de l'app, faites avec des données de démonstration. |
| `.github/ISSUE_TEMPLATE/` | Formulaires des issues. |
| Releases | Un fichier `Sorted-<version>.dmg` par version (release marquée `v<version>`), avec ses notes (Markdown) dans la description de la release. |

Tant qu'aucune version n'est publiée, le site affiche "Bientôt disponible". Dès qu'une release
contient un fichier `Sorted-<version>.dmg`, les boutons de téléchargement et la page des
versions s'affichent d'eux-mêmes, sans modifier le site.

Les liens vers `assets/css/site.css` et `assets/js/*.js` portent un numéro `?v=AAAAMMJJ` : à
changer dans `index.html` et `versions.html` à chaque modification de ces fichiers, sinon un
visiteur peut garder l'ancienne version en cache.
