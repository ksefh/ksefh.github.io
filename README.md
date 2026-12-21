# Portfolio – Nestor Guibentif

Microtechnique et robotique, EPFL. Le site tient dans `index.html`, avec les images dans `media/` et les polices dans `fonts/`. Il est publié avec GitHub Pages : chaque *Commit changes* le remet en ligne en une ou deux minutes.

## Modifier un texte

1. Ouvrir `index.html` et cliquer sur le crayon (*Edit this file*).
2. Chercher la phrase avec Ctrl+F, en tapant trois ou quatre mots sans ponctuation ni apostrophe. Le fichier contient des espaces insécables avant « : » et des apostrophes typographiques (’), qu’une recherche avec une espace normale ou ' ne trouve pas.
3. Chaque texte existe deux fois, côte à côte : `<span class="fr">…</span>` pour le français et `<span class="en" lang="en">…</span>` pour l’anglais. Modifier les deux. Un texte écrit sans ces balises s’affiche dans les deux langues.
4. Valider avec *Commit changes*.

Les projets sont séparés par des repères comme `<!-- ============ THYMIO ============ -->`.

## Ajouter une photo ou une vidéo

1. Ouvrir le dossier `media`, puis *Add file* › *Upload files*. Une photo d’environ 1600 pixels de large suffit et garde la page légère. Une vidéo doit être en `.mp4` et peser moins de 25 Mo pour passer par le navigateur.
2. Dans `index.html`, chercher « Pour ajouter une photo » : ce commentaire contient trois blocs prêts à copier (une photo, deux photos côte à côte, une vidéo).
3. Coller le bloc dans la section du projet, par exemple juste avant son `</section>`, puis remplacer le nom du fichier, sa largeur et sa hauteur en pixels (sous Windows : clic droit › Propriétés › Détails), le texte `alt` et les légendes.

## Ajouter un projet

1. Copier une section entière, de son repère `<!-- ===== … ===== -->` jusqu’à `</section>`, et la coller à l’endroit voulu.
2. Changer son `id="…"` (un mot, sans espace ni accent), ses textes et ses images. La couleur de fond dépend de la classe de la section : `band` pour le blanc, `band blue`, `band yellow`, `band orange` ou `band black`.
3. Ajouter son lien dans l’en-tête : copier une ligne `<a href="#…">` du bloc `<nav>`, mettre le nouvel `id` après le `#`, puis changer le titre (entre `<b>` et `</b>`) et la description.
4. Mettre à jour la phrase « Voici six projets » sous le nom, et la description en haut du fichier (`<meta name="description">`), qui liste les projets.

## Autres réglages

- **Couleurs** : en haut du fichier, sur la ligne qui commence par `:root{`, les valeurs `--blue`, `--yellow`, `--orange` et `--black`.
- **Contact** : chercher « CONTACT » ; une ligne est prête pour l’e-mail et les liens.

## Vérifier avant de publier

Pour un changement plus long, travailler sur une copie du dossier : un double-clic sur `index.html` l’ouvre dans le navigateur, même sans internet. Envoyer ensuite le fichier modifié avec *Add file* › *Upload files* : il remplace l’ancien.
