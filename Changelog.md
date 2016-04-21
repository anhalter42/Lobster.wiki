# Changelog

## 21.4.2016

* Sprites in Top Ansicht Generator
* Sprites Ordner in den Themes

## 17.4.2016

* Erster Versuch für Prefabs Sprites in Top Ansicht zu erstellen für Map und LevelEditor

## 11.4.2016

* Maze Algo Seite mit Panel Animation versehen

## 9.4.2016

* in Level Settings cellScore hinzu um zu definieren welche Score Objekte automatisch erzeugt werden sollen
* Score 1 in jeder Zelle wird nicht mehr generiert

## 4.4.2016

* Weg-Finde-Algo für kürzesten Weg implementiert. Wird für die Exits WayPoints und auf "Über" Seite genutzt.

## 1.4.2016

* Auf Maze Algo Seite Wegfinde Anzeige hinzu 

## 31.3.2016

* Maze Algo Seite verbessert (Break Walls hinzu usw.)
* Maze BugFixes 
* TextureUtils BugFixes DrawRect + DrawMazeCell
* Beim Prefab Auswählen für die Zellen werden nun im Vorfeld die Tag-Bedingungen geprüft.
 * dadurch können auch Prefabs für Wände Bedingungen enthalten

## 30.3.2016

* Maze Algorithmus Erklärung in extra Scene.. Auf Haupt Seite bei About erreichbar.
 * Break Walls noch nicht vollständig integriert

## 29.3.2016

* Mini Map performance Verbesserung, smooth movement 
* Maze mit Changed Event versehen
* 2x2 Dungeon Theme BugFixes mit Exit

## 28.3.2016

* Mini Map bug fixes + texture mode
* Map Modifier mit texture mode und "show only if player was here"

## 27.3.2016

* Mini Map
* LevelController hält komplette Map Texture zu Debugzwecken
* MapModifier für Prefabs um eine Darstellung auf der Map zu erhalten
 * in Arch, Chest, Exit eingebaut

## 17.3.2016

* Update auf Unity Version 5.3.4f1

## 13.3.2016

* CellComponent erhält Bounding Boxes für alle Unterobjekte, damit kann nun entschieden werden ob es Überlappungen gibt (nur AABB (Box))
* PrefabConditions hat Eigenschaft checkMeshBounds die auch ausgewertet wird
 * nun kann beim Einfügen eines Objektes geprüft werden ob es auch "reinpasst"
* CellComponentEditor fügt Debugoptionen für Bounding Boxes hinzu
 * Auf CellObjekt stehen, dann hat man im Inspector MeshComponent einige Optionen

## 10.3.2016

* Ordner Ressourcen umstrukturiert, Themes in einzelne Ordner
 * Pfade in Levels.txt + CellDescs.txt werden entspr. interpretiert

## 3.3.2016

* weiter an Ordnerstruktur gearbeitet

## 1.3.2016

* Neue Ordnerstruktur begonnen
* Roter und Goldener Schlüssel in Kiste und Inventar hinzugefügt

## 28.2.2016

* Issue #10 fixed
* Inventarsystem UI Anzeige weiter entwickelt
* Schaden (DamageData) wird per default nur noch einmal abgezogen
* Alter von Component PrefabCondition wird ausgewertet

## 25.2.2016

* Bugfix maxTime Auswertung und Bonusberechnung
* Player Position bei Levelstart verbessert

## 24.2.2016

* Size für Prefabs, damit können größere Prefabs in größere Zellen gebaut werden

## 21.2.2016

* UI Test mit Icons an Buttons (Play, Pause, Stop)
* Particle Effect Texturen hinzu

## 20.2.2016

* GameOptions eingeführt zum Speichern einfacher Einstellungen wie Lautstärke und FPS Anzeige (Taste F)
* Daten im Profile werden jetzt übernommen (Alter, Name) Issue #8
* Inventaranzeige begonnen, Items werden entspr. angezeigt. Es fehlt noch die Anzeige der Anzahl von dem Item

## 17.2.2016

* FPS Anzeige im Spiel (noch ohne Option für Anzeige an/aus)

## 16.2.2016

* Bugfix nach Todes Level Game Over

## 15.2.2016

* `isVisible` in LevelSettings
* UI Navigation fixes

## 14.2.2016

* Todeslevel eingebaut und Rückkehr ins Level

## 13.2.2016

* TodesLevel (Lava) Designed
* Death Mode und Steuerung (noch nicht fertig)

## 11.2.2016

* Sprachauswahl hinzu
* erste Stories hinzu

## 9.2.2016

* `playerProtectionTime` hinzu
* `lives` hinzu
* (De)ActivatePlayerProtection hinzu in LevelController
* PlayerDied + Death hinzu
* einfaches Game Over hinzu

## 8.2.2016

* LevelSettings `cellDescs` hinzu, damit man spezifisch Cell Beschreibung übersteuern kann
* `deathLevel` in LevelSettings ergänzt (noch ohne Auswertung)
* `exit` in LevelSettings ergänzt
* Exit Prefabs werden automatisch mit den "Exit" Befehl bestückt. Sie sollten es nicht mehr selbst haben. Sie sollten eine MultiActivator Component haben

## 7.2.2016

* ArchDoor Mit Hinge Joint und Ton
* AudioOnMove Script um bei Bewegung von Objekten Töne zu machen
* Bei verschiedene Prefabs die Conditions weiter angepasst

## 6.2.2016

* Inventarsystem, `Inventory.txt`
* Inventaranzeige, Beispiel GreenKey
* Lokalisierung für UI + Code, `Text.German.txt` ...
* Lokalisierung für Levelbeschreibungen

## 5.2.2016

* `BasedOn` in CellDesc ergänzt, Beschreibungen können nun auf vorhandene Beschreibungen aufbauen und erweitern
* UI fixes
* Player Winston im PlayerProfile hinzugefügt 

## 4.2.2016

* Issue #5 mehrere Prefabnamen mit gleichen Werten in einer Zeile angebbar
* Vorbereitung für baseOn Cell Beschreibungen `baseOn`.. noch nicht fertig

## 2.2.2016

* Funktion zum Anzeigen von Text im Spiel, `Toast`.
* MultiActivator mit `Controlled Methods` versteht nun `Toast;<text>[;<title>[;<time>]]` um einen Text im Spiel anzuzeigen
* LevelSetting: mit `startupText` kann ein Text beim Start eines Levels angegeben werden
* UI fixes:
 * ausgewählter Spieler wird nun auch als Spieler übernommen (Profile, Spiel usw.)
 * Scaling und Navigation fixes