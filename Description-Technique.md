## Choix technologiques

Notre application étant une application Web avec une logique métier complexe, nous avons fait le choix de la scinder en deux : 
- une partie pour la partie métier : API,
- une seconde pour l'interface utilisateur : Frontend.
Ce choix nous permet de diviser la complexité et facilitée la maintenance à long terme.

Concernant le choix des technologies, nous avons fait le choix de .Net Core pour l'API et le framework javascript React pour le projet frontend.

### React

Nous avons fait le choix de ce framework, car un de nos membres connaissait déjà cette bibliothèque, et qu'un second souhaité apprendre et approfondir celle-ci. Nous sommes donc partis sur un projet [Node JS](https://nodejs.org/) avec [Vite.js](https://vitejs.dev/) comme  regroupeur de modules statiques. Nous avons choisi ce dernier au lieu de [Webpack ](https://webpack.js.org/), car Vite.js offre une plus grande rapidité de compilation et un meilleur système de rechargement à chaud.

Nous avons également mis en place des bibliothèques comme :
- [Typescript](https://www.typescriptlang.org/) : aussi bien pour forcer la cohérence dans nos composants, que pour découvrir ce module
- [eslint](https://eslint.org/) : pour maintenir une certaine qualité de code
- [postcss](https://postcss.org/) et [autoprefixer](https://github.com/postcss/autoprefixer) : pour rendre compatible notre site sur plusieurs navigateurs, pour ces deux modules nous supportons les deux dernières versions des navigateurs qui sont utilisés par plus de 1% de la population.
- [Redux](https://redux.js.org/) : pour la gestion des états globaux à notre application


#### Conception du design

Pour concevoir le design nous avons utilisé l'application en ligne [Figma](https://www.figma.com/) : [voir notre projet](https://www.figma.com/file/fZv1APyOnbNIlEDWyHhWUn/WS-Status?node-id=11%3A152).

_Vous pouvez également retrouver notre projet de brainstorming sur Figma : [voir le projet de brainstorming](https://www.figma.com/file/sxMsO2zrfFOGmSxKbfHpzf/Brainstorming?node-id=0%3A1)_

On peut également consulter les différents éléments de design en allant sur la route [/_ui](https://statutis.silvain.eu/_ui) du projet frontend.

### .Net core

Ce choix technique est motivé par notre bonne connaissance du langage C# et par le fait que l'un nos membres habitué à .net Core 3.1 souhaite approfondir .Net Core 6.0.

Nous avons également utilisé une division en mode n-tiers (6 couches) pour le développement de notre application :
- `Statutis.Entity` : contenant les classes représentant les concepts de base notre application (exemple : Service, Utilisateur, ...)
- `Statutis.Core` : regroupant les interfaces de nos services destinées à la couche buisness et repository
- `Statutis.DbRepository` : couche où se trouve l'implémentation des respository destinés à la base de données, ainsi que l'implémentation pour [EntityFrameworkCore](https://docs.microsoft.com/fr-fr/ef/core/). Nous avons fait le choix d'utiliser cet ORM pour la partie base de données car nos membres connaissent très bien cette technologie.
- `Statutis.Buisness` : contenant l'implémentation de la logique métier de notre application
- `Statutis.Cron` : c'est dans ce projet que se trouvent les tâches planifiées de notre application (exemple : vérification de l'état des services, ...)
- `Statutis.API` : cette couche contient la partie API Rest de notre application.

Concernant la qualité de code nous avons décidé de suivre les conseils fournis par le compilateur (les warnings). Pour la documentation de notre API, nous avons utilisé Open API (et Swagger UI pour l'affichage) qui est le format de documentation le plus connu pour les API Rest.

## Environnement de développement

### Fontend

[Voir le dépôt](https://github.com/Statutis/frontend/blob/main/README.md)

### API

[Voir le dépôt](https://github.com/Statutis/api/blob/main/README.md)

## Déploiement

Comme serveur de production, nous avons opté pour un serveur VPS (Virtual Private Server) chez l'hébergeur Français OVH à 3,49 € par mois avec 1 cœur CPU, 2 Go de ram, 40 Go en SSD NVMe et 250 Mbits/s de bande passante. Au niveau de l'architecture de déploiement, nous avons opté pour [Docker](https://www.docker.com/), car c'est une technologie éprouvée et que nous connaissons bien.
Pour déployer notre logiciel, nous utilisons le logiciel d'automatisation [Ansible](https://docs.ansible.com/) avec notamment le rôle [Ansistrano](https://ansistrano.com/). Et pour lancer ces actions de déploiement, nous utilisons les [Github actions](https://github.com/features/actions) qui se déclenchent automatiquement lors de la modification de la branche principale. À noter que toutes ces instructions liées au déploiement sont contenues dans le projet [docker-compose](https://github.com/Statutis/docker-compose).
