# Story Beschreibung

`Story.txt`

    #StoryName
    begin scene 1
      begin introtext
        Bla Bla Text
      end introtext
    end scene
    begin scene 2
      begin introtext
        Bla Bla Text
      end introtext
    end scene
    begin part 1
      level Tutorial.Tutorial 1
      new exit to part 2 needed GreenKey 100xScore 
      start scene 1
      on get GreenKey scene 2
    end part
    begin part 2
    end part

#

    #Tutorial
    *Tutorial.Tutorial 1
    *Tutorial.Tutorial 2
    *Tutorial.Tutorial 3
    *Tutorial.Tutorial 4
    #Dungeon
    *Dungeon.Level 1
    exit     Dungeon.Level 99
    *Dungeon.Level 2
    *Dungeon.Level 99

* `#` neue Story einleiten mit technischen Namen
* `*` neuen Teil einleiten mit kompletten Namen des Levels (Welt.Levelname)
* einfache Zeilen zum übersteuern bzw. ergänzen des Levels
