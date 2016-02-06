# Übersetzung

Dateien:

- `Text.German.txt`
- `Text.English.txt`

# Format

     Play=Spielen
     Resume=Fortsetzen
     Exit=Abbrechen
     Score=Punkte {0}

# Wie werden Leveltexte übersetzt?

Zur `Levels.txt` muss für jede Sprache eine Datei mit dem Schema `Levels.<Sprache>.txt` (Bsp. `Levels.German.txt`) angelegt werden.
Hier sollten alle Texte definiert werden, die im Level sind. 
Am besten sind die Texte aus der `Levels.txt` zu entfernen und in die Sprachdateien zu packen. Die Dateien sind genauso aufgebaut wie die eigentliche Levelbeschreibung. Anstelle des einfachen technischen Namens hinter `#` muss der komplette Name mit der Welt angegeben werden.
Bsp:

    #Tutorial.Tutorial 1
    name           Einführung 1
    startupText    Sammle alle Diamanten ein!

