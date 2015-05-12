Im Grunde eine komplett eigenständige Idee ist es, in Stud.IP ein Tool zu haben, mit dem man eine Präsentation anfertigen und sie den Teilnehmern des Kurses zeigen kann. Das bedeutet, man ersetzt ein Präsentationsprogramm wie Powerpoint oder Keynote durch Stud.IP. Das hat einige Vorteile:

* Die Folien des Vortrages sind direkt in Stud.IP verfügbar und müssen nicht nachher noch kompliziert hochgeladen werden.
* Man kann gemeinsam einen Vortrag vorbereiten, ohne sich gegenseitig die PowerPoint-Dateien per Mail zuzuschicken. Alle Änderungen anderer Personen sind zudem versioniert und können rückgängig gemacht werden.
* Man ist betriebssystemunabhängig. Keynote funktioniert nur auf dem Mac, Powerpoint nicht auf Linux. Stud.IP und SuperWiki nutzen Webtechnologien und funktionieren auf allen internetfähigen Geräten und Betriebssystemen.

## Was man dafür machen muss

Grundsätzlich ist jede Wikiseite präsentationsfähig. Man muss nur in der Sidebar auf die "Vollbild"-Ansicht klicken. Dann vergrößert sich die Seite auf den kompletten Bildschirm ohne Ränder, die Schrift wird größer, sodass man sie auf einem Beamer besser lesen kann. Bei langen Wikiseiten muss man nur herunterscrollen, um alles lesen zu können.

Echte Präsentationen sehen aber anders aus, haben mehrere Folien, durch die man sich durchklickt. Dazu muss man im Text markieren, wo eine neue Folie anfangen soll.

    {{newpage}}

Diesen etwas kryptischen Textbaustein muss im Wikitext dort einbauen, wo die neue Folie anfangen soll. Natürlich kann und sollte man das auch mehrmals machen.

## Präsentation verschönern

Man kann die Präsentation als solches auch verbessern, indem man ein besonderes Hintergrundbild definiert. Das geht so:

    {{presentation background=https://..../studip/send_file.php top=200 font=Verdana}}

Diese Markierung schreibt man irgendwo, üblicherweise aber an den Anfang des Wikitextes.