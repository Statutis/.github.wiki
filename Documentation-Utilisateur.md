## Concertes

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

### Se connecter

### Edition du profil

### Ajouter/Editer/Supprimer une équipe


### Ajouter/Editer/Supprimer un groupe


### Ajouter/Editer/Supprimer un service

