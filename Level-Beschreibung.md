# Level Settings

Ein Level beschreibt die Größe und das Verhalten im Labyrinth.

    #Tutorial 1
    //Ganz einfach geht es los
    world	Tutorial
    name        Tutorial 1
    prefabs	SimpleCactusRocks
    startupText Finde alle Diamanten
    mazeWidth	5
    mazeHeight	1
    mazeDepth	5
    playerStart	1,0,1
    exitPos	4,0,4
    breakWalls	0
    scoreForExit	20
    maxTime	0
    lives       1
    playerProtectionTime   10
    directCell	3,0,3;Left,Forward,Right;false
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
    cellDescs	bottom	Cactus/CFloor_Grass
    cellDescs	bottom	Cactus/CFloor_Sand;0
    exit        NEXT
    deathLevel  Death.Level 1

Das `#` leitet ein Level ein. Dahinter steht der technische Name des Levels (auf diesen kann sich bezogen werden). Die Zeichen `//` stellen eine Beschreibung des Levels dar. Es können mehrere `//` Zeilen angegeben werden.
Die Anweisung `prefabs` (string) definiert welche Cell Beschreibung für dieses Level genutzt werden soll.
`world` ordnet den Level zu einer Welt zu. Die Welt kann auch aus der Cell Beschreibung kommen. Level Settings übersteuern das aber. Der `name` ist der Anzeigename für diesen Level. Der Name und die Beschreibung sind übersetzungsrelevant! Siehe Lokalisierung. 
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
* `playerStart` (MazePoint) Position wo der Spieler starten soll (mit 0 beginnend), falls nicht angegeben wird eine zufällige Position gewählt
* `exitPos` (MazePoint) Position an der der Ausgang entstehen soll (mit 0 beginnend), falls nicht angegeben wird eine zufällige Position gewählt
* `directCell` (MazePoint);[Tags];(bool) setzen bzw. löschen von Wänden an konkreter Position, markieren als nicht zu generieren durch Lobster (purer Labyrinth Generator). Tags können die Tags wie bei Prefabs sein (Left, Right,...).
* `directPrefab` 
* `startupText` text wird am Start des Levels angezeigt. (Übersetzungsrelevant! Siehe Lokalisierung)
* `cellDescs` übersteuern von Cell Beschreibung, dahinter kommt genau der Eintrag wie er in der Cell Beschreibung stehen müsste, im Bsp. wird CFloor_Grass hinzu genommen und CFloor_Sand entfernt (`0`)
* `exit` fügt einen Ausgang hinzu
 * Ziellevel oder NEXT, Position im Labyrinth oder leer, Inventaritems oder leer, exit Prefab oder leer

    exit        <levelName>|NEXT;[<point>];[<item1>[:<item1_count_needed>:<item1_count_cost>:<item1_count_get>],...];[<prefab>]
    exit        Tutorial.Tutorial1;3,0,3;GreenKey,YellowKey:2:2:0,Diamond:0:0:100;PortalExit

* `playerProtectionTime` (float) ist die Zeit in Sekunden die der Spieler keinen Schaden nehmen kann (nach Tot)
* `lives` (int) Anzahl Leben in diesen Level
* `deathLevel` (string) Name des Levels das absolviert werden muss wenn keine Leben mehr übrig (Worldname.Levelname)
* `isVisible` (bool) sagt an ob das Level in der Weltübersicht/Auswahl erscheint.. Todeslevel können so ausgeblendet werden
* `cellScore    <score(int)>;<probability(int)>` kann man in die Zellen Score generieren lassen mit entspr. Wahrscheinlichkeit
    cellScore     1;100

### Idee Level Map oder Räume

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