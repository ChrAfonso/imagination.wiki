Folgendes im Projektordner/.git/config (im texteditor öffnen) unten einfügen (Pfad zu Unity5 nachschauen und anpassen):

`[merge]`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tool = unityyamlmerge`  
  
`[mergetool "unityyamlmerge"]`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`trustExitCode = false`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cmd = 'C:/Program Files/Unity5/Editor/Data/Tools/UnityYAMLMerge.exe' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGE`  