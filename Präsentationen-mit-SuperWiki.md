Im Grunde eine komplett eigenständige Idee ist es, in Stud.IP ein Tool zu haben, mit dem man eine Präsentation anfertigen und sie den Teilnehmern des Kurses zeigen kann. Das bedeutet, man ersetzt ein Präsentationsprogramm wie Powerpoint oder Keynote durch Stud.IP. Das hat einige Vorteile:

* Die Folien des Vortrages sind direkt in Stud.IP verfügbar und müssen nicht nachher noch kompliziert hochgeladen werden.
* Man kann gemeinsam einen Vortrag vorbereiten, ohne sich gegenseitig die PowerPoint-Dateien per Mail zuzuschicken. Alle Änderungen anderer Personen sind zudem versioniert und können rückgängig gemacht werden.
* Man ist betriebssystemunabhängig. Keynote funktioniert nur auf dem Mac, Powerpoint nicht auf Linux. Stud.IP und SuperWiki nutzen Webtechnologien und funktionieren auf allen internetfähigen Geräten und Betriebssystemen. Das Präsentationstool des SuperWikis nutzt reine HTML5-Webtechnologien.
* Verschiedene Medien einbinden: man kann in einem Stud.IP-Wiki natürlich Bilder einbinden, aber das kann man auch in Powerpoint oder Keynote. Was man aber nur in Stud.IP machen kann, ist das Einbinden von: animierte GIFs, Code mit Syntax-Highlighting, LaTeX-Formeln, YouTube-Videos (über zusätzliches Plugin), fremde Webseiten über iFrames (ebenfalls über zusätzliches Plugin) und so weiter. Sonst musste man zum Abspielen eines Videos das Programm wechseln - mit SuperWiki geht alles direkt in der Präsentation selbst.

## Was man dafür machen muss

Grundsätzlich ist jede Wikiseite präsentationsfähig. Man muss nur in der Sidebar auf die "Vollbild"-Ansicht klicken. Dann vergrößert sich die Seite auf den kompletten Bildschirm ohne Ränder, die Schrift wird größer, sodass man sie auf einem Beamer besser lesen kann. Bei langen Wikiseiten muss man nur herunterscrollen, um alles lesen zu können.

Echte Präsentationen sehen aber anders aus, haben mehrere Folien, durch die man sich durchklickt. Dazu muss man im Text markieren, wo eine neue Folie anfangen soll.

    {{newpage}}

Diesen etwas kryptischen Textbaustein muss im Wikitext dort einbauen, wo die neue Folie anfangen soll. Natürlich kann und sollte man das auch mehrmals machen.

## Präsentation verschönern

Man kann die Präsentation als solches auch verbessern, indem man ein besonderes Hintergrundbild definiert. Das geht so:

    {{presentation background=https://..../studip/send_file.php top=200 font=Verdana}}

Diese Markierung schreibt man irgendwo, üblicherweise aber an den Anfang des Wikitextes. Sie kann und sollte mehrere Parameter haben.

| Parameter | Auswirkung |
| ------------- | ------------- |
| background  | Eine URL zu einem Bild, das als Hintergrund für die ganze Präsentation dient. Üblicherweise lädt man dieses Bild erst in der Stud.IP-Veranstaltung hoch und kopiert dann die URL, um sie hier einzufügen. Googlet mal im Internet nach "PowerPoint background" und ihr werdet eine Reihe von interessanten Vorlagen finden. |
| top | Abstand des Textes von oben in Pixeln. Besonders nützlich, wenn man ein Hintergrundbild definiert hat, in dem oben ein Schriftzug a´la "Institut für Numerische Mathematik Göttingen" steht. Da will man ja nicht, dass der Präsentationstext drüber ragt |
| bottom | Abstand des Textes von unten in Pixeln. |
| left | Abstand des Textes von links in Pixeln. |
| right | Abstand des Textes von rechts in Pixeln. |
| font | Name einer besonderen Schriftart. Diese gilt natürlich nur während der Präsentation und nicht für das Wiki an sich. Und sie sollte auch auf dem Präsentationsrechner installiert sein, ansonsten kann sie nicht angezeigt werden. |
| fontcolor | Schriftfarbe. Bei einem dunklen Hintergrund sollte man wohl besser eine helle Schriftfarbe wählen, damit die Schrift lesbar bleibt. |


| Content Cell  | Content Cell  |