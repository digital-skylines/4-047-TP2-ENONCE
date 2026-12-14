# Vue.js - Développement : exercices du jour 2

Trois petits projets indépendants, un par notion du jour :

| TP | Notion | Projet |
|---|---|---|
| [TP 2.1](tp-2-1-pinia.md) | Pinia | Un compteur partagé entre deux composants |
| [TP 2.2](tp-2-2-router.md) | Vue Router | Un mini-site de quelques pages |
| [TP 2.3](tp-2-3-axios.md) | Axios | Un annuaire chargé depuis une API |

Chaque TP commence par un nouveau projet. Si un exercice ne fonctionne pas, le TP suivant repart de zéro.

Le HTML reste volontairement simple, sans CSS : on travaille Vue.

## Pour chaque TP

1. Créez le projet :

   ```powershell
   npm create vue@latest
   ```

   Donnez le nom indiqué dans le TP, et donnez les mêmes réponses qu'au TP 1.1 : aucune fonctionnalité, et ignorer le code d'exemple.

2. Installez les dépendances et lancez le projet :

   ```powershell
   cd nom-du-projet
   npm install
   npm run dev
   ```

3. Dans `src/App.vue`, supprimez le contenu d'exemple.

Astuce : avec un seul écran, placez VS Code sur une moitié (Windows + flèche gauche) et le navigateur sur l'autre (Windows + flèche droite).
