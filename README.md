# Cap Résident V4 — PWA

## GitHub Pages
1. Créer un dépôt public `cap-resident` (le code sera public ; aucune progression personnelle n’est incluse).
2. Décompresser le ZIP et déposer son contenu à la racine du dépôt, sur `main`.
3. Settings → Pages → Deploy from a branch → main / (root) → Save.
4. Ouvrir l’URL affichée par GitHub Pages dans Safari. Partager → Ajouter à l’écran d’accueil.
5. Attendre la confirmation du mode hors connexion, puis tester en mode avion.

## Sauvegarde
Exporter le JSON depuis la V3 et le restaurer dans la V4. Les données sont locales au navigateur/application et ne sont pas synchronisées. Utiliser Partager / Enregistrer dans Fichiers sur iPhone pour créer une copie dans iCloud Drive. L’import remplace la progression.

## Test local
`python -m http.server 8000` dans ce dossier puis ouvrir `http://localhost:8000`. L’ouverture directe de index.html ne permet pas l’installation PWA.

Les questions et corrigés de V3 ont été conservés, sans nouvelle validation pédagogique.
