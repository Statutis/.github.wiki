## Méthodologie Kanban 

Afin de garder une vue constante sur l'évolution du projet et tâches restantes, nous utilisons la méthode Kanban. Pour cela, nous utilisons les "issue" de github, qui sont par la suite ajoutrées à un projet (= tableau kanban) : [voir le projet](https://github.com/orgs/Statutis/projects/1). Voici la signification des différentes colonnes :

- `To Do` : correspond au Backlogs, elle contient la liste des fonctionnalités techniques qui n'ont pas encore été traitées. Elles sont classées par ordre décroissante de priorité (la plus urgente en premier)
- `In Progress` : représente les tâches en cours d'implémentation.
- `In Review` : contient les tâches qui sont en attente dans une Pull Request entre la branche de la fonctionnalité et celle de développement. Cela signifie que ces tâches sont en relecture ou en attente de relecture.
- `Done` : contient toutes les fonctionnalités développées qui se trouvent dans la branche principale

## Definition Of Done
Une tâche est considérée comme finite lorsque le code associé est arrivé dans la branche principale, en respectant les différentes étapes évoquées précédemment.