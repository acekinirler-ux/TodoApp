
Szenario 1 - Fragen:

1.1: 
Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?

Eine WOrking Directory ist ein Ordner in meinem lokalen Speicher (lokale Festplatte). Staging Area ist eine lokale Vormerkliste (ein Index), die speichert, was in den Commit kommt. Eine Repository ist ein lokaler Ordner mit der gesamten Commit Historie. Eine Kopie davon kann als Remote-Repository auf Github liegen und per push synchronisiert werden.

1.2: 
Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?


Damit sie in die Staging Area (Vormerkliste) kommen und dann mit git commit in das Repository. Man kann übrigens entscheiden, welche Dateien und Änderungen in welcher Reihenfolge hinzugefügt werden, während man ungestört lokal weiterarbeiten kann. 

1.3:
Welche Informationen werden in einem Commit gespeichert?

Man speichert quasi einen Snapshot des Projektzustands auf git(samt Dateibaum). Commit-Zeitpunkt, Username und Email, Commit Message, Verweis welchem Eltern-Commit dieser angehört und eine indeutige ID sind ebenfalls mitenthalten.




Szenario 2 - Fragen:

2.1:
Was zeigt git diff an?

git diff zeigt den Unterschied zwischen meinem working directory und der Staging Area. Also alle Änderungen, die ich noch nicht mit git add der Staging Area hinzugefügt habe.

2.2:
Worin unterscheiden sich git diff und git diff --staged?

Vergleicht aktuelle Stagin Area (git add) mit dem letzten commmit (git commit -m)

2.3:
Warum sind aussagekräftige Commit-Nachrichten wichtig?
 Macht die Historie nachvollziehbar für den Leser


 Szenario 3 - Fragen:

 3.1:

 





