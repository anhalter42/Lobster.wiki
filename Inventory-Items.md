# Inventar

`Inventory.txt`

    GreenKey       true;level

    <string:Name>  <bool:sichtbar in UI>;<mode_enum:story|level|global>;<prefab>;<audio_get>;<audio_use>;<audio_drop>

* `mode`
 * `level`: Item ist nur in dem Level relevant und wird nirgends gespeichert, wird das Level beendet ist das Item weg
 * `story`: Item wird in der laufenden Story gespeichert (noch nicht umgesetzt!)
 * `global`: Item wird global dem Spieler zugeschrieben, entspr. in etwa einem Achievement
* `prefab` ist der Name der Prefab die für das Item in der UI angezeigt wird
* `audio` entspr. LevelSettings audioItem
  * get: Ton wenn der Spieler das Item erhält
  * use: Ton wenn der Spieler das Item benutzt
  * drop: Ton wenn der Spieler das Item verwirft/ablegt

# Übersetzung    

In Lokalisierung Schlüssel anlegen:

    GreenKey=Grüner Schlüssel