#  Prefabs für Zellen bauen
## Arten von Prefabs

Es gibt ein großen Unterschied bei Prefabs. Jene Prefabs welche für Wände sind und jene die Zusätze und Ergänzungen darstellen.
Es gibt 6 Wandarten (ausgehend davon, das man in der Mitte der Zelle steht):
* Top (Ceiling) - Decke
* Bottom (Floor) - Fußboden
* Left (R-) - linke Wand (in Richtung minus X Bereich)
* Right (R+) - rechte Wand (in Richtung plus X Bereich)
* Forward (B+) - vordere Wand (in Richtung plus Z Bereich)
* Backward (B-) - hintere Wand (in Richtung minus Z Bereich)

Bei den Ergänzungsprefabs kann man noch ein wesentliches Merkmal feststellen. Ergänzungen, die davon abhängig sind das eine Wand bzw. bestimmte Wände vorhanden sind oder eben genau nicht vorhanden sind und solche die unabhängig von Wänden sind. Diese Abhängigkeit kann man durch das Tag-System definieren.

# Components an Prefabs

## PrefabModifier

Hiermit kann die Instanz der Prefab nachträglich modifiziert werden.
Position, Rotation und Scaling.

## PrefabConditions (Tag-System)

Hiermit wird definiert was die Prefab in der Zelle bedeutet und von welchen anderen Faktoren die Prefab abhängt. Die wird mittels Tags erreicht.
`ownTags` definiert welche Tags durch diese Prefab gesetzt werden.
`mustHaveTags` sind Tags die bereits in der Zelle enthalten sein müssen.
`forbiddenTags` sind Tags die auf keinen Fall in der Zelle sein dürfen.

Es gibt Tags die durch die Zelle selbst gesetzt werden. Das sind die Wandtags `Left,Right,Top,Bottom,Forward,Backward`. Sie sind gesetzt wenn die jeweilige Wand gesetzt ist. Eine Wandprefab muss also nicht notwendiger weise diese Tags in `ownTags` enthalten.

### Tags

    Left             Wand links gesetzt
    Right            Wand rechts gesetzt
    Top              Wand oben gesetzt
    Bottom           Wand unten gesetzt
    Forward          Wand vorne gesetzt
    Backward         Wand hinten gesetzt
    innerCell        innerer Zellenbereich wird ausgenutzt
    leftBottom       an der linken Wand der Bereich am Boden
    rightBottom      an der rechten Wand der Bereich am Boden
    forwardBottom    an der vorderen Wand der Bereich am Boden
    backwardBottom   an der hinteren Wand der Bereich am Boden

## PrefabWallConditions

Bedingungen nur für Wandprefabs.
Mit `deleteOpositeWall` kann man ansagen, das wenn diese Wandprefab gesetzt wird, die Wand in der gegenüber liegenden Zelle nicht gesetzt werden soll. zum Bsp. bei Gitterwänden, hier würde sonst ein Gitter und eine normale Wand gesetzt. Da macht das Gitter eigentlich wenig Sinn.

