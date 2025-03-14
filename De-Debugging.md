# Debug-Panel

Um das Debug-Panel zu öffnen, können Sie entweder auf den grünen Play-Button klicken oder das Panel von der linken Seite des Bildschirms herausziehen.
Beide Optionen sind unten rot markiert dargestellt.

<img width="1000" alt="Bildschirm­foto 2023-02-24 um 10 25 10" src="https://user-images.githubusercontent.com/6544636/221141946-3ddb2d14-bae0-43af-9d5e-329747b0d756.png">

## Chat-Fenster

Der größte Teil des Debug-Panels wird vom Chat-Fenster eingenommen. Hier können Sie Ihr Dialogsystem dynamisch testen, während Sie den Dialogbaum aktualisieren. Dies kann nützlich sein, um sicherzustellen, dass die von Ihnen definierten Benutzerantworten den erwarteten Eingaben entsprechen oder um zu überprüfen, ob alle hinzugefügten logischen Bedingungen korrekt verbunden sind.

Nach Änderungen lädt das Dialogfenster den aktualisierten Graphen automatisch und nutzt die neuen Änderungen direkt ab dem nächsten Knoten.

Um den Überblick über Ihre Position im Graphen zu behalten, zoomt die Ansicht im Arbeitsbereich automatisch zu dem gerade aktiven Knoten. So können Sie leicht überprüfen, ob die rechte Seite (Chat-Fenster) mit dem übereinstimmt, was Sie auf der linken Seite (Graph) sehen.

Wenn Sie auf den grünen Play-Button klicken, wird das Debug-Panel geöffnet und der dialog wird automatisch neu gestartet. Falls Sie den Dialog zu einem anderen Zeitpunkt neu starten möchten, können Sie entweder erneut auf den grünen Play-Button in der Menüleiste oder auf den grünen „Neustart“-Button im Debug-Panel klicken.

<img width="1000" alt="Bildschirm­foto 2023-02-24 um 10 33 03" src="https://user-images.githubusercontent.com/6544636/221143632-e9cf6d77-a2a6-4b20-92bb-8966da9f94bf.png">

## Variablen-Explorer

Um zu überprüfen, ob Ihre Logik korrekt funktioniert, können Sie auch den Variablen-Tracker nutzen. Um zu sehen, welche Variablen im Dialog bisher erfasst wurden und welche Werte aktuell gespeichert sind, klicken Sie auf die Leiste „Chat-Variablen“ oben im Debug-Menü (unterhalb des Restart-Buttons). Dadurch öffnet sich eine Tabelle wie die unten gezeigte.

<img width="250" alt="Bildschirm­foto 2023-02-24 um 10 33 42" src="https://user-images.githubusercontent.com/6544636/221143782-36a1c299-11bd-4804-ac66-ef8542ef7b69.png">

Zu wissen, welche Variablen das Dialogsystem zu einem bestimmten Zeitpunkt kennt (und welche Werte sie haben), kann sehr hilfreich sein, insbesondere wenn Sie Logik-Knoten verwenden und auf unerwartetes Verhalten stoßen. Besonders nützlich ist dies, um herauszufinden, ob Sie möglicherweise vergessen haben, eine Variable in einem bestimmten Dialogzweig zu definieren.