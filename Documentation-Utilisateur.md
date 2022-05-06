## Concepts

- `Utilisateur` :  il s'agit d'un individu qui s'identifie par une adresse email. C'est le point d'entré de notre application.
- `Equipe` : Regroupe plusieurs utilisateurs


- `Service` : est une cible pour laquelle on veut obtenir son état (ex : Site Web en ligne ou non)
- `Groupe` : un regroupement de services, et qui appartient à une ou plusieurs équipes


- `Type de vérification` : la méthode utilisée pour vérifier l'état d'un service

- `Type de service` : une étiquette donné à un service (juste à titre informatif)

- `Historique` : permet de stocker l'évolution des états des services

## Les types de vérifications supportés :

- Ping
- DNS : avec possibilité de vérifié le retour
- Requête HTTP : avec possibilité de vérifié le code de retour
- [Atlassian Statuspage](https://statuspage.io/) : pour cela nous consommons l'API que fournit Atlassian

L'état d'un service est vérifié toutes les heures.

## Droits 

- Une équipe est considéré comme public, si elle est liée à au moins un groupe qui est public
- Un service est considéré comme public, s'il appartient à un groupe public

## Manuel d'utilisation

### S'inscrire

- Url : [https://statutis.silvain.eu/register](https://statutis.silvain.eu/register)

Permet de créer un nouvel utilisateur.

### Se connecter

- Url : [https://statutis.silvain.eu/login](https://statutis.silvain.eu/login)

Le formulaire de cette page nécessite l'adresse email d'un utilisateur et de son mot de passe. Ce qui permet à l'application d'identifier la personne qui utilise le logiciel, et par conséquent de déterminer les différents droits qu'il dispose.

### Edition du profil

- Url : [https://statutis.silvain.eu/profil](https://statutis.silvain.eu/profil)

Permet à un utilisateur identifier de modifier son avatar, ses informations personnels ainsi que son mot de passe.

### Ajouter/Editer/Supprimer une équipe

- Lister : [https://statutis.silvain.eu/teams](https://statutis.silvain.eu/teams)
- Ajouter : [https://statutis.silvain.eu/teams/add](https://statutis.silvain.eu/teams/add)

Tous les utilisateurs identifiés peuvent ajouter une équipe et voir une équipe, mais seul les membres d'une équipe peuvent supprimer ou modifier les informations ainsi que l'avatar.

Si aucun utilisateur est connecté, alors il sera possible seulement de consulté les équipes qui sont publics (dispose au moins un groupe public) : impossible de modifier ou supprimer.

### Ajouter/Editer/Supprimer un groupe

- Lister : [https://statutis.silvain.eu/search](https://statutis.silvain.eu/search)
- Ajouter : [https://statutis.silvain.eu/groups/add](https://statutis.silvain.eu/groups/add)

Tous les utilisateurs identifiés peuvent ajouter un groupe dans des équipes auquel ils appartiennent. Tous les utilisateurs ont la possibilité de créer un groupe (qui soit public ou non) mais il ne pourra la modifier ou supprimer seulement s'il appartient à une équipe.

Si aucun utilisateur est connecté, alors il sera possible seulement de consulté les groupes qui sont publics : impossible de modifier ou supprimer.

### Ajouter/Editer/Supprimer un service

Pour ajouter, éditer et supprimer un service il faut être identifier et disposer des droits sur le groupe cible. Mais pour pouvoir le consulter il faut soit être identifié et disposer des droits sur le groupe soit que le groupe cible soit public.