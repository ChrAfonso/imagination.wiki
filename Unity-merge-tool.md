Folgendes im Projektordner/.git/config (im texteditor öffnen) unten einfügen (Pfad zu Unity5 nachschauen und anpassen):

`[merge]`  
        `tool = unityyamlmerge`  
  
`[mergetool "unityyamlmerge"]`  
        `trustExitCode = false`  
        `cmd = 'C:/Program Files/Unity5/Editor/Data/Tools/UnityYAMLMerge.exe' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGE`  