### SkinDocument                                         (VALOR EN LA API)
* {
  * "_id": "a5c7f86b-ae12-476c-bc67-d5403e920608",       (ID = UUID)
  * "nombre": "Manto de fuego",                          (NOMBRE = STRING)
  * "tipoSkin": "CAPA",                                  (TIPOSKIN = ENUM)
  * "color": "ROJO",                                     (COLOR = ENUM)
  * "precio": 120,                                       (PRECIO = DOUBLE)
  * "_class": "Skin.VideoGame.documents.SkinDocument"
* }

### SkinDto
  * {
    * "idSkin": "a5c7f86b-ae12-476c-bc67-d5403e920608",   (ID = UUID)
    * "nombre": "Manto de fuego",                         (NOMBRE = STRING)
    * "tipos": "CAPA",                                    (TIPO = ENUM)
    * "color": "ROJO",                                    (COLOR = ENUM)
    * "precio": 120                                       (PRECIO = DOUBLE)
  * }

### PLayerDocument
* {
  * "_id": "96a82aad-d6b2-48d2-b17d-3fbb8c67c680",      (ID = UUID)
  * "name": "Martha",                                   (NAME = STRING)
  * "Type": "GUERRERO",                                 (TYPE = ENUM) 
  * "Level": "PRINCIPIANTE",                            (LEVEL = ENUM) 
  * "Skins": [{
      * "_id": "a5c7f86b-ae12-476c-bc67-d5403e920608",  (ID = UUID) 
      * "nombre": "Manto de fuego",                     (NOMBRE = STRING)
      * "tipoSkin": "CAPA",                             (TIPOSKIN = ENUM) 
      * "color": "AMARILLO",                            (COLOR = ENUM) 
      * "precio": 120                                   (PRECIO = DOUBLE) 
   * }]

### PLayerDto
* {
    * "name": "Martha",                                 (ID = UUID) 
    * "tipo": "GUERRERO",                               (TYPE = ENUM) 
    * "level": "PRINCIPIANTE"                           (LEVEL = ENUM) 
 * }
