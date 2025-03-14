# Menü

Die Menüleiste enthält die wichtigsten Werkzeuge zum Erstellen, Bearbeiten und Testen von Dialogen. Hier kannst du zur Graphen-Verwaltungsseite zurückkehren, Knoten erstellen oder löschen, Baumdateien herunterladen oder hochladen, Änderungen rückgängig machen oder wiederholen, nach Inhalten in Knoten suchen und dein Dialogsystem testen.

<img width="448" alt="Bildschirmfoto 2023-02-23 um 13 57 38" src="https://user-images.githubusercontent.com/6544636/220913458-224d7f2a-d0bc-4e11-ac8f-334d9cc4bee8.png">

Von links nach rechts haben die Symbole folgende Funktionen:

1. Einen neuen Dialog-Knoten erstellen (standardmäßig ein Dialog-Knoten; klicken Sie auf den Pfeil rechts, um den Knotentyp auszuwählen)
2. Zur Graphen-Verwaltungsseite zurückkehren
3. Ein Element löschen (Knoten, Antwort oder Verbindung)
4. Eine Kopie des Graphen herunterladen
5. Einen hochgeladenen Graphen laden
6. Eine Aktion rückgängig machen
7. Eine Aktion wiederholen
8. Auto-Layout (ordnet Knoten automatisch an)
9. Das [Suchmenü](https://github.com/DigitalPhonetics/diagraph/wiki/De-Navigationsfunktionen) öffnen
10. Das [Test-Panel für Dialoge](https://github.com/DigitalPhonetics/diagraph/wiki/De-Debugging) öffnen

# Arbeitsbereich

<img width="690" alt="Bildschirmfoto 2023-02-23 um 13 29 39" src="https://user-images.githubusercontent.com/6544636/220905958-555efff2-d384-474e-af34-d4f8e9cdc605.png">

## Mini-Map

Die Mini-Map befindet sich in der unteren rechten Ecke des Editors.
Sie hilft Ihnen, den Überblick darüber zu behalten, welcher Teil des Graphen aktuell im Arbeitsbereich angezeigt wird.
In der Mini-Map wird der gesamte Graph als Miniaturansicht dargestellt. Der aktuell sichtbare Bereich wird farblich hervorgehoben, während der Rest ausgegraut bleibt.
So können Sie selbst bei sehr großen Graphen leicht erkennen, wo Sie sich gerade befinden.

## Zoom-Steuerung

In der unteren linken Ecke des Arbeitsbereichs finden Sie die Zoom-Steuerung:

Plus- und Minus-Tasten: Vergrößern oder verkleinern den Zoom
Vier-Ecken-Symbol: Zoom-to-Fit, d. h. der gesamte Dialog-Graph wird vollständig sichtbar gemacht
Schloss-Symbol: Sperrt die Knoten-Positionen, sodass sie nicht versehentlich verschoben werden können

## Navigation mit der Maus

Zusätzlich zu den Navigationsschaltflächen können Sie den Graphen auch mit der Maus steuern:
* Zoomen: Mit dem Mausrad oder dem Touchpad hinein- oder herauszoomen
* Verschieben: Klicke auf den Hintergrund und ziehe die Ansicht in die gewünschte Richtung

**Hinweis:** Wenn du auf einen Knoten klickst und ihn ziehst, wird nur der Knoten verschoben – es sei denn, die Knoten-Positionen wurden gesperrt.

# Debug-Fenster

Hier sehen Sie den Editor-Arbeitsbereich mit geöffnetem Debug-Panel:

<img width="1200" alt="Bildschirmfoto 2023-02-23 um 14 51 27" src="https://user-images.githubusercontent.com/6544636/220926733-cc9b0a80-9a0a-43ca-aeda-dede5352054d.png">

Wenn Sie auf den grünen Wiedergabe-Button rechts in der Menüleiste klicken (oder das Panel vom rechten Rand des Editor-Fensters herausziehst), öffnet sich das Debug-Panel.

Hier können Sie dein Dialogsystem in Echtzeit testen.

Weitere Details zum Debug-Panel finden Sie [hier](https://github.com/DigitalPhonetics/diagraph/wiki/De-Debugging).