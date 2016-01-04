# Level und Cell Beschreibung

## Cell Beschreibung

Kann man als eine Art Theme verstehen. Hier wird definiert aus was eine Labyrinth Zelle bestehen kann.
Dazu werden Prefabs (Schablonen) benutzt die sich im Ordner Resources/Prefabs liegen müssen.

    #Simple
    Package=Dungeon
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

## Level Settings

Ein Level beschreibt die Größe und das Verhalten im Labyrinth.