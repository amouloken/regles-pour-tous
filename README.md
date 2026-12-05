# Règles pour Tous

Site de la campagne étudiante de sensibilisation à la précarité menstruelle. Le dossier contient la version publique pour GitHub Pages.

## Mise en ligne

Déposer `index.html`, `contenu.json` et `.nojekyll` à la racine du dépôt. Dans **Settings → Pages**, sélectionner **Deploy from a branch**, puis **main** et **/ (root)**. Activer **Discussions** dans **Settings → General → Features**. Le lien du forum pointe vers `amouloken/regles-pour-tous`.

## Gestion de la campagne

L’accès en écriture au dépôt sert de compte de gestion. Réserver ces droits à l’équipe qui publie. Le site public lit le contenu publié depuis `contenu.json`.

Déposer les photos approuvées dans le dossier `photos/` sur GitHub. Utiliser des noms simples, par exemple `photos/stand-novembre.jpg`. Ajouter une entrée dans `contenu.json` pour indiquer l’album et la légende.

```json
[
  {
    "kind": "photo",
    "album": "stands",
    "title": "Stand de sensibilisation",
    "body": "Présentation de protections menstruelles sur le stand.",
    "image": "photos/stand-novembre.jpg",
    "published": true
  }
]
```

Les albums possibles sont `stands`, `collectes`, `ateliers`, `equipe` et `autres`. Pour une actualité ou un témoignage, choisir respectivement `event` ou `comment` et renseigner `title`, `body` et `published`. Conserver les brouillons, les photos sans accord de diffusion et les coordonnées personnelles en dehors du dépôt public.

## Forum

GitHub Discussions héberge les échanges. Les visiteurs peuvent lire les discussions publiques et les membres connectés peuvent créer des sujets ou répondre. L’équipe peut épingler une charte et modérer les sujets dans GitHub.
