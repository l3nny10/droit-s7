# Droit S7 — Révisions

Appli de révision du cours de droit (ENISE 4GCA, S7) : fiches par chapitre, 253 QCM, entraînement avec répétition espacée, examens blancs à points négatifs et suivi des scores.

## Contenu

- `index.html` : l'appli complète (questions, fiches, code)
- `manifest.webmanifest`, `sw.js`, `icons/` : pour l'installer comme une appli sur téléphone et l'utiliser hors connexion

## Mise en ligne avec GitHub Pages

1. Crée un dépôt public (par ex. `droit-s7`).
2. Dépose tous les fichiers de ce dossier à la racine du dépôt (bouton « Add file » → « Upload files »).
3. Va dans Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)` → Save.
4. Au bout d'une minute, l'appli est disponible à `https://<ton-pseudo>.github.io/droit-s7/`.

## Sur le téléphone

- iPhone (Safari) : Partager → « Sur l'écran d'accueil »
- Android (Chrome) : menu ⋮ → « Installer l'application »

Les scores sont enregistrés dans le navigateur du téléphone (localStorage) : ils restent tant que tu n'effaces pas les données du site.

## Modifier les questions

Les questions sont dans `index.html`, dans le tableau `Q`, au format :

```js
[chapitre, "Question ?", ["Bonne réponse", "Fausse 1", "Fausse 2", "Fausse 3"], "Explication"],
```

La bonne réponse est toujours en premier dans le code ; l'ordre est mélangé à l'affichage.
