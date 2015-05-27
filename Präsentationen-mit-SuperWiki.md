Im Grunde eine komplett eigenständige Idee ist es, in Stud.IP ein Tool zu haben, mit dem man eine Präsentation anfertigen und sie den Teilnehmern des Kurses zeigen kann. Das bedeutet, man ersetzt ein Präsentationsprogramm wie Powerpoint oder Keynote durch Stud.IP. Das hat einige Vorteile:

* Die Folien des Vortrages sind direkt in Stud.IP verfügbar und müssen nicht nachher noch kompliziert hochgeladen werden.
* Man kann gemeinsam einen Vortrag vorbereiten, ohne sich gegenseitig die PowerPoint-Dateien per Mail zuzuschicken. Alle Änderungen anderer Personen sind zudem versioniert und können rückgängig gemacht werden.
* Man ist betriebssystemunabhängig. Keynote funktioniert nur auf dem Mac, Powerpoint nicht auf Linux. Stud.IP und SuperWiki nutzen Webtechnologien und funktionieren auf allen internetfähigen Geräten und Betriebssystemen. Das Präsentationstool des SuperWikis nutzt reine HTML5-Webtechnologien.
* Verschiedene Medien einbinden: man kann in einem Stud.IP-Wiki natürlich Bilder einbinden, aber das kann man auch in Powerpoint oder Keynote. Was man aber nur in Stud.IP machen kann, ist das Einbinden von: animierte GIFs, Code mit Syntax-Highlighting, LaTeX-Formeln, YouTube-Videos (über zusätzliches Plugin), fremde Webseiten über iFrames (ebenfalls über zusätzliches Plugin) und so weiter. Sonst musste man zum Abspielen eines Videos das Programm wechseln - mit SuperWiki geht alles direkt in der Präsentation selbst.

Vor allem letzterer Punkt sollte ein ziemliches Killerfeature sein. Ich selbst bin Mathematiker und weiß, dass Mathematiker wegen ihrer komplexen Formeln praktisch gar kein PowerPoint oder Keynote benutzen können. Stattdessen nutzen sie Beamer-TeX, was ein Zusatzpaket zu LaTeX ist. Am Ende bekommen sie dabei eine simple PDF. Da ist es klar, dass diese PDF natürlich keine weichen Übergänge von Folie zu Folie unterstützt und erst recht keine Einbindung von YouTube-Videos.

## Was man dafür machen muss

Grundsätzlich ist jede Wikiseite präsentationsfähig. Man muss nur in der Sidebar auf die "Vollbild"-Ansicht klicken. Dann vergrößert sich die Seite auf den kompletten Bildschirm ohne Ränder, die Schrift wird größer, sodass man sie auf einem Beamer besser lesen kann. Bei langen Wikiseiten muss man nur herunterscrollen, um alles lesen zu können.

Echte Präsentationen sehen aber anders aus, haben mehrere Folien, durch die man sich durchklickt. Dazu muss man im Text markieren, wo eine neue Folie anfangen soll.

    {{newpage}}

Diesen etwas kryptischen Textbaustein muss im Wikitext dort einbauen, wo die neue Folie anfangen soll. Natürlich kann und sollte man das auch mehrmals machen.

## Präsentation verschönern

