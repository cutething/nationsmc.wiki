# New Town Defaults:
All these defaults can be changed using Town permission commands. `Link Page Here` These are simply the defaults.
**Explanations:**
* **Build:** _If residents may build in the town without any extra ranks or special plot permissions._
* **Destroy:** _If residents may destroy in the town without any extra ranks or special plot permissions._
* **Item_Use:** _If residents may use items in the town without any extra ranks or special plot permissions._
* **Switch:** _If residents may use switches or buttons in the town without any extra ranks or special plot permissions._


* **Pvp:** _If players may pvp in the town without any extra ranks or special plot permissions._
* **Fire:** _If fire-spread is enabled._
* **Explosion:** _If explosions are enabled._
* **Mobs:** _If monsters are enabled in the town (only applies to slimes)._

***
Town protection defaults:

    default:
      pvp: 'true'
      fire: 'false'
      explosion: 'false'
      mobs: 'false'

***
For town residents:

    resident:
      build: 'false'
      destroy: 'false'
      item_use: 'true'
      switch: 'true'

***
For players visiting a town in the same nation:

    nation:
      build: 'false'
      destroy: 'false'
      item_use: 'true'
      switch: 'true'

***
For players visiting allied towns:

    ally:
      build: 'false'
      destroy: 'false'
      item_use: 'false'
      switch: 'false'

***
For outsiders (anyone not in the town or related to the town):

    outsider:
      build: 'false'
      destroy: 'false'
      item_use: 'false'
      switch: 'false'