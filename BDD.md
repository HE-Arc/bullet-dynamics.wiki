# Base de données

## Diagramme

![](db/dbdiagram.png)

## API
| Methode| Url | Action |
| --- | --- | --- |
| POST, GET | /api/configs/ | Créer, Obtenir la liste |
| PATCH, DELETE, GET | /api/configs/<id>/ | Update, Supprimer, Obtenir un élément |
| PATCH, DELETE, GET | /api/users/<username\>/ | Update, Supprimer, Obtenir un utilisateur |
| **GET** | **/api/sim/\<username>/** | **Obtenir le résultat de la simulation pour toutes les configs de l&#39;utilisateur** |
