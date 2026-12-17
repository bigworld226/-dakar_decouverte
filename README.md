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

La page d’accueil présente le projet et met en avant quelques lieux. Le menu donne accès au formulaire de proposition.

![Capture de la page d’accueil](captures/accueil.png)

## Liste des lieux

La page des lieux présente les lieux disponibles sous forme de cartes, avec un lien vers la fiche de chacun.

![Capture de la liste des lieux](captures/lieux.png)

## Fiche — Grande Mosquée Massalikoul Djinane

![Capture de la fiche de la Grande Mosquée Massalikoul Djinane](captures/lieu-mosquee.png)

## Fiche — Monument de la Renaissance africaine

![Capture de la fiche du Monument de la Renaissance africaine](captures/lieu-renaissance.png)

## Fiche — Lac Rose

![Capture de la fiche du Lac Rose](captures/lieu-lac-rose.png)

## Fiche — Place de l’Indépendance

![Capture de la fiche de la Place de l’Indépendance](captures/lieu-independance.png)

## Fiche — Île de Gorée

![Capture de la fiche de l’île de Gorée](captures/lieu-goree.png)

## Fiche — Village des Arts de Dakar

![Capture de la fiche du Village des Arts de Dakar](captures/lieu-village-arts.png)

## Proposition d’un lieu

Le formulaire demande le nom, la catégorie, l’adresse ou la zone, une description, une adresse d’image facultative et les horaires ou une indication à leur sujet.

![Capture du formulaire de proposition d’un lieu](captures/proposer-lieu.png)

