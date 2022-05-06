## Conceptes

- `Utilisateur` :  il s'agit d'un individu qui s'identifie par une adresse email. C'est le point d'entré de notre application.
- `Equipe` : Regroupe plusieurs utilisateurs


- `Service` : est une cible pour laquelle on veut obtenir son état (ex : Site Web en ligne ou non)
- `Groupe` : un regroupement de services, et qui appartient à une ou plusieurs équipes


- `Type de vérification` : la méthode utilisée pour vérifier l'état d'un service

- `Type de service` : une étiquette donné à un service (juste à titre informatif)

- `Historique` : permet de stocker l'évolution des états des services

## Type de vérification supporté:

- Ping
- DNS : avec possibilité de vérifié le retour
- Requête HTTP : avec possibilité de vérifié le code de retour
- [Atlassian Statuspage](https://statuspage.io/) : pour cela nous consommons l'API que fournit Atlassian

L'état d'un service est vérifié toutes les heures.

## Droits 

- Une équipe est considéré comme public, si elle est lièe à au moins un groupe qui est public
- Un service est considéré comme public, si il est appartient à un groupe public

## Manuel d'utilisation

### S'inscrire

- Url : [https://statutis.silvain.eu/register](https://statutis.silvain.eu/register)

Permet de créer un nouvel utilisateur.

### Se connecter

- Url : [https://statutis.silvain.eu/login](https://statutis.silvain.eu/login)

Le formulaire de cette page nécessite l'adresse email d'un utilisateur et de son mot de passe. Ce qui permet à l'application permet d'identifier la personne qui utilise le logiciel, et par conséquent de déterminer les différents droits qu'il dispose.

### Edition du profil

- Url : [https://statutis.silvain.eu/profil](https://statutis.silvain.eu/profil)

Permet à un utilisateur identifier de modifier son avatar, ses informations personnels ainsi que son mot de passe.

### Ajouter/Editer/Supprimer une équipe

- Lister : [https://statutis.silvain.eu/teams](https://statutis.silvain.eu/teams)
- Ajouter : [https://statutis.silvain.eu/teams/add](https://statutis.silvain.eu/teams/add)

Tous les utilisateurs identifiés peuvent ajouter une équipe et voir une équipe, mais seul les membres d'une équipe peuvent supprimer ou modifier les informations ainsi que l'avatar.

### Ajouter/Editer/Supprimer un groupe

- Lister : [https://statutis.silvain.eu/groups](https://statutis.silvain.eu/groups)
- Ajouter : [https://statutis.silvain.eu/groups/add](https://statutis.silvain.eu/groups/add)



### Ajouter/Editer/Supprimer un service


