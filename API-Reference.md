# User functions
## GET /api/user/guilds
### Description
Renvoie la liste des serveurs sur lequel le joueur courant est inscrit.
### Paramètres
Aucun
### Return (200)

## GET /api/user/cities
### Description
Renvoie la liste des instances Pokematos auxquelles le joueur peut accéder
### Paramètres
Aucun
### Return (200)

## GET /api/user/cities/{city}/gyms
### Description
Renvoie la liste des Arènes d'une ville
### Paramètres
* city : Id de la City
### Return (200)

## GET /api/user/cities/{city}/raids
### Description
Renvoie la liste des raids en cours ou à venir pour une ville
### Paramètres
Aucun
### Return (200)