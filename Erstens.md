4.1.4.2	“Action“ - „Analyze“ – „Find loops“

Diese Funktion untersucht das Modell und sucht nach Schleifen (siehe 2.7). Kleine Schleifen, an denen nur wenige Neuronen beteiligt sind, können während der Erstellung eines Modells ver-sehentlich erzeugt werden und sind oft mit bloßem Auge kaum zu entdecken. Sie können aber das Verhalten des Modells auf unerwünschte Weise beeinflussen.

Bei dieser Erkennungsfunktion gibt es neben dem Rechenaufwand bei größeren Modellen vor allem das Problem der Interaktion mit dem Benutzer.
Wie viele Elemente darf eine Schleife, die von der Analyse erfasst wird, maximal umfassen? In-teressant sind vor allem sehr kleine Schleifen, die nur aus wenige Neuronen bestehen, da diese Schleifen höchstwahrscheinlich unbeabsichtigt sind. Bewusst gesetzte Rückkopplungsschleifen, die über mehrere Faserbündel verlaufen, bestehen aus einer größeren Anzahl von Neuronen. Aber wo soll die Grenze gesetzt werden? Eine Einstellung durch den Benutzer wäre möglich, aber umständlich. Die Funktion wurde nun so implementiert, dass zunächst kleine Schleifen gesucht werden. Wenn nichts gefunden wird, beginnt die Suche erneut mit einer etwas größe-ren Obergrenze und so weiter, bis schließlich nach Schleifen gesucht wird, die alle Neuronen des Modells beinhalten. Die ersten Durchläufe gehen sehr schnell. Mit zunehmender Ober-grenze benötigt die Suche immer mehr Rechenzeit. Im Meldungsbereich der Statuszeile (siehe Kap. 4.1.2) wird angezeigt, welche Schleifengröße aktuell gesucht wird. Der Benutzer kann die Suche jederzeit mit der ESC-Taste abbrechen.
Wenn eine Schleife gefunden wurde, ergibt sich die Frage, wie diese dem Benutzer angezeigt werden soll. In Regionen mit sehr vielen Neuronen und Dendriten, die dicht beieinander lie-gen, sich teilweise sogar überdecken, ist es schwer eine kleine Schleife zu entdecken. Außer-dem kann es sein, dass nicht das ganze Modell im sichtbaren Teil des Fensters angezeigt wird, und die Schleife gerade außerhalb des Fensters liegt. Für die Anzeige einer gefundenen Schleife wird deshalb folgendes Verfahren angewandt:

* Zunächst wird die Aktion „Modell zentrieren“ (siehe Kap. 4.1.2) ausgeführt, so dass das gesamte Modell sichtbar ist und etwa in der Mitte des Fensters liegt, 
* Gleichzeitig werden die nicht an der Schleife beteiligten Neuronen und Dendriten farb-lich gedimmt, sodass sie weniger auffallen. Die an der Schleife beteiligten Elemente werden selektiert (siehe 4.7) und dadurch hervorgehoben.
* Dann wird wieder soweit hineingezoomt, dass die gefundene Schleife noch ganz sicht-bar ist und möglichst groß in der Mitte des Fensters dargestellt wird.
![irgendwas](https://github.com/pk1954/Solutions/blob/master/NNet/Pictures/Screenshot%202021-04-29%20234320.jpg)
Der Benutzer kann nun die Schleife auflösen, z.B. indem er Neuronen löscht oder Verbindun-gen auflöst.
Um wieder in den normalen Modus zurückzukehren, in dem das Modell berechnet und dyna-misch visualisiert wird, benutzt man die Funktion „Run“ in der Statuszeile.

Danach sollte nochmals mit der Funktion "Analyze“ getestet werden, ob noch weitere Schlei-fen im Modell enthalten sind.
