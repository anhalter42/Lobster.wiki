# Components an Prefabs

## PrefabModifier

Hiermit kann die Instanz der Prefab nachträglich modifiziert werden.
Position, Rotation und Scaling.

## PrefabConditions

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


