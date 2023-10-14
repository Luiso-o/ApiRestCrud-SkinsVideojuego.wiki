### SkinConroller
* POST: /skins/add = Crea un nuevo skin y lo guarda en la base de datos
* DELETE: /skins/delete = Elimina un skin de la base de datos.
* PUT: /skins/update = Permite modificar datos de una skin determinada.
* GET: /skins/getAll = Muestra la lista de skins disponibles.
 
### PlayerController
* GET: /players/add = Da de alta un nuevo jugador y lo guarda en la base de datos.
* POST: /players/delete = Elimina un jugador de la base de datos.
* PUT: /players/update = Permite modificar datos de un jugador determinado.
* GET: /players/getAll = Muestra la lista de los jugadores registrados.

### GameController
* GET: /game/skins/available = Muestra la lista de los skins disponibles.
* POST: /game/skins/buy = Da la opción de comprar una nueva skin.
* GET: /game/skins/myskins = Muestra los skins de un jugador en especifico.
* PUT: /game/skins/color = Permite modificar el color de un skin determinado.
* DELETE: /game/skins/delete = Elimina un skin determinado de la lista de skins de un jugador

### SkinDocument
* {
  * "_id": "a5c7f86b-ae12-476c-bc67-d5403e920608",
  * "nombre": "Manto de fuego",
  * "tipoSkin": "CAPA",
  * "color": "ROJO",
  * "precio": 120,
  * "_class": "Skin.VideoGame.documents.SkinDocument"
* }

### PLayerDocument
* {
  * "_id": "96a82aad-d6b2-48d2-b17d-3fbb8c67c680",
  * "name": "Martha",
  * "Type": "GUERRERO",
  * "Level": "PRINCIPIANTE",
  * "Skins": [{
      * "_id": "a5c7f86b-ae12-476c-bc67-d5403e920608",
      * "nombre": "Manto de fuego",
      * "tipoSkin": "CAPA",
      * "color": "AMARILLO",
      * "precio": 120
    * }]