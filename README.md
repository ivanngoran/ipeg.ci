# ipeg.ci

Site vitrine d'IPEG, Ivoire Prestige Empire Group, à Yamoussoukro.

Site statique : HTML, CSS et JavaScript dans `index.html`, sans dépendance ni étape de compilation.

## Voir le site en local

```sh
npx serve .
```

## Contenu

- `index.html` : la page d'accueil, le portfolio (`#portfolio`) et le formulaire de devis
- `assets/` : logos, favicon et polices (Archivo et Source Sans 3, licence OFL)
- `photos/` : photos du portfolio, en grand format et en vignette (`-p`)

## Modifier

- **Téléphone et e-mail** : chercher `2250173303050`, `01 73 30 30 50` et `contact@ipeg.ci` dans `index.html`.
- **Ajouter une photo** : déposer les deux fichiers dans `photos/`, ajouter un bouton dans `.mur` et une entrée à la fin de la liste `PH` du script. `data-ph` est la position de la photo dans cette liste. Mettre à jour les compteurs des filtres.

Le formulaire n'envoie rien à un serveur : il prépare un message WhatsApp ou e-mail.
