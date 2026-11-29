# Nôtre Marché

*Trouve près de chez toi. Achète auprès des tiens.*

Prototype web mobile-first pour la Côte d’Ivoire : trouver des vendeurs proches, comparer les prix en FCFA, contacter par WhatsApp ou appel. Toutes les données et tous les numéros sont **fictifs**.

Lien final : `https://TON_NOM_GITHUB.github.io/notre-marche/`

## Contenu
- `index.html` : toute l’application (HTML, CSS, JavaScript, sans compilation)
- `manifest.webmanifest`, `sw.js`, `icons/` : installation Android (PWA) et cache de base
- `.github/workflows/deploy.yml` : déploiement automatique depuis `main`

Les routes utilisent le `#` (`#recherche`, `#vendeur-3`, `#favoris`, `#profil`, `#vendre`, `#admin`, `#aide`). Elles fonctionnent donc après actualisation sur GitHub Pages, et le chemin de base `/notre-marche/` n’a pas besoin d’être configuré : tous les chemins sont relatifs.

## Publier sur GitHub Pages
1. Crée un compte sur https://github.com (« Sign up »).
2. Crée un dépôt public nommé exactement `notre-marche` (« New repository »).
3. Envoie le code dans la branche `main` :
   - Simple : dans le dépôt, « Add file » > « Upload files », glisse tout le contenu du dossier (y compris le dossier `.github`), puis « Commit changes ».
   - Ou en ligne de commande :
     ```
     git init && git add . && git commit -m "Première version"
     git branch -M main
     git remote add origin https://github.com/TON_NOM_GITHUB/notre-marche.git
     git push -u origin main
     ```
4. Active Pages si besoin : « Settings » > « Pages » > « Source » = **GitHub Actions**.
5. Ouvre l’onglet « Actions » et attends la coche verte (1 à 2 minutes).
6. Ouvre `https://TON_NOM_GITHUB.github.io/notre-marche/` dans Google Chrome.
7. Installe l’application sur Android : menu Chrome (⋮) > « Installer l’application » ou « Ajouter à l’écran d’accueil ». L’installation est facultative.

**Remplacer `TON_NOM_GITHUB`** : par ton nom d’utilisateur GitHub, dans les commandes et dans le lien ci-dessus. Aucun fichier du code ne le contient.

## Limites de GitHub Pages
GitHub Pages héberge seulement le frontend (fichiers statiques). Ici, les données restent dans le navigateur de chaque personne (localStorage) : un vendeur inscrit sur un téléphone n’apparaît pas sur un autre. Le « compte vendeur » et l’« administrateur » sont des démonstrations, sans sécurité réelle.

## Vers la production
1. Backend séparé (API REST ou tRPC) avec base PostgreSQL ou MySQL.
2. Authentification par téléphone (SMS/OTP) ou e-mail ; rôles vendeur et administrateur côté serveur.
3. Validation réelle des vendeurs, signalements et journal d’audit.
4. Remplacer le localStorage par des appels API (les données sont déjà séparées de l’affichage dans le code : `seed()` et l’état `S`).
5. Photos des produits, notifications, mises à jour en temps réel.
6. Mobile Money via un prestataire agréé, avec clés secrètes uniquement côté serveur.
7. Migration vers React, TypeScript, Vite et Tailwind si l’équipe le souhaite.
