# Anwenderhandbuch COVe


## Start der Anwendung

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Start.png" align="right" width="33%" height="33%"></img>

⚠ Benutzten Sie die aktuelle Version des Firefox (Firefox 60).

Nach erfolgreicher Anmeldung über eine Anmeldemaske, öffnet sich die Anwendung mit der Seite "Person erstellen"  
<br>
<br>


## Zurücksetzen der Anwendung

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Reload.png" align="right" width="15%" height="15%"></img>

Sollte die Anwendung hängen, ein Fehler auftreten oder ein Zurücksetzen der Eingabe gewünscht sein, nutzen Sie den Neu-Laden-Knopf des Browsers.

<br>


## Person erstellen

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Datepicker.png" align="right"></img>

Auf der Seite "Person erstellen", können Sie alle Daten zu einer Person einschließlich mehrerer Kontakte und mehrerer Proben erfassen.

Die Felder Kategorie, Name und Vorname müssen mindestens gefüllt sein, um speichern zu können.

Sie können die gesamte Seite mit der ↹ -Taste (Tab) durchgehen. Dropdown-Listen können Sie mit den Pfeiltasten ← → ↑ ↓ bedienen. Datumsfelder können Sie direkt eingegeben (sinnvoll für Geburtsdatum) oder durch hineinklicken mittels Datepicker (sinnvoll für Quarantäne).

Sie speichern die kompletten Daten mit dem Speichern-Knopf ganz unten auf der Seite.

<br>

## Kontaktpersonen erfassen

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Preview-Kontakt.png" align="right" width="48%" height="48%"></img>

Im Bereich "In Kontakt mit" unten auf der Seite "Person erstellen" wird mit dem +Anlegen-Knopf ein Formular geöffnet, um einen Kontakt hinzuzufügen.

Es können bereits erfasste, also bestehende Kontaktpersonen zugeordnet oder neue Kontaktpersonen erstellt werden, die in beiden Fällen nach dem Speichern direkt zugeordnet sind.

Ohne den Kontakttyp lässt sich der Vorgang nicht abschließen.

Der Vorgang muss für jede Kontaktperson wiederholt werden. Eine neu erstellte Kontaktperson wird analog zu einer Person erstellt und auch so in CoVe gespeichert.

⚠ Wenn Sie die Kontaktperson speicher, bleibt diese in der Datenbank, auch wenn die Index-Person nicht gespeichert wird.

<br>
<br>

## Probe erfassen

Im Bereich "Proben" unten auf der Seite "Person erstellen" wird mit dem +Anlegen-Knopf ein Formular geöffnet, um eine Probe hinzuzufügen.  Wichtig ist das Ergebnis der Probe, um den Vorgang abschließen zu können. Der Vorgang muss für jede Probe wiederholt werden. 


## Personen suchen

Auf der Seite "Personen suchen" können Personen nach Namen und Vornamen sowie nach Kategorie gesucht werden. Der Suchbegriff für Vor- und Nachname wird auch in beiden Attributen gesucht. Die Suche ist "fuzzy", d.h. es werden auch ähnliche Ergebnisse geliefert. Beispiel: Ich suche "Ger" und es werden auch Namen ausgegeben, die "der" enthalten.

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Suche.png"></img>

<br>

## Person bearbeiten

Um eine in CoVe bereits erfasste Person zu bearbeiten, muss die Person zuerst gesucht werden. Hat man sie im Suchergebnis gefunden, wählt man an der Person den Bearbeiten-Knopf. Danach öffnet sich eine Seite "Person bearbeiten", die sich gleich verhält wie die Seite "Person erstellen".

<br>

## Person löschen

Um eine in CoVe bereits erfasste Person zu bearbeiten, muss die Person zuerst gesucht werden. Haben Sie die Person im Suchergebnis gefunden, wählen Sie an der Person den Löschen-Knopf. 

Personen werden nicht gelöscht, solange Kontaktpersonen gespeichert sind. Sie müssen zuerst alle Kontaktpersonen löschen.

<br>

## Abschluss Index

In dieser Ansicht befindet sich ein Button "Nächstes Abschlussgespräch starten", der die nächste Indexperson auswählt, die noch kein Abschlussgespräch hatte und deren Quarantäne-Ende am vorgegebenen Datum oder später liegt als im Selektionsfeld "Quarantäne-Ende ab" festgelegt.  Diese Person wird dem aktuellen Sachbearbeiter zugeordnet und erscheint für alle anderen nicht mehr in der Tabelle darunter, damit nicht die selbe Person mehrfach angerufen wird. Die Sortierung erfolgt nach dem Quarantäne-Ende aufsteigend, so dass die Personen, die dringender anzurufen sind, zuerst kontaktiert werden.

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Anrufliste-Abschlussgespraeche.png"></img>

<br>

## Pop-Up Quarantäne Abschlussgespräch

Wird auf den Button "Nächstes Abschlussgespräch starten" geklickt, öffnet sich ein Popup für die anzurufende Person.

Die oberen Felder dienen nur zur Information, während das Quarantäne-Ende-Datum und die beiden Kommentarfelder bearbeitet werden können.

Ist der Sachbearbeiter mit dem Anruf fertig oder konnte die Person nicht erreichen, speichert er seine Eingaben mit dem entsprechenden Button. Dadurch wird diese Person mit dem aktuellen Datum als "kontaktiert" markiert bzw. bei Nicht-Erreichen in einer Stunde wieder zum Anruf vorgelegt.

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Popup-Telefonat-index-Ausschnitt.png"></img>

<br>

## Abschluss KP

Die Funktionalität dieser Seite einschließlich des Pop-Ups ist identisch zu der Seite Abschluss Index, nur dass hier ausschließlich Kontaktpersonen bearbeitet werden können.

<br>

## Täglicher Anruf der Indexpersonen

In dieser Ansicht wird eine Fortschrittsanzeige angezeigt, die die am aktuellen Tag erledigten täglichen Anrufe anzeigt.

Darunter befindet sich ein Button um automatisch die "nächste" Indexperson auszuwählen. Diese Person wird dem aktuellen Sachbearbeiter zugeordnet und erscheint für alle anderen nicht mehr in der Tabelle darunter.

In der Tabelle sind alle Indexpersonen zu finden die heute noch nicht angerufen wurden und noch keinem Sachbearbeiter zugeteilt wurden.

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Anrufliste-Indexpersonen.png"></img>

<br>

## Pop-Up Tägliches Gespräch mit Indexperson

Wird auf den Button "Nächste freie Indexperson anrufen" öffnet sich ein Pop-Up für die anzurufende Person mit der gleichen Funktion wie das Pop-Up für die Abschlussgespräche.

Ist der Sachbearbeiter mit dem Anruf fertig oder konnte die Person nicht erreichen, speichert er seine Eingaben mit dem entsprechenden Button. Dadurch wird diese Person mit dem aktuellen Datum als "kontaktiert" markiert bzw. bei Nicht-Erreichen in einer Stunde wieder zum Anruf vorgelegt.

<br>

## Anrufplanung

In dieser Ansicht lassen sich Personen selektieren, die morgen oder früher Quarantäneende haben und mit denen Abschlussgespräche geführt werden müssen. Die Selektion kann als CSV exportiert werden, um es externen Dienstleistern zur Verfügung zu stellen, die keinen Online-Zugang zu COVe haben. Die selektierten Personen werden aus der Liste der Abschlussgespräche entfernt. Es wird also davon ausgegangen, dass die Liste korrekt abgearbeitet wird. Die Ergebnisse der Telefongespräche können von einem Mitarbeiter mit Online-Zugang zu COVe nachdokumentiert werden.

<img src="https://github.com/it-at-m/cove-frontend/blob/master/img/Anrufplanung.png"></img>

Die exportierte CSV-Datei sollte mit Libre Office Calc und dem Format Unicode (UTF-8) geöffnet werden, um auch Umlaute und ggf. lateinische diakritische Zeichen korrekt darzustellen.

<br>

## Bericht erstellen

Unter dem Menüpunkt "Bericht erstellen" kann man einen einfachen Bericht erstellen lassen.
