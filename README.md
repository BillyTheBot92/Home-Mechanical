# Home Mechanical

Application web progressive OBD2. Utiliser l'application depuis son adresse GitHub Pages en HTTPS pour que le service worker puisse installer les mises à jour.

## Première installation sur Android

1. Ouvrir `https://billythebot92.github.io/Home-Mechanical/` dans Chrome avec une connexion Internet.
2. Attendre que la page Home Mechanical s'affiche, puis choisir **Installer l'application** ou **Ajouter à l'écran d'accueil** dans le menu Chrome.
3. Supprimer l'ancien raccourci et ne plus ouvrir le fichier HTML téléchargé depuis `content://media/...` : cette copie locale ne peut pas être actualisée par le service worker.

Les nouvelles versions sont téléchargées depuis GitHub Pages. Elles s'activent à l'ouverture ou après avoir touché **Mettre à jour** dans l'application.

## Publication

Le service worker doit être servi depuis la même origine HTTPS que l'application. Après une mise à jour des fichiers sur la branche publiée, ouvrir l'application avec Internet et la relancer pour installer la nouvelle version.