Man kann die Präsentation als solches auch verbessern, indem man ein besonderes Hintergrundbild definiert. Das geht so:

    {{presentation background=https://..../studip/send_file.php top=200 font=Verdana}}

Diese Markierung schreibt man irgendwo, üblicherweise aber an den Anfang des Wikitextes. Sie kann und sollte mehrere Parameter haben. Solche Parameter werden mit einem einfachen Leerzeichen voneinander getrennt und bestehen immer aus einem Parameternamen, einem Gleichheitszeichen und dem Wert des Parameters.

| Parameter | Auswirkung |
| ------------- | ------------- |
| `background`  | Eine URL zu einem Bild, das als Hintergrund für die ganze Präsentation dient. Üblicherweise lädt man dieses Bild erst in der Stud.IP-Veranstaltung hoch und kopiert dann die URL, um sie hier einzufügen. Googlet mal im Internet nach "PowerPoint background" und ihr werdet eine Reihe von interessanten Vorlagen finden. |
| `top` | Abstand des Textes von oben in Prozent (CSS Einheit `vh`) der Bildschirmgröße. Besonders nützlich, wenn man ein Hintergrundbild definiert hat, in dem oben ein Schriftzug a´la "Institut für Numerische Mathematik Göttingen" steht. Da will man ja nicht, dass der Präsentationstext drüber ragt. Die Angabe ist in Prozent zu machen, weil Beamer oft eine unterschiedliche Auflösung haben als die Arbeitsrechner. Durch die Prozentangabe wird sichergestellt, dass die Präsentation auf allen Rechnern etwa gleich aussieht. |
| `bottom` | Abstand des Textes von unten in Prozent (CSS Einheit `vh`) der Bildschirmgröße. |
| `left` | Abstand des Textes von links in Prozent (CSS Einheit `vw`) der Bildschirmgröße. |
| `right` | Abstand des Textes von rechts in Prozent (CSS Einheit `vw`) der Bildschirmgröße. |
| `font` | Name einer besonderen Schriftart. Diese gilt natürlich nur während der Präsentation und nicht für das Wiki an sich. Und sie sollte auch auf dem Präsentationsrechner installiert sein, ansonsten kann sie nicht angezeigt werden. Falls der Name der Schriftart Leerzeichen beinhaltet, muss man hier stattdessen Unterstriche schreiben. Also aus "Bank Gothic" würde "Bank_Gothic" werden. Schriftarten mit echten Unterstrichen im Namen können leider nicht eingebunden werden, aber ich habe auch kaum derartige Schriftarten gefunden. Man könnte diese Problemschriften natürlich noch umbenennen. |
| `fontcolor` | Schriftfarbe. Bei einem dunklen Hintergrund sollte man wohl besser eine helle Schriftfarbe wählen, damit die Schrift lesbar bleibt. |

Mit diesen Parametern kann man jede Präsentation so aussehen lassen, als hätte sie gar nichts mehr mit Stud.IP zu tun. Und doch ist sie wohl dokumentiert und jederorts leicht zugänglich.

## Folienübergänge

Standardmäßig werden neue Folien weich eingeblendet. Man muss sich also um gar nichts kümmern und die Folienübergänge sind animiert. Wer sich aber trotzdem kümmern möchte und mehr Auswahl haben will bei den Übergängen, kann schreiben

    {{newpage transition=slide}}

Hier wurde wie bei ´{{presentation ...}}´ ein __optionaler__ Parameter hinzugefügt, der transition heißt und folgende Werte haben kann:

| Transition | Effekt |
|------------|--------|
| `fade` | Weicher Übergang mit Ausblenden und Einblenden der Folien. Dies ist auch der Standard, wenn kein Parameter angegeben wurde. |
| `slide` | Aktuelle Folie bewegt sich nach links aus dem Bild und die neue Folie kommt von rechts rein in das Bild. |
| `instant` | Kein Übergang, die alte Folie verschwindet einfach sofort und die neue taucht sofort auf. Manchmal auch ganz hübsch. |

## Stopp-Punkte

Manchmal möchte man, dass auf einer Folie ein Bild oder ein Text erst nacheinander angezeigt werden und nicht alles gleich auf einmal. Auch das geht mit SuperWiki. Und zwar so:

    {{stoppoint transition=slide}}

Auch hier haben wir wieder die __optionale__ Möglichkeit, einen Parameter `transition` anzugeben, der folgende Effekte haben kann:

| Transition | Effekt |
|------------|--------|
| `fade` | Weicher Übergang mit Ausblenden und Einblenden des Objektes. Dies ist auch der Standard, wenn kein Parameter angegeben wurde. |
| `slide` | Objekt bewegt sich nach links aus dem Bild und die neue Folie kommt von rechts rein in das Bild. |
| `bounce` | Das Objekt hüpft etwas auf und ab, aber nicht zuviel. |
| `puff` | Nein, das wird englisch ausgesprochen. So heißt der Effekt, wenn das Objekt erst groß und transparent ist und dann sichtbar wird und die richtige Größe annimmt. |
| `instant` | Kein Übergang, das neue Objekt taucht sofort auf. |
| `bullets` | Falls nach dem Stopp-Punkt eine Auflistung folgt, so werden die Auflistungspunkte statt mit einem Punkt vor dem Eintrag mit einem benutzerdefiniertem Bild versehen. Es muss also eine URL eines Bildes hinterlegt werden, das dann als Listen-Bullet dargestellt wird. |

Wird der Stopp-Punkt direkt vor einer Liste geschrieben, so geht SuperWiki automatisch davon aus, dass jeder Auflistungspunkt einzeln ins Bild springen soll. Hier müssen Sie also nur einen Stopp-Punkt definieren und nicht für jeden Auflistungspunkt einen.