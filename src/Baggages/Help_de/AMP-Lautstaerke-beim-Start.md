### Lautstärke beim Start

Legt fest, was mit der Lautstärke passiert, sobald der Verstärker erreichbar ist: nach einem Neustart des Moduls und wenn der Verstärker nach einem Ausfall wieder antwortet.

##### Einschaltlautstärke setzen

Das Modul sendet ca. 1 s nach der Alive-Erkennung die Einschaltlautstärke, bei aktivierter Tag-/Nacht-Funktion die Lautstärke für Tag bzw. Nacht. Läuft bereits eine Wiedergabe oder ist der Kanal gesperrt, wird nichts gesendet.

##### Letzte Lautstärke beibehalten

Das Modul ändert die Lautstärke beim Start nicht. Es gilt die Lautstärke, die sich der Verstärker selbst gemerkt hat. Ohne Tag-/Nacht-Funktion wird deshalb keine Einschaltlautstärke angezeigt.
Bei aktivierter Tag-/Nacht-Funktion wird die Tag- bzw. Nachtlautstärke weiterhin gesendet, wenn das Objekt "Tag / Nacht" nach dem Start ein Telegramm empfängt.

Telegramme auf "Tag / Nacht", die vor dem Start eintreffen (z.B. Antworten auf "Lesen bei Init"), legen nur fest, ob Tag oder Nacht gilt.
Eine Start-Szene mit eigener Lautstärke wird danach ausgeführt und überschreibt die Lautstärke in beiden Fällen.

