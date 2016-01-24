# Level und Cell Beschreibung

## Cell Beschreibung

Kann man als eine Art Theme verstehen. Hier wird definiert aus was eine Labyrinth Zelle bestehen kann.
Dazu werden Prefabs (Schablonen) benutzt die sich im Ordner Resources/Prefabs liegen müssen. Eine minimale Beschreibung sieht etwa so aus:

    #Simple
    Package=Dungeon
    world	Dungeon
    top				Ceiling
    bottom			Floor
    left			Wall_R-
    right			Wall_R+
    forward			Wall_B+
    backward		Wall_B-
    score			GemScore1;0;false;1;0
    exit			ExitCylinder
    wayPoints		WayPoint_R-;100;true;3
    wayPoints		WayPoint_R+;100;true;2
    wayPoints		WayPoint_B+;100;true;4
    wayPoints		WayPoint_B-;100;true;5

Der `#` leitet eine Beschreibung ein und gibt ihr einen Namen. Dieser Name wird dann im Level benutzt um auf diese Beschreibung zu verweisen. Eine Cell Beschreibung kann also für verschiedene Level benutzt werden.
Die Anweisung `Package=` verweist darauf, das alle folgenden Prefab-Namen im Ordner `Resources/Prefabs/<Name hinter Package>` zu finden sind. Falls nicht wird zusätzlich auch direkt in `Resources/Prefabs` geschaut.
`world` ordnet die Beschreibung zu einer Welt zu. Dies kann im Level Setting übersteuert werden.
Die Prefabs können zu Bereichen der Zelle zugeordnet werden.

    left			Wall_R-

Hier wird die Prefab `Wall_R-` an den linken Wandzellenbereich zugeordnet. Es können viele Prefabs zugeordnet werden. Eine weitere Zuordnung geschieht einfach mit:

    left			Wall_Zusatz_R-

Damit werden beide Prefabs zugeordnet und einfach per Zufall im Wandzellenbereich genutzt. Möchte man das Zufallsverhältnis beeinflussen, so kann hinter dem Prefab-Namen mit Semikolon getrennt die Wahrscheinlichkeit in Prozent 0-100 angegeben werden.

    left			Wall_R-;90
    left			Wall_Zusatz_R-;10

Hier wird häufig `Wall_R-` genutzt und seltener `Wall_Zusatz_R-`.
Wandbereiche können in einer konkreten Zelle nur genau eine Prefab haben.
Wandzellenbereiche sind `left, right, top, bottom, forward, backward`.

Besondere Bereiche sind `score, exit, wayPoints`.
Der Score Bereich definiert die einsammelbaren Punkte innerhalb der Zelle. 

    score			GemScore1;0;false;1;0

Hier muss immer nach dem Prefab-Namen (hier `GemScore1`) die Werte 0 und false gesetzt werden.
Danach definiert der nächste Wert die Punktezahl (hier 1) und der nächste Wert (hier 0) die zusätzlichen Leben.

Der Exit Bereich definiert wie der Labyrinth Ausgang aussehen soll. Auch hier können Wahrscheinlichkeiten angegeben werden um verschiedene Exits nutzen zu können.

Zusätzlich gibt es die Property Bereiche. Jeweils für die Wände und einmal für die Zelle allgemein.
Die Bereich sind: `topProps,bottomProps,leftProps,rightProps,forwardProps,backwardProps` und der allgemein Bereich `props`.
Das zuordnen einer Prefab kann hier ebenfalls mit einer Wahrscheinlichkeit versehen werden. Da die zusätzlichen Dinge z.B. eine Wandfackel davon abhängig sind ob eine Wand in dem Bereich gesetzt wurde kann dies hinter der Wahrscheinlichkeit definiert werden:

    leftProps		Prop_Torch_R-;5;true

Hier: Setze and der linken Wand mit Wahrscheinlichkeit von 5% eine Fackel.

Zusammenfassung:

    Zellbereichsname    PrefabName;Wahrscheinlichkeit_in_%;Wand_notwendig;Anzahl_Punkte;Anzahl_Leben
    string    string;int;bool;int;int

### Audio Bereich

