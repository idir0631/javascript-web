# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Nature du projet

Code source associé au cours OpenClassrooms « Créez des pages web interactives avec JavaScript ». Ce sont des pages HTML statiques accompagnées de JavaScript côté navigateur. Il n'y a ni `package.json`, ni étape de build, ni linter, ni tests automatisés.

## Exécuter le code

Ouvrir un fichier `chapitre_N/html/*.html` dans un navigateur et lire la sortie dans la console des outils de développement (une grande partie des exemples n'affiche rien d'autre que des `console.log`).

Pour les chapitres 8 à 10 (requêtes HTTP), servir les pages en HTTP plutôt qu'en `file://` :

```bash
python3 -m http.server 8000
```

puis ouvrir par exemple `http://localhost:8000/chapitre_9/html/github.html`.

Dépendances externes de ces chapitres, absentes de ce dépôt :
- `http://localhost/javascript-web-srv/...` : projet serveur séparé (fichiers `data/*.json|txt`, scripts PHP `post_form.php`, `post_json.php`) qu'il faut servir soi-même sous ce chemin.
- `https://oc-jswebsrv.herokuapp.com/...` et `api.wunderground.com` : services distants du cours, qui peuvent ne plus répondre.

## Structure

Chaque `chapitre_N/` (plan détaillé dans `README.md`) contient `html/`, `js/` et, si besoin, `css/` et `images/`. Les fichiers vont par paires de même nom : `html/X.html` charge `../js/X.js` (et `../css/X.css`) via des chemins relatifs, le `<script>` étant placé en fin de `<body>` pour que le DOM soit déjà construit (pas de `DOMContentLoaded`).

- `cours.html` / `cours.js` : exemples suivis pas à pas dans le texte du chapitre.
- Les autres paires sont des exercices ; le fichier JS commence par un commentaire `/* Exercice : <titre> */`.

`ajax.js` (chapitres 8, 9 et 10) n'est pas partagé : il est recopié dans chaque chapitre et définit des fonctions globales (`ajaxGet(url, callback)`, plus `ajaxPost(url, data, callback, isJson)` à partir du chapitre 10). Les pages le chargent avant leur propre script. Une modification de ces fonctions doit être reportée dans chaque copie concernée.

## Conventions de code

Le code reste volontairement au niveau du cours ; garder ce style pour toute modification :
- JavaScript ES5 : `var`, fonctions anonymes `function () {}` en callback, `XMLHttpRequest` (pas de `let`/`const`, de fonctions fléchées, de `fetch`, de modules ni de bibliothèques).
- Identifiants, commentaires et textes affichés en français.
- Les variables contenant un élément du DOM prennent le suffixe `Elt` (`titreElt`, `boutonElt`), et `Elts` pour une collection (`paragraphesElts`).
- Indentation de 4 espaces, chaînes entre guillemets doubles.
