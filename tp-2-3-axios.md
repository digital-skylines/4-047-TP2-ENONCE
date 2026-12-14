# TP 2.3 : Axios, un annuaire

**Objectif :** afficher une liste d'utilisateurs chargée depuis une API, avec un message pendant le chargement et un message en cas d'erreur.

Projet : `annuaire`

L'API utilisée est JSONPlaceholder, une API de démonstration publique. Ouvrez https://jsonplaceholder.typicode.com/users dans le navigateur pour voir les données qu'elle renvoie.

## Exercice 1 : charger la liste

**Vous devez voir :** un titre « Annuaire » et la liste des 10 utilisateurs de l'API, sous la forme « Leanne Graham - Sincere@april.biz ».

1. Installez Axios :

   ```powershell
   npm install axios
   ```

2. À la racine du projet, à côté de `package.json`, créez le fichier `.env` avec la variable :

   ```
   VITE_API_URL=https://jsonplaceholder.typicode.com
   ```

   Relancez `npm run dev` : le fichier `.env` n'est lu qu'au démarrage.

3. Créez `src/services/api.js` : une instance Axios créée avec `axios.create()`, dont la `baseURL` est `import.meta.env.VITE_API_URL`. Exportez-la par défaut.

4. Dans `App.vue` :
   - un state `users`, qui est un tableau vide au départ ;
   - une fonction `async` `fetchUsers()`, qui appelle `api.get('/users')` et place `response.data` dans `users` ;
   - un appel à `fetchUsers()` dans `onMounted` ;
   - un `<h1>` « Annuaire » et une liste `<ul>` avec, pour chaque utilisateur, son `name` et son `email`.

## Exercice 2 : le chargement et les erreurs

**Vous devez voir :** « Chargement… » pendant une fraction de seconde, puis la liste. Si l'API ne répond pas, « Impossible de charger les utilisateurs. » à la place de la liste.

1. Ajoutez deux states : `loading` (`false` au départ) et `error` (texte vide au départ).
2. Dans `fetchUsers()` :
   - au début, passez `loading` à `true` et videz `error` ;
   - placez l'appel à l'API dans un bloc `try` ;
   - dans le `catch`, placez le message « Impossible de charger les utilisateurs. » dans `error` ;
   - dans le `finally`, repassez `loading` à `false`.
3. Dans le gabarit, affichez « Chargement… » si `loading` est vrai, sinon le message d'erreur s'il y en a un, sinon la liste (`v-if`, `v-else-if`, `v-else`).

**Testez l'erreur :** dans `.env`, ajoutez une faute dans l'adresse (par exemple `jsonplaceholderr`), relancez `npm run dev` : le message d'erreur doit s'afficher. Corrigez ensuite l'adresse.

Pour voir le message de chargement plus longtemps : outils de développement (F12), onglet Réseau, limitation « 3G lente ».

## Pour aller plus loin

Ajoutez un bouton « Voir » à côté de chaque utilisateur. Au clic, appelez `api.get('/users/' + id)` et affichez sous la liste le nom de l'utilisateur dans un `<h2>`, puis son téléphone (`phone`), sa ville (`address.city`) et son entreprise (`company.name`).
