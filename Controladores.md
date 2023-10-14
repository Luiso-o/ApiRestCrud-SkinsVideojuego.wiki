### SkinConroller
* POST: /skins/add = Crea un nuevo skin y lo guarda en la base de datos, return status.CREATED + SkinDto.
* DELETE: /skins/delete = Elimina un skin de la base de datos, retun status.OK.
* PUT: /skins/update = Permite modificar datos de una skin determinada, return status.OK.
* GET: /skins/getAll = Muestra la lista de skins disponibles, return status.OK + Set<SkinDTO>.
 
### PlayerController
* GET: /players/add = Da de alta un nuevo jugador y lo guarda en la base de datos, return status.CREATED + PlayerDto.
* POST: /players/delete = Elimina un jugador de la base de datos, status.OK.
* PUT: /players/update = Permite modificar datos de un jugador determinado, return status.OK.
* GET: /players/getAll = Muestra la lista de los jugadores registrados, return status.OK + Set<PLayerDto>.

### GameController
* GET: /game/skins/available = Muestra la lista de los skins disponibles, return status.OK + Set<SkinDto>.
* POST: /game/skins/buy = Da la opción de comprar una nueva skin, return status.OK
* GET: /game/skins/myskins = Muestra los skins de un jugador en especifico, return status.OK + Set<SkinDto>.
* PUT: /game/skins/color = Permite modificar el color de un skin determinado, return status.OK
* DELETE: /game/skins/delete = Elimina un skin determinado de la lista de skins de un jugador, return status.OK

### SkinDocument
* {
  * "_id": "a5c7f86b-ae12-476c-bc67-d5403e920608",
  * "nombre": "Manto de fuego",
  * "tipoSkin": "CAPA",
  * "color": "ROJO",
  * "precio": 120,
  * "_class": "Skin.VideoGame.documents.SkinDocument"
* }

### SkinDto
  * {
    * "idSkin": "a5c7f86b-ae12-476c-bc67-d5403e920608",
    * "nombre": "Manto de fuego",
    * "tipos": "CAPA",
    * "color": "ROJO",
    * "precio": 120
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

### PLayerDto
* {
    * "name": "Martha",
    * "tipo": "GUERRERO",
    * "level": "PRINCIPIANTE"
 * }

