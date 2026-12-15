# Dakar Découverte

Dakar Découverte est un petit site de découverte de lieux à Dakar et dans ses environs. Le projet utilise HTML et Tailwind CSS.

## Lancer l’application

1. Installer [Node.js](https://nodejs.org/) si nécessaire.
2. À la racine du projet, installer les dépendances :

   ```bash
   npm install
   ```

3. Générer le fichier CSS Tailwind :

   ```bash
   npx tailwindcss -i input.css -o output.css
   ```

4. Ouvrir `index.html` dans un navigateur. La page des lieux est accessible depuis le menu ou directement avec `lieux.html`.

Pour régénérer automatiquement le CSS pendant les modifications, lancer :

```bash
npx tailwindcss -i input.css -o output.css --watch
```

## Page d’accueil

La page d’accueil présente le projet, met en avant quelques lieux et donne accès au formulaire de proposition.

![Capture de la page d’accueil](captures/accueil.png)

## Liste des lieux

La page des lieux présente six exemples sous forme de cartes, avec des liens vers leurs fiches détaillées.

![Capture de la liste des lieux](captures/lieux.png)

