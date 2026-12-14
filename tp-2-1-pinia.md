# TP 2.1 : Pinia, un compteur partagé

**Objectif :** afficher un compteur dans un composant et le modifier depuis un autre composant, grâce à un store.

Projet : `compteur`

## Exercice 1 : le store et deux composants

**Vous devez voir :** un titre « Compteur », le texte « Compteur : 0 » et un bouton « +1 ». Chaque clic sur « +1 » augmente le compteur.

1. Installez Pinia :

   ```powershell
   npm install pinia
   ```

   Vérifiez que `pinia` apparaît dans les `dependencies` de `package.json`.

2. Dans `src/main.js`, installez Pinia sur l'application avec `use(createPinia())`, avant `mount()`.

3. Créez le store `src/stores/counter.js`, nommé `useCounterStore` :
   - un state `count`, qui vaut `0` au départ ;
   - une action `increment()`, qui ajoute 1 à `count`.

4. Créez le composant `src/components/CounterDisplay.vue`. Il récupère `count` en déstructurant le store avec `storeToRefs()`, et affiche « Compteur : 0 » dans un `<p>`.

5. Créez le composant `src/components/CounterButtons.vue`. Il récupère l'action `increment` du store et affiche un bouton « +1 » qui l'appelle au clic.

6. Dans `App.vue`, affichez un `<h1>` « Compteur », puis `CounterDisplay` et `CounterButtons`.

Les deux composants ne se connaissent pas : c'est le store qui partage la valeur.

## Exercice 2 : un getter et une deuxième action

**Vous devez voir :** sous le compteur, « Double : 0 », qui vaut toujours le double du compteur. Un bouton « Remise à zéro » remet le compteur à 0.

1. Dans le store, ajoutez le getter `double`, qui vaut `count` multiplié par 2.
2. Dans `CounterDisplay`, affichez « Double : … » dans un second `<p>`.
3. Dans le store, ajoutez l'action `reset()`, qui remet `count` à 0.
4. Dans `CounterButtons`, ajoutez le bouton « Remise à zéro ».

N'oubliez pas d'ajouter le getter et l'action au `return` du store.

## Pour aller plus loin

Ajoutez l'action `incrementBy(amount)`, qui ajoute `amount` au compteur, et deux boutons « +5 » et « +10 » qui l'utilisent.