Die AudioClips sollten Ordner `Resources/Audio/<Name hinter Package>` oder direkt in `Resources/Audio` liegen

    audioScore         GlassHitScroll6;1
    audioScore         GlassHitScroll6;5
    audioScoreReached  Ta Da
    audioLiveLost
    audioLiveAdded
    audioDamageSmall
    audioDamageMedium
    audioDamageBig
    audioGameOver
    audioHealthSmall
    audioHealthMedium
    audioHealthBig
    audioBackgroundPause
    audioBackgroundMusic
    audioBackgroundLevelEnd
    audioBackgroundLevelStart
    audioBackgroundLevelExitOpen
    audioItem         GreenKey;key1;key4;key2

`audioScore` kann mehrfach je Scorewert aufgeführt werden. Der Scorewert wird mit Semikolon hinter dem AudioClip Namen angegeben. Es wird beim Aufsammeln der am nähesten liegende genommen.

Mit `audioItem` werden Töne zu Inventarsachen zugeordnet. Die Parameter sind:

    audioItem         <InventarType>;<Audio_Bekommen>;<Audio_Nutzen>;<Audio_Ablegen>

Der InventarType ist der Name des Inventars z.B. `GreenKey`. Die Namen der 3 Audios für "Spieler hat das Ding bekommen", "Spieler benutzt das Ding" und "Spieler legt das Ding wieder ab".

## Level Settings

Ein Level beschreibt die Größe und das Verhalten im Labyrinth.

    #Tutorial 1
    //Ganz einfach geht es los
    world	Tutorial
    prefabs	SimpleCactusRocks
    mazeWidth	5
    mazeHeight	1
    mazeDepth	5
    playerStart	1,0,1
    exitPos	4,0,4
    breakWalls	0
    scoreForExit	20
    maxTime	0
    directCell	3,0,3;Left;Forward;Right;false
    directPrefab	ChestGreen_B+;3,0,3
    dayLight    0.75
    dayLightColor  255,244,214
    ambientLightColor 77,77,77
    ambientLight      0.75
    audioBackgroundPause
    audioBackgroundMusic
    audioBackgroundLevelEnd
    audioBackgroundLevelStart
    audioBackgroundLevelExitOpen
    groundColor 255,255,255
    groundTexture Sand_Tiling

Das `#` leitet ein Level ein. Dahinter steht der Name des Levels. Die Zeichen `//` stellen eine Beschreibung des Levels dar. Es können mehrere `//` Zeilen angegeben werden.
Die Anweisung `prefabs` (string) definiert welche Cell Beschreibung für dieses Level genutzt werden soll.
`world` ordnet den Level zu einer Welt zu. Die Welt kann auch aus der Cell Beschreibung kommen. Level Settings übersteuern das aber.
`mazeWidth, mazeHeight, mazeDepth` (int) legen die Größe des Labyrinths fest. Hinweis: Aktuell sollte nur eine Höhe von 1 genutzt werden. Das Labyrinth wird zwar entspr. groß generiert, aber es gibt noch keine Möglichkeit zwischen den Ebenen zu wechseln.

* `breakWalls` (int) definiert die Chance das Wände zusätzlich eingerissen werden. Damit wird das Labyrinth nicht zu monoton.
* `scoreForExit` (int) definiert wieviele Punkte gesammelt werden müssen bis der Ausgang erscheint/aktiviert wird.
* `maxTime` (int) definiert die maximale Zeit bis die notwendigen Punkte für den Ausgang gesammelt werden.
* `dayLight` (float) definiert die Helligkeit.
* `dayLightColor` (Color) definiert die Lichtfarbe (red,green,blue).
* `audioBackgroundPause`, `audioBackgroundMusic` und `audioBackgroundLevelEnd` übersteuern die audio Einstellung aus den Cell Beschreibungen.
* `groundColor` (Color) definiert die Farbe hinter/unter dem Labyrinth (Außen)
* `groundTexture` (string) Name der Texture für den Außenbereich
* `scoreBonusFactor` (float) Faktor für zusätzliche gesammelte Punkte (mehr als scoreForExit)
* `scoreTimeBonusFactor` (float) Faktor für die Punkte die man vor der maximalen Level Zeit bekommt (maxTime - time)
* `playerStart`
* `exitPos`
* `directCell`
* `directPrefab`

### Level Map

    GGGGGGGGGGGGGGGGGG
    GGGGGWWWWWWWWGGGGG
    GGGGGWE     WGGGGG
    GGGGGW B    DGGGGG
    GGGGGWT     WGGGGG
    GGGGGWWWWWWWWGGGGG
    GGGGGGGGGGGGGGGGGG

* `G` generate something
* `W` a Wall
* `D` a Door
* `B` a Boss
* `T` a Treasure Chest
* `E` the Exit