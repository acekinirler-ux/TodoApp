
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
Was ist der Unterschied zwischen git restore und git restore --staged?

git restore: Setzt die Datei auf den letzten Stand in der Staging Area (falls kein Stand in Staging Area vorhanden in der Commit Historie) zurück. Meine Änderungen werden dabei überschrieben.

git restore --staged: Entfernt Datei aus Staging Area (git add wird zurückgesetzt)

3.2:
Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?

git restore: Alles was nach dem letzten commit geändert und nicht commited wurde, geht verloren.

git restore --staged: Verliert keine Änderungen, hebt sie nur in der Staging Area auf.

Szenario 4 - Fragen:

4.1:
Warum verwendet man Branches?

Eigene Entwicklungslinie innerhalb des Repositories. Wird verwendet, um die main Branch nicht zu verändern.

4.2:
Was passiert mit den Dateien beim Wechsel zwischen Branches?

Die Dateien im wd werden durch den Stand des neuen Branches ergänzt. 
Die Commits der anderen Branches bleiben im Repository erhalten. Nicht committete Änderungen werden mitgenommen, sofern es keinen Konflikt gibt.

4.3:
Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?

- Hauptbranch bleibt stabil und lauffähig.
- Unfertige Änderungen stören Hauptbranch nicht
- Parallele und unabhängige Bearbeitung der einzelnen Branches.
- Historie bleibt dennoch übersichtlich, weil zusammengehörige Commits gebündelt sind.

Szenario 5 - Fragen:

5.1 Was passiert bei einem Merge?
Änderungen eines Branches werden in den aktuellen Branch eingeführt. Wenn sich zwei BRanches unterschiedlich entwickelt haben (ist hier der Fall: main-branch hatte eine neuere Readme Datei und feature-priorities hatte die neuen Prioritäten in todo.txt), vergleich Git beide Stände und nimmt in beiden Branches die Änderungen mit ein in den Merge.

5.2 Was versteht man unter einem Fast-Forward-Merge?
Unser Zielbranch (in unserem Fall main) darf keine neuen Commits verglichen mit dem Quellbranch (feature-priorities) erhalten. Git nimmt dann die Änderungen des Quellbranches und fügt sie in die Zielbranch ein.

5.3 Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?
Weil die Änderungen samt Commits nach einem erfolgreichen Merge in der neuen Branch gespeichert sind. Das Löschen eines alten Branches, welches keinen Zusatznutzen mehr bietet, sorgt für mehr Sauberkeit in der Repository.

Szenario 6 - Fragen:


6.1 Wann entsteht ein Merge-Konflikt?
Wenn zwei Branche dieselbe Zeile einer Date unterschiedlich ändern und Git nicht entscheiden kann, welche der beiden Änderungen die richtige ist.

6.2 Wie kennzeichnet Git widersprüchliche Änderungen?
Mit <<<<<<<< HEAD ----------   feature-layout >>>>>>>>

6.3 Wie kann ein Merge-Konflikt aufgelöst werden?
Manuell ändern



Szenario 7 - Fragen:

7.1 Wie funktioniert git revert?
Die Änderungen eines bestimmten Commits (in unserem Fall der letzte COmmit) werden in umgekehrter Reihenfolge auf aktuellen Stand angewendet. Das bedeutet: Neuer Stand - alter Commit.

7.2 Warum wird beim Revert ein neuer Commit erzeugt?
Weil ein git revert im Grunde genommen auch eine Änderung ist.

7.3 Unterschied zwischen git revert und git reset?

git revert: Neuer Commit wird erstellt. Eine "Aufhebung" einer alten Änderung wird sozusagen als ein neuer Commit behandelt. Die Historie belibt dennoch erhalten. Somit ist diese Variante sicher für bereits veröffentlichte Commits.

git reset: 
Spult die Zeit mehr oder weniger bis zum gewünschten Commit zurück. Dadurch existieren ggf. alle Commits nach dem gewünschten Commit nicht mehr. Git reset verändert somit die Historie.


Szenario 8 - Fragen:

8.1 Wozu dient git stash?
Nicht committete Änderungen (egal ob im wd oder in der Staging Area) können im Stash zwischengespeichert werden. Änderungen gehen nicht verloren.

8.2 Wann ist Stashing sinnvoll?
Für Situationen, wie in diesem Szenario hier.

8.3 Unterschied zwischen git stash apply und git stash pop

git stash apply: Stellt Änderungen wieder im wd oder in der Staging Area wider her, aber der Eintrag im Stash-Zwischenspeicher bleibt trotzdem erhalten.
git stash pop: Löscht den Eintrag in stash und packt sie wieder in die Staging Area oder in den wd.

Szenario 9 - Fragen:

9.1 Unterschied zwischen lokalem und Remote-Repository
Remote-Repository liegt auf einem externen Server. Dien als zusätzliche Absicherung und Austauschpunkt für untersch. Software Entwickler in einem Projekt.

9.2 Unterschied zwischen git fetch und git pull

git fetch: Lädt neue Commits aus dem Server (Remote Repository) herunter, ändert aber nichts an wd oder meiner branch.
git pull: Zieht den letzten Commit aus dem Server (Remote Repository) in meinen lokalen Rechner und übernimmt sie gleich in die aktuelle Branch.

9.3 Was passiert bei git push?

Neue commits werden in das Remote Repository hochgeladen bzw. direkt gemerged. Wenn das Remote-Repository neue commits hat, die ich lokal (wd oder in meiner branch) nicht habe, muss ich zuerst einen pull ausführen, danach einen push.


Szenario 10 - Fragen:

10.1 Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?

Jeder Entwickler klont das gemeinsame Remote-Repository und arbeitet in einem eigenen lokalen Repository, meist auf einem eigenen Feature-Branch. So stören sich die Änderungen nicht gegenseitig. Die Ergebnisse werden per git push auf das Remote-Repository übertragen und über Pull bzw. Merge Requests in den Hauptbranch integriert. 

10.2 Welche Aufgabe haben Pull Requests bzw. Merge Requests?

Pull Request: Anfrage, die Änderung eines Branches in eine andere zu übernehmen.

10.3 Warum sollte der Hauptbranch möglichst stabil bleiben?
Der Hauptbranch ist die Grundlage für alle weiteren Entwicklungen und meist auch für Releases. Der Main Branch ist sozusagen der Teil, bei dem man davon ausgehen kann, dass alle Funktionen fertig und fix sind. Andere Branchen dienen als Unterstützung, um bspw. Beta Funktionen zu bauen und später zu entscheiden, ob und wie man sie am besten in den main Branch aufnimmt.

