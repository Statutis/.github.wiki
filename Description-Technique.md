## Choix technologiques

Notre application étant une application Web avec une logique métier complexe, nous avons fait le choix de la scindée en deux : 
- une partie pour la partie métier : API ,
- une seconde pour l'interface utilisateur : Frontend .
Ce choix nous permet de diviser la complexité et facilité la maintenance à long terme.

Concernant le choix des technologies, nous avons fait le choix de .Net Core pour l'API et la framework javascript React pour le projet frontend.

### React

Nous avons fait le choix de ce framework, car un de nos membre connaissait déjà cette bibliothèque ,et qu'une second souhaité apprendre et approfondir celle-ci. Nous sommes donc partie sur un projet [Node JS](https://nodejs.org/) avec [Vite.js](https://vitejs.dev/) comme  regroupeur de modules statiques. Nous avons choisi ce dernier au lieu de [Webpack ](https://webpack.js.org/), car Vite.js offre une plus grande rapidité de compilation et un meilleur système de rechargement à chaud.

Nous avons également mise en place des bibliothèque comme :
- [Typescript](https://www.typescriptlang.org/) : aussi bien pour forcer la cohérence dans nos composant, que pour découvrir ce module
- [eslint](https://eslint.org/) : pour maintenir une certaine qualité de code
- [postcss](https://postcss.org/) et [autoprefixer](https://github.com/postcss/autoprefixer) : pour rendre compatible notre site sur plusieurs navigateur, pour ces deux modules nous supportons les deux dernières versions des navigateur qui sont utilisés par plus 1% de la population.

### .Net core



## Environnement de développement

### Fontend

[Voir le dépôt](https://github.com/Statutis/frontend/README.md)

### API

[Voir le dépôt](https://github.com/Statutis/api/README.md)

## Déploiment

