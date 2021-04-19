# Base de données

## Diagramme

![](db/dbdiagram.png)

## API
| Methode| Url | Action |
| --- | --- | --- |
| POST, GET | /api/configs/ | Créer, Obtenir la liste |
| PATCH, DELETE, GET | /api/configs/\&lt;id\&gt;/ | Update, Supprimer, Obtenir un élément |
| PATCH, DELETE, GET | /api/users/\&lt;username\&gt/; | Update, Supprimer, Obtenir un utilisateur |
| **GET** | **/api/sim/\&lt;username\&gt;/** | **Obtenir le résultat de la simulation pour toutes les config de l&#39;utilisateur** |
