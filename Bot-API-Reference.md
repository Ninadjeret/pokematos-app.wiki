# Authentification
L'authentification du bot se fait par un bearer qui doit être passé en header "Authorization".Ce bearer est défini dans la configuration en tant que `BOT_TOKEN` (`config/app.php`)
Si vous utilisez Axios, voici une démo de paramétrage
```
const api = axios.create({
  baseURL: '127.0.0.1:800/api/bot',
  timeout: 5000,
  headers: {'Authorization': 'Bearer ' + 'MonTokenSecret'}
});
```

# Endpoints
## GET /bot/guilds/{guild_id}/roles
Renvoie la liste des roles d'une guild

**Paramètres**
* guild_id : [Requis] ID discord de la guild

**Return**
Array of Role Objects, like
```
{
    "id": 7,
    "discord_id": "609258988130926617",
    "guild_id": 1,
    "category_id": 2,
    "name": "azerccc10",
    "color_type": "category",
    "color": "#2f329f",
    "type": "other",
    "gym_id": null,
    "zone_id": null,
    "pokemon_id": null,
    "channel_discord_id": "603109123223060480",
    "message_discord_id": "609270702805090345",
    "created_at": "2019-08-09 07:37:43",
    "updated_at": "2019-08-09 08:28:57",
    "category": {
        "id": 2,
        "name": "Quêtes",
        "color": "#2f329f",
        "notifications": true,
        "channel_discord_id": "603109123223060480",
        "restricted": true,
        "created_at": "2019-08-09 08:13:55",
        "updated_at": "2019-08-09 08:21:46",
        "permissions": [
            {
                "id": 2,
                "role_category_id": 2,
                "channels": [
                    "603109123223060480"
                ],
                "type": "auth",
                "roles": [
                    503319901747019800
                ],
                "created_at": "2019-08-09 08:14:14",
                "updated_at": "2019-08-09 08:14:14"
            }
        ]
    }
}
```

## POST /bot/guilds/{guild_id}roles/
Crée un nouveau rôle 

**Paramètres**
* guil_id: [Requis] ID discord de la guild
* discord_id: [Requis] ID discord du role,
* name: [Requis] Nom du role,
* color: [Requis] Couleur du role, en décimal (telle qu'elle est enregistrée par Discord),

**Return**
Role Object
```
{
    "discord_id": "609258988130926619",
    "guild_id": 1,
    "category_id": null,
    "name": "azerccc10",
    "color_type": "specific",
    "color": "#2f329f",
    "type": null,
    "gym_id": null,
    "zone_id": null,
    "pokemon_id": null,
    "updated_at": "2019-08-09 08:35:32",
    "created_at": "2019-08-09 08:35:32",
    "id": 9,
    "category": false
}
```

## GET /bot/guilds/{guild_id}/roles/{role_id}
Renvoie un role. 

**Paramètres**
* guil_id: [Requis] ID discord de la guild
* role_id : [Requis] ID discord du role

**Return**
Role Object, like
```
{
    "id": 7,
    "discord_id": "609258988130926617",
    "guild_id": 1,
    "category_id": 2,
    "name": "azerccc10",
    "color_type": "category",
    "color": "#2f329f",
    "type": "other",
    "gym_id": null,
    "zone_id": null,
    "pokemon_id": null,
    "channel_discord_id": "603109123223060480",
    "message_discord_id": "609270702805090345",
    "created_at": "2019-08-09 07:37:43",
    "updated_at": "2019-08-09 08:28:57",
    "category": {
        "id": 2,
        "name": "Quêtes",
        "color": "#2f329f",
        "notifications": true,
        "channel_discord_id": "603109123223060480",
        "restricted": true,
        "created_at": "2019-08-09 08:13:55",
        "updated_at": "2019-08-09 08:21:46",
        "permissions": [
            {
                "id": 2,
                "role_category_id": 2,
                "channels": [
                    "603109123223060480"
                ],
                "type": "auth",
                "roles": [
                    503319901747019800
                ],
                "created_at": "2019-08-09 08:14:14",
                "updated_at": "2019-08-09 08:14:14"
            }
        ]
    }
}
```

## DELETE /bot/guilds/{guild_id}/roles/{role_id}
Supprime un role. Si le role disposait d'un message d'inscription, celui-ci est supprimé également. 

**Paramètres**
* guil_id: [Requis] ID discord de la guild
* role_id : [Requis] ID discord du role

**Return**
Une réponse vide avec le code 204

## PUT /bot/guilds/{guild_id}/roles/{role_id}
Permet la modification d'un rôle. La catégorie du role, si elle existe, n'est pas impacté. Si le choix de couleur était hérité de la catégorie, et que la couleur à mettre à jour correspond à la couleur de la catégorie, le paramètre est sauvegarde.Sinon le choix de la couleur bascule en `spécifique`

**Paramètres**
* guil_id: [Requis] ID discord de la guild
* discord_id: [Requis] ID discord du role,
* name: [Requis] Nom du role,
* color: [Requis] Couleur du role, en décimal (telle qu'elle est enregistrée par Discord),

**Return**
Objet Role

