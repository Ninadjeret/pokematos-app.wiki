# Bot endpoints
## GET /bot/roles
Renvoie la liste des roles d'une guild

**Paramètres**
* guild_id : [Requis] ID discord de la guild

## POST /bot/roles/
Crée un nouveau rôle 

**Paramètres**
* guil_id: [Requis] ID discord de la guild
* name: [Requis] Nom du role

## GET /bot/roles/{role_id}
Renvoie un role. 

**Paramètres**
* role_id : [Requis] ID discord du role

## DELETE /bot/roles/{role_id}
Supprime un role 

**Paramètres**
* role_id : [Requis] ID discord du role

## PUT /bot/roles/{role_id}
Permet la modification d'un rôle 

**Paramètres**
* role_id : [Requis] ID discord du role
* name : [Requis] : Nom du role

