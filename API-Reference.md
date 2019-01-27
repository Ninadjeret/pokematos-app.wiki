# User functions
## GET /api/guilds
### Description
Renvoie la liste des serveurs sur lequel le joueur courant est inscrit.
### Paramètres
Aucun
### Return (200)

## GET /api/cities
### Description
Renvoie la liste des instances Pokematos auxquelles le joueur peut accéder
### Paramètres
Aucun
### Return (200)

## GET /api/cities/{city}/gyms
### Description
Renvoie la liste des Arènes d'une ville
### Paramètres
* city : Id de la City
### Return (200)

## GET /api/cities/{city}/raids
### Description
Renvoie la liste des raids en cours ou à venir pour une ville
### Paramètres
* city : Id de la City
### Return (200)

## POST /api/raids
### Description
Permet la création d'un raid
### Paramètres
* city : Id de la City
### Return (200)