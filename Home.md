## Welcome to the ApiRestCrud-SkinsVideojuego wiki!

Esta Api se creó a partir del reto de programación lanzado por JUMP2DIGITAL, que tendrá como fin poner a prueba las diferentes habilidades de los nuevos programadores de diferentes lugares, dicha actividad se llevará a cabo el día 17 de Noviembre en la Fira de Barcelona(Montjuïc).

## Estructura de la api - parte BackEnd:
Api Crud donde se gestionan los Skins de Jugadores almacenados en una base de datos no relacional (MongoDB),
la estructura es de microservicios usando Spring boot como esqueleto.

## Controladores
### SkinConroller
* POST: /skins/add = Crea un nuevo skin y lo guarda en la base de datos.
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


Como entorno de prueba usamos Swagger para verificar los diferentes endpoinds, puedes acceder al entorno una ves arrancada la Api usando el siguiente enlace http://localhost:8080/swagger-ui/index.html#/
