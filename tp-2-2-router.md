# TP 2.2 : Vue Router, un mini-site

**Objectif :** créer un site de plusieurs pages, avec une navigation, une page détail et une page 404.

Projet : `mini-site`

## Exercice 1 : deux pages et la page 404

**Vous devez voir :** en haut, les liens « Accueil » et « À propos ». Un clic sur un lien change la page sans recharger le navigateur, et l'adresse change (`/` et `/a-propos`). Une adresse inconnue, par exemple `/test`, affiche « Page introuvable ».

1. Installez Vue Router :

   ```powershell
   npm install vue-router
   ```

2. Créez les pages dans `src/pages/` :
   - `HomePage.vue` : un `<h1>` « Accueil » et un `<p>` « Bienvenue sur le mini-site. » ;
   - `AboutPage.vue` : un `<h1>` « À propos » et un `<p>` « Ce site a été créé avec Vue Router. » ;
   - `NotFoundPage.vue` : un `<h1>` « Page introuvable » et un lien « Retour à l'accueil ».

3. Créez `src/router/index.js` avec `createRouter` et `createWebHistory`, et trois routes :

   | Adresse | Nom | Page |
   |---|---|---|
   | `/` | `home` | `HomePage` |
   | `/a-propos` | `about` | `AboutPage` |
   | toutes les autres | `not-found` | `NotFoundPage` |

   La route 404 utilise le chemin `/:pathMatch(.*)*` et doit être la dernière.

4. Dans `src/main.js`, installez le routeur avec `use(router)`, avant `mount()`.

5. Dans `App.vue`, affichez une `<nav>` avec les deux `RouterLink` (utilisez le nom des routes), puis `<RouterView />`.

## Exercice 2 : une liste et une page détail

**Vous devez voir :** un lien « Livres » dans la navigation. La page `/livres` affiche la liste des titres. Un clic sur un titre ouvre `/livres/1`, `/livres/2`… avec le titre et l'auteur du livre. Un bouton « Retour à la liste » ramène à `/livres`. L'adresse `/livres/9` affiche « Ce livre n'existe pas. »

1. Créez `src/data/books.js`, qui exporte un tableau `books` de trois livres. Chaque livre a un `id` (1, 2, 3), un `title` et un `author`.

2. Créez `src/pages/BooksPage.vue` : un `<h1>` « Livres » et une liste `<ul>`. Chaque titre est un `RouterLink` vers la route `book-detail`, avec l'`id` du livre en paramètre.

3. Dans le routeur, ajoutez les routes :

   | Adresse | Nom | Page |
   |---|---|---|
   | `/livres` | `books` | `BooksPage` |
   | `/livres/:id` | `book-detail` | `BookDetailPage` |

   Pour `book-detail`, transmettez l'identifiant à la page sous forme de nombre avec l'option `props`.

4. Créez `src/pages/BookDetailPage.vue` :
   - elle reçoit la prop `id` ;
   - elle cherche le livre dans `books` avec un `computed` ;
   - elle affiche le titre dans un `<h1>` et « Auteur : … » dans un `<p>`, ou « Ce livre n'existe pas. » si le livre n'est pas trouvé ;
   - un bouton « Retour à la liste » utilise `useRouter()` et `router.push()` pour revenir à la route `books`.

5. Ajoutez le lien « Livres » dans la navigation.

## Pour aller plus loin

Ajoutez une page « Admin » (`/admin`, nom `admin`) réservée aux personnes connectées :

1. Créez `AdminPage.vue` avec un `<h1>` « Administration ».
2. Ajoutez la route avec `meta: { requiresAuth: true }`, et un lien « Admin » dans la navigation.
3. Dans le routeur, déclarez `const isLoggedIn = false;`, puis ajoutez une garde `router.beforeEach` qui renvoie vers l'accueil si la route demande une connexion et que `isLoggedIn` vaut `false`.

Testez avec `false`, puis avec `true`.
