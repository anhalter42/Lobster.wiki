# Liste der Themen, wo noch Lösungen gesucht werden

### Kürzesten Weg im Labyrinth zwischen zwei Punkten suchen

* Weg im Labyrinth suchen
* Berücksichtigung von Besonderheiten, wie vom Spieler zerstörbare Wände, verschlossene Türen

### Definition von Räumen

Um konkrete Rätsel/Umgebung bauen zu könne sollte man "Räume" definieren können die in das Labyrinth eingesetzt werden können.
* Definition in Unity mit Editor Plugin?
* Definition in eigenen Editor im Spiel (später für Leveldesigner verwendbar?)
* Definition in Datei/Asset ähnlich `Levels.txt`

### Definition von Rätseln

Man sollte Rätsel definieren können der Form, in der Art "Hier ist Falle/Sperre etc. und woanders Schalter zum aktivieren/deaktivieren". Dies ist Abhängig von dem Weg durchs Labyrinth. Auch können sich Rätsel gewollt und ungewollt beeinflussen. Z.B. Falle bleibt nach betätigen eines Schalters 2min aus.. wenn auf dem Weg ein weiteres Rätsel liegt ist das nicht immer durchführbar, da man ggf. mehr als 2min dafür braucht.

Auch die Frage wo definiert man das:

* In Unity Editor
* In eigenem Editor im Spiel
* Definition in einer Datei/Asset ähnlich `Levels.txt`

### Fußschritte sollten Töne machen

* passend zur Animation Fuß auf Boden?
* verschiedener Untergrund
* verschiedene Töne, da sonst zu monoton
* http://answers.unity3d.com/questions/11486/footstep-sounds-when-walking.html

### Bewegung von NonPlayer Charakteren (Tiere)

Wie wird ein NonPlayer Charakter gesteuert (es geht hier nicht um Move nach x,y,z)?
* z.B. Spinnen im Labyrinth
* Fledermäuse

### Bewegung von NonPlayer Gegnern

Wie werden Gegner gesteuert?