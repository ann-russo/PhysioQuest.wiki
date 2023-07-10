# Diary 1
## 14.03
Ausarbeitung der ersten Version von unseren Requirements und Besprechung der genannten Punkte von Meike. Wir haben die genannten Punkte in Must Kriterien, Should Kriterien, Could Kriterien und Wont Kriterien eingeteilt. Dabei haben wir bemerkt, dass wir noch sehr schwer einschätzen können welche Dinge gut umsetzbar sind da wir uns in Kotlin noch nicht gut auskennen. Auch die Arbeitszeit lässt sich einstweilen noch schlecht einschätzen. Allerdings freuen wir uns schon aufs implementieren und die Zusammenarbeit funktioniert sehr gut. 20:00 Uhr bis ca 22:00 Uhr

# Dairy 2
## 17.03
Besprechung mit Georg und anschließendes Überarbeiten der Requirements. Wir haben diese Spezifiziert und in das Rupp Template übersetzt. Dabei haben wir auch bemerkt das wir nicht unter jedem Requirement das selbe verstanden haben. Deswegen haben wir diese noch einmal besprochen und auch spezifiziert. 17:30 bis ca. 20:00 Uhr

# Diary 3
## 27.03
Wir haben noch einmal kurz die Kommentare von Meike besprochen und sind noch auf ein paar Kleinigkeiten gekommen die wir genauer spezifiziert haben. Danach haben wir eine Zeiteinteilung in T-Shirt Größen gemacht. Es hat sich dabei rausgestellt das wir hier auch noch einige Uneinigkeiten gehabt haben, deswegen haben wir verdeckt abgestimmt und bei größerer Uneinigkeit nochmal den Punkt genau durchgesprochen. Christoph und Anastasiya hatten dabei echt gute Ideen und konnten das Projekt echt gut weiterbringen. Am Ende haben wir nun echt schon einen guten Überblick über die App und wollen uns noch einmal mit Meike absprechen um die letzten Weich zu stellen.

# Diary 4
## 17.4
Leider hat Christoph das Semester unerwartet nicht geschafft. Deswegen müssen wir nun die Requirements etwas abändern damit es für zwei Leute die Neulinge in der Sprache Kotlin sind, realistisch ist, es rechtzeitig umzusetzen. Wir überlegen nun welche Requirements um geschoben werden und setzen einmal das Projekt auf um mit der Basis Implementierung beginnen zu können.

# Diary 5
## 21.4
Heute Haben wir die Requirements neu eigeteilt und unser Projekt übertragen. Danach haben wir begonnen die Tickets zu erstellen und das Dokument + die Zeit Aufteilung neu zu schreiben. Nun warten wir noch auf das Ok und konzentrieren uns bis dahin auf die bevorstehenden Abgaben und die Prüfung in MAD 

# Diary 6
## 9.05
Die neuen Requirements bekamen das OK. Dementsprechend wurde mit dem Grundgerüst der App begonnen. Das Projekt wurde in Firebase angelegt und es gibt auch schon eine Registrierungs-Möglichkeit welche zusätzlich schon auf FH Campus Wien Mail Adressen beschränkt ist. Nach der Registration kann sich der User auch einloggen. Danach zeigt das UI den Lernmodus und den Duellmodus an. Wobei aber mal nur der Lernmodus mit 5 Beispielfragen gespielt werden kann. Bei Auswahl einer Antwort wird dem User auch angezeigt ob die Antwort richtig oder Falsch war. Am Ende gibt es dann einen Basic Info Screen wo angezeigt wird wieviel Fragen von den 5 richtig beantwortet wurden.
Als nächstes wollen wir mal 100 Fragen von unserem Stakeholder importieren und dem User bei einer Auswahl von einer falschen Antwort, die richtige farblich anzeigen lassen.

# Diary 7
## 17.05
Wir diskutieren momentan über die Länge der Antworten, was Design und User technisch am besten ist. Anstatt die 4 Antwortmöglichkeiten wie auf einem Würfel anzuzeigen haben wir die Idee, die Antworten untereinander und der Länge hin anzuzeigen. Allerdings sind manche Fragen trotzdem zu lange. Es würde noch eine Möglichkeit geben zu Scrollen, was aber auch technisch wieder Probleme beim auswählen der Frage bereitet. Momentan diskutieren wir hier noch an einer Lösung. Anbei zwei Beispiele der Umsetzung mit Kurzer Frage und langer Frage.

![Bild1](https://github.com/ann-russo/PhysioQuest/assets/92109778/b5f55e08-8905-4c4d-8afa-7b7a8dfdeb07)
![Bild2](https://github.com/ann-russo/PhysioQuest/assets/92109778/d7d93583-c9d4-4bfe-b9d9-e3d17dc208e0)

Bezüglich der Fragen Importieren neigen wir jetzt dazu eine Webapp zu bauen welche die Fragen auf Firebase hochlädt.

# Diary 8
## 22.05
Wir haben jetzt das Design des Lernmodus geändert um längere Antworten zu ermöglichen. Des Weiteren können jetzt auch multiple Choice Fragen gestellt werden. Die Web App womit Fragen im CSV Format hochgeladen werden können, wurde heute auch noch funktionsfähig fertig gemacht. Die Web App wurde in ca 3 - 4 Stunden fertig.

# Diary 9
## 03.06
Diese Woche gab es wieder einige Verbesserungen und Änderungen. Wir haben die ersten 50 Fragen mit der Web App richtig auf unsere Datenbank laden können.
Außerdem wurde im Lernmodus die Auswahl der Kategorien ermöglicht und das der User jederzeit während des Lernmodus auf den Home Bildschirm der App gelangen kann. Auch das löschen des Accounts ist jetzt möglich. Somit sind zum jetzigen Status unsere MUSTS erfüllt. 
Durch das Hinzufügen von Multiple Choice Fragen ist allerdings unser Bewertungssystem nicht mehr korrekt da nun bei Beantwortung mehrerer richtigen Fragen über 1000% angezeigt werden. Somit muss dies neu überarbeitet werden. Des weiteren müssen wir noch eine Registrierbestätigung einbauen damit die E-Mail verifiziert werden kann.
Sonst Planen wir noch kleine Verbesserungen um Einstellungen in der App vorzunehmen, wie das Einstellen von Darkmode, Hell oder wie System, oder das ändern von Profileinstellungen.
Wir recherchieren auch schon sehr fleißig um die Mammut Aufgabe des Duellmodus anzugehen. Dies wird noch einige Herausforderungen bringen.

Aktuelle Bilder:

![image](https://github.com/ann-russo/PhysioQuest/assets/92109778/debefa08-3ff1-498b-90fc-56ba8be6cb79)
![image](https://github.com/ann-russo/PhysioQuest/assets/92109778/b8a66212-59f4-4302-a65b-35eeb4b772a8)
![image](https://github.com/ann-russo/PhysioQuest/assets/92109778/eee6ce74-b6ff-44c1-8cf5-dea79bd6114a)

# Diary 10
## 13.06
Der Startschuss für den Duellmodus ist gefallen und es gibt einige Fortschritte:
Unter anderem gibt es in Firebase eine Collection in der User gespeichert werden damit aus diesen ein Random User ausgewählt werden kann. Dabei wird auch kontrolliert ob man nicht selbst ausgewählt wurde. Nach der Auswahl des Users, werden 15 Random Fragen unabhängig der Kategorien ausgewählt. Diese werden mit Bezug auf dieser Duell Runde gespeichert. 
Als nächstes ist geplant, dass wenn der Gegenspieler  den Duellmodus startet, dieser die selben Fragen bekommt. Außerdem sollen beide Spieler das Ergebnis sehen wenn die Runde beendet wurde.
Auch wie die Benachrichtigung funktionieren soll zu diesem Bezug ist noch Fragezeichen.
Projektmäßig ist diese Woche leider auch zeitlich problematisch da nächste Woche eine schwere Prüfung ansteht und es auch einige Abgaben gibt die noch erledigt werden müssen. Durch den jetzigen Fortschritt haben wir aber die Schienen gut gelegt sodass wir genau wissen, wo nach Prüfung weitergearbeitet werden muss.

# Diary 11
## 05.07
Heute haben wir besprochen wie die App an die erste Testgruppe gelangt. Bei der Recherche haben wir bemerkt das es auf Google kostenpflichtig wäre, deswegen haben wir auch alternativen wie über USB oder Github in Betracht bezogen. Das werden wir dann aber noch genauer nach der Abgabe besprechen.
Beim herzeigen des Fragen Uploads war bemerkbar, das es für den Endnutzer vielleicht noch etwas zu kompliziert ist und noch einige Fehler Absicherungen geben könnte. Da unser Fokus aber auf der mobile App ist, ist dieser Punkt noch aufschiebbar, ist aber definitiv nicht zu vernachlässigen.
App technisch vielen uns jetzt einige kleine dennoch wichtige Punkte auf, wie dass es eine Passwort-Vergessen-Funktion geben sollte. 
Der Duellmodus ist auch immer noch ein harter brocken da es hier sehr viele Fehlfunktionen abzufangen gibt. Wie wenn ein User nicht zurück spielt, gegen wie viele User gespielt werden kann oder wenn ein User seinen Account während eines laufenden Duells löscht. Genauso sind die Benachrichtigungen und andere Features einzubauen.
Mit den ganzen Kleinigkeiten die während den Arbeitssessions und Recherchen auffallen, muss man doch immer wieder etwas umplanen oder den Code umschreiben was ab und zu, zu einem längeren Abend führt.

# Diary 11
## 10.07
Nun am letzten Tag haben wir eine funktionsfähige Version des Duellmodus implementieren können. Diese Mammutaufgabe war wie von uns erwartet der schwierigste Teil. Nachdem wir es geschafft haben dieselbe Fragegruppe beiden Teilnehmern zu stellen, mussten wir es auch schaffen, das die Ergebnisse gespeichert werden wenn ein Spieler seine Fragen beantwortet. 
Auch ein XP System haben wir releasen können. Nun kann man sich von Level 1 hocharbeiten und sich so motivieren besser zu werden.

![image](https://github.com/ann-russo/PhysioQuest/assets/92109778/57be12ff-f1dc-43ee-84d5-918b63711c54)
![image](https://github.com/ann-russo/PhysioQuest/assets/92109778/72bc2638-3df4-4ba7-99c3-9a6bbc9193ca)
![image](https://github.com/ann-russo/PhysioQuest/assets/92109778/0a3535bb-f411-416c-bdb8-0871597b078f)

