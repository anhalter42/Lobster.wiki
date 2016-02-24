# Cell Beschreibung

Kann man als eine Art Theme verstehen. Hier wird definiert aus was eine Labyrinth Zelle bestehen kann.
Dazu werden Prefabs (Schablonen) benutzt die sich im Ordner Resources/Prefabs liegen müssen. Eine minimale Beschreibung sieht etwa so aus:

    #Simple
    Package=Dungeon
    prefabSize	1,1,1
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
Als Vereinfachung kann man mehrere Prefabnamen mit Komma getrennt angeben. Diese haben dann natürlich alle die gleichen Werte.

    bottom              Floor1,Floor2,Floor3,Floor4

Zusammenfassung:

    Zellbereichsname    PrefabName;Wahrscheinlichkeit_in_%;Wand_notwendig;Anzahl_Punkte;Anzahl_Leben
    string    string;int;bool;int;int

Mit `prefabSize` kann die Größe/Dimension einer Zelle und damit auch der hier definierten Prefabs eingestellt werden. Standard ist 1,1,1. Das bedeutet eine Zelle hat die Dimension 1x1x1. Wenn man 2,1,2 einstellt, ist eine Zelle doppelt so breit und doppelt so tief, aber genauso hoch.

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

Cell Beschreibungen können auf bestehende Beschreibungen aufbauen. Man kann einen Beschreibung definieren mit audio und Grundwänden usw.. Nun kann man darauf mehrere weitere Beschreibungen definieren, welche ergänzende Properties hinzufügen.
Mit `BasedOn=` kann auf den Namen einer zuvor definierten Cell Beschreibungen sich bezogen werden. Alle Einstellungen werden von dieser übernommen.
Bsp:

    #SimpleWays
    wayPoints		WayPoint_R-;100;true;3
    wayPoints		WayPoint_R+;100;true;2
    wayPoints		WayPoint_B+;100;true;4
    wayPoints		WayPoint_B-;100;true;5

    #Simple    
    BasedOn=SimpleWays
    Package=Dungeon
    world	        Dungeon
    top			Ceiling
    bottom		Floor
    left		Wall_R-
    right		Wall_R+
    forward		Wall_B+
    backward		Wall_B-
    score		GemScore1;0;false;1;0
    exit		ExitCylinder