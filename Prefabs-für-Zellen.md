#  Prefabs für Zellen bauen
## Arten von Prefabs

Es gibt ein großen Unterschied bei Prefabs. Jene Prefabs welche Wände sind (also ein Wand darstellen) und jene die Zusätze und Ergänzungen darstellen.
Es gibt 6 Wandarten (ausgehend davon, das man in der Mitte der Zelle steht):
* Top (Ceiling) - Decke
* Bottom (Floor) - Fußboden
* Left (R-) - linke Wand (in Richtung minus X Bereich)
* Right (R+) - rechte Wand (in Richtung plus X Bereich)
* Forward (B+) - vordere Wand (in Richtung plus Z Bereich)
* Backward (B-) - hintere Wand (in Richtung minus Z Bereich)

Bei den Ergänzungsprefabs kann man noch ein wesentliches Merkmal feststellen. Ergänzungen, die davon abhängig sind das eine Wand bzw. bestimmte Wände vorhanden sind oder eben genau nicht vorhanden sind und solche die unabhängig von Wänden sind. Diese Abhängigkeit kann man durch das Tag-System definieren.

# Exit Prefabs

Exit sind wir normale Prefabs. Sie werden deaktiviert generiert. Sie müssen sollten eine MultiActivator Component haben, wenn sie bei betreten des Player etwas "abspielen" wollen. Hier wird automatisch der "Exit" Befehl mit hineingeneriert.

# Components an Prefabs

## PrefabModifier

Hiermit kann die Instanz der Prefab nachträglich modifiziert werden.
Position, Rotation und Scaling. Am besten an das GameObject packen wo es wirken soll. Nicht an das Root GameObject.

## PrefabConditions (Tag-System)

An das Root GameObject packen!
Hiermit wird definiert was die Prefab in der Zelle bedeutet und von welchen anderen Faktoren die Prefab abhängt. Die wird mittels Tags erreicht.
`ownTags` definiert welche Tags durch diese Prefab gesetzt werden.
`mustHaveTags` sind Tags die bereits in der Zelle enthalten sein müssen.
`forbiddenTags` sind Tags die auf keinen Fall in der Zelle sein dürfen.

Es gibt Tags die durch die Zelle selbst gesetzt werden. Das sind die Wandtags für gesetzte Wände `Left,Right,Top,Bottom,Forward,Backward`. Sie sind gesetzt wenn die jeweilige Wand gesetzt ist. Für nicht gesetzte Wände sind es `NoLeft,NoRight,NoTop,NoBottom,NoForward,NoBackward`. Eine Wandprefab muss also nicht notwendiger weise diese Tags in `ownTags` enthalten.

### Tags

    Left             Wand links gesetzt
    Right            Wand rechts gesetzt
    Top              Wand oben gesetzt
    Bottom           Wand unten gesetzt
    Forward          Wand vorne gesetzt
    Backward         Wand hinten gesetzt
    NoLeft           Wand links nicht gesetzt
    NoRight          Wand rechts nicht gesetzt
    NoTop            Wand oben nicht gesetzt
    NoBottom         Wand unten nicht gesetzt
    NoForward        Wand vorne nicht gesetzt
    NoBackward       Wand hinten nicht gesetzt
    innerCell        innerer Zellenbereich wird ausgenutzt
    leftBottom       an der linken Wand der Bereich am Boden
    rightBottom      an der rechten Wand der Bereich am Boden
    forwardBottom    an der vorderen Wand der Bereich am Boden
    backwardBottom   an der hinteren Wand der Bereich am Boden
    leftArch         Torbogen links
    rightArch        Torbogen rechts
    forwardArch      Torbogen vorne
    backwardArch     Torbogen hinten
    leftTorch        Fackel/Licht links
    rightTorch       Fackel/Licht rechts
    forwardTorch     Fackel/Licht vorne
    backwardTorch    Fackel/Licht hinten
    Floor            der Boden ist belegt (Teppich, Heu...)
    Door             Tür

Durch `Min Age` und `Max Age` kann eingestellt werden für welches Alter diese Prefab geeignet ist. Standard ist 0 - 999 ;-)

## PrefabWallConditions

An das Root GameObject packen!
Bedingungen nur für Wandprefabs.
Mit `deleteOpositeWall` kann man ansagen, das wenn diese Wandprefab gesetzt wird, die Wand in der gegenüber liegenden Zelle nicht gesetzt werden soll. zum Bsp. bei Gitterwänden, hier würde sonst ein Gitter und eine normale Wand gesetzt. Da macht das Gitter eigentlich wenig Sinn.

## Activator

Diese Komponente dient zum Auslösen einer Änderung der Prefab. Z.B. das Öffnen einer Tür. Das Entzünden einer Fackel usw.. Das Auslösende Element kann ein TriggerEnter oder TriggerLeave sein. So kann man einen Collider mit `Is Trigger` angehakt am Gameobjekt definieren und entspr. positionieren. Geht der Spieler in den Colliderbereich wird das entspr. Ereignis ausgelöst. Der Activator kann das auf zwei Arten tun. Ist ein Animator am Gameobject so wird der der Trigger `Activate` ausgelöst und damit die entspr. Transition/Animation angestoßen. Die zweite Art ist einfacher. Gibt es ein Kindobjekt (Child) am Prefab mit dem Namen `Activate` so wird dieses aktiviert bzw. deaktiviert. Hat man z.B. ein Point Light in der Prefab mit dem Namen `Activate` und es ist in der Prefab ausgeschaltet, so wird es nun angeschaltet.
Zusätzlich hat der Activator eine Liste `Behaviours`. Alle Behaviours werden enabled.
Man kann auch eine Methode des `LevelController`s aufrufen. Dazu nutzt man die Attribute `Level Controller Method` und `Level Controller Method Delay` für ein verzögertes Starten. 

Hinweis: Da die Zellen zur Optimierung des Levels ggf. deaktiviert werden, muss der letzte Zustand beim aktivieren der Zelle wieder hergestellt werden. Wenn eine Animation "Activate" lief und diese langsam oder Ton abspielte, so sollte man einen Trigger "RestoreActivate" mit entspr. Animation versehen, der den Endzustand der Activate Animation darstellt.

## MultiActivator

    Controlled Behaviors
      When                   On Trigger Enter oder On Trigger Exit
      Action                 Activate, Deactivate oder Toggle
      Behaviour              zu steuerndes Behaviour
      Delay                  Verzögerung bis Aktion ausgelöst wird in Sekunden
      Argument               Argument was entspr. des Behaviours genutzt wird (Animator -> SetBool <Argument>)
      Tags                   Liste von Tags, eins davon muss das auslösende Objekt haben (leer -> alle lösen aus)
      Is Repeatable          Kann die Aktion wiederholt werden?
      Is Done                
      Trigger Count
    Controlled Objects
      When                   On Trigger Enter oder On Trigger Exit
      Action                 Activate, Deactivate oder Toggle
      Game Object            zu steuerndes Game Objekt
      Delay                  Verzögerung bis Aktion ausgelöst wird in Sekunden
      Tags                   Liste von Tags, eins davon muss das auslösende Objekt haben (leer -> alle lösen aus)
      Is Repeatable          Kann die Aktion wiederholt werden?
      Is Done
      Trigger Count
    Controlled Methods
      When                   On Trigger Enter oder On Trigger Exit
      Method                 Name der Methode im levelController
      Delay                  Verzögerung bis Aktion ausgelöst wird in Sekunden
      Tags                   Liste von Tags, eins davon muss das auslösende Objekt haben (leer -> alle lösen aus)
      Is Repeatable          Kann die Aktion wiederholt werden?
      Is Done
      Trigger Count
    Inventory Items
      Type                   Type des Inventaritems (z.B. "GreenKey")
      Needed Amount          wie viele muss das Objekt davon haben, damit ausgelöst werden kann
      Cost Amount            Wenn ausgelöst wurde, wird diese Menge vom Inventar abgezogen
      Get Amount             Wenn ausgelöst wurde, wird diese Menge dem Inventar hinzugegeben

`Is Done` und `Trigger Count` ist nur zum Debugger. Bitte nicht nutzen.
`Controlled Methods`:
* Toast --> `Toast;<text>;<title>;<display_time_in_s>`
* FocusPlayerForShort
* FocusPlayer
* ResetCamera
* PlayerHasExitReached

## PrefabVariation

Man kann innerhalb einer Prefab reaktivierte Objekte und Behaviours haben. Um davon "Zufällig" welche zu aktivieren, kann man PrefabVariation nutzen. Bsp. Man hat eine Truhe in welcher verschiedene Sachen sein können. Da man aber nicht für jede Kombination eine Prefab bauen möchte kann man einfache die Objekte deaktiviert in die Prefab packen und dann mit PrefabVariation es aussuchen lassen beim Verwenden der Prefab.
Mit `Mode` kann gesteuert werden was mit den Objekten gemacht werden soll und wie viele gesteuert werden sollen. 
`Behaviours` ist die Liste der Behaviours die gesteuert werden sollen. 
`Objects` ist die Liste der Objekte die gesteuert werden sollen.