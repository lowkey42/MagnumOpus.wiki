# 1. Woche [KW17]
[Snapshot](http://second-system.de/tests/week1/MagnumOpus.html)
## Florian
> Ich bin u.a. durch die NotlD sehr gut voran gekommen. Alle kritischen System sind (zumindest provisorisch) implementiert und alle Prototypen wurden soweit sinnvoll refactored und ins Projekt eingegliedert.
> 
> Die nächste größere Aufgabe für den ersten Milestone wird jetzt noch das Kampfsystem und vor allem der  Glue-Code fürs Gameplay.

## Sebastian
> Diese Woche habe ich den Tilemap-Renderer leicht überarbeitet und angefangen Layering zu implementieren.
> Alle bisher von mir entwickelten Systeme (Camera, Tilemap-Renderer) habe ich in das Projekt integriert.
> Des Weiteren begann ich zum Anfang der Woche mit dem Sprite-Renderer. Aktuell gibt es eine gute Grundstruktur, über die das Sprite-System realisiert werden soll. 
>
>In den kommenden Wochen werde Ich mich darauf konzentrieren, den Sprite-Renderer fertig zu schreiben, sodass u. a. auch animierte Sprites möglich werden.


# 2. Woche [KW18]
[Snapshot](http://second-system.de/tests/week2/MagnumOpus.html)
## Florian
> Ich hatte nicht ganz soviel Zeit aber zumindest die Struktur für das Event-System (Input->State->Sprite/Sound) steht soweit und ein großer Teil des Kampfsystems ist implementiert.
> 
> Als nächstes stehen jetzt die letzten Handgriffe am Kampfsystem und eine provisorische UI an, damit man auch endlich was sieht von den berechneten Werten.

## Sebastian
> Leider habe ich diese Woche nicht so viel Zeit für das Projekt erübrigen können wie zuerst geplant. Daher habe
> ich es diese Woche lediglich geschafft den Sprite-Renderer in die Richtung hin zu optimieren, dass zu rendernde
> Vertices nach Textur sortiert werden, sodass beim finalen Draw die Texturen lediglich jeweils einmal gebindet
> werden müssen.
>
> Dies hat den Vorteil, dass z.B. mehrere Entities gleichen Typs nicht dazu führen, dass der Sprite-Renderer
> die selbe Textur öfters binden muss. Außerdem wurde die Rotation aus dem Transformsystem übernommen.
>
> Für die nächste Woche ist geplant, dass der Sprite-Renderer dahingehend optimiert wird, dass Texturgrößen
> direkt für die finale Größe auf dem Display interpretiert werden. Außerdem habe ich vor mit dem Animations-
> System zu beginnen


# 3. Woche [KW19]
[Snapshot](http://second-system.de/tests/week3/MagnumOpus.html)
## Florian
> Hatte neben den anderen Modulen wieder nicht so viel Zeit. Für den ersten Milestone fehlen jetzt aber nur noch die Level-Übergänge und das sollte in den nächsten Tagen schaffbar sein.

## Sebastian
> Wie geplant habe ich den Sprite-Renderer so angepasst, dass die Größe des Objekts auf die Größe der zugrunde liegende Textur angepasst wird.
> Zudem habe ich in Absprache mit Flo einige Optimierungen am Code vorgenommen.
> UV-Koordinaten werden nun automatisiert berechnet und übergeben.
>
> In der nächsten Woche wird mein Hauptaugenmerk auf der Implementierung von Animationen liegen.

# 4. Woche [KW20]
[Snapshot](http://second-system.de/tests/week4/MagnumOpus.html)
## Florian
> Viele lange Bahnfahrten und damit auch viel Produktivität. Der erste Milestone (first playable) ist geschafft und jetzt gehts an die letzte Kernmechanik (Elemente) und Eyecandy (Partikel, Sound, ...).

## Sebastian
> Das Animationssystem ist nun implementiert. Das weitere Vorgehen und meine Planung der kommenden Wochen besprechen wir auf unserem nächsten Treffen.

# 5. Woche [KW21]
[Snapshot](http://second-system.de/tests/week5/MagnumOpus.html)
## Florian
> Ich konnte einige kritische Bugs finden und beheben und hab Verbesserungen am State & Combat System sowie an der Engine (ECS & Renderer) durchgeführt, damit wir für die nun folgenden Erweiterungen eine möglichst gute Grundlage haben.
> Als nächstest steht bei mir dann nach wie vor das Partikel-System an, das wir für eine vernünftige Repräsentation der Elemente brauchen werden.

## Sebastian
> Diese Woche habe ich das Animationssystem leicht überarbeitet, sowie einige Code-Anpassungen im Tilemap-Renderer sowie der Sprite-Batch eingearbeitet. In den kommenden Wochen werde ich noch einige weitere Änderungen am Animationssystem einpflegen und mich dann auf das Thema Sound / Musik, sowie die Erweiterung des Tilemap-Renderers bezüglich dynamischen Tiles konzentrieren.


# 6. Woche [KW22]
[Snapshot](http://second-system.de/tests/week6/MagnumOpus.html)
## Florian
> Ich hatte ein bisschen damit zu kämpfen eine optimale API für das Partikel-System zu entwerfen. Bin jetzt aber soweit, dass ich in der kommenden Woche mit der Umsetzung fertig werden dürfte.
> Allerdings habe ich endlich den UI-Code aufgeräumt und ein ganz ansehnliches HUD eingebaut.

## Sebastian
> Das Animationssystem ist jetzt vollständig programmiert und in die Programmumgebung eingebettet. Animationen können nun mit der Sprite-Component zugewiesen werden. Es werden State-Changes und Abspielmodulation richtig verwendet. 
>Ich habe bereits angefangen mich um die Thematik Sound / Musik zu kümmern, dies werde ich höchstwahrscheinlich auch in den kommenden 2 Wochen noch weiter ausbauen.

# 7. Woche [KW23]
[Snapshot](http://second-system.de/tests/week7/MagnumOpus.html)
## Florian
> Das Partikel-System funktioniert jetzt soweit, mit der Integration in das ECS bin ich aber noch nicht komplett fertig. Das und die Implementierung der Elemente wird mich dann wohl auch in den nächsten Wochen beschäftigen (die Erweiterung des Level-Generators bekomme ich imho nebenbei hin).

## Sebastian
> Bedauerlicherweise habe ich durch den Versuch auf SDL_Mixer 1.2 für Emscripten downzugraden einiges an Zeit verloren, die ich eigentlich in die weitere Implementierung stecken wollte. Es stellte sich heraus, dass die Verwendung der RWOPS-Struktur sich von SDL 1 zu 2 geändert hat und somit mit SDL_Mixer 1.2, welches SDL 1 benötigt, nicht mehr verwendbar war mit unserer aktuellen Umgebung, wenn Musik weiterhin über den Assetmanager geladen werden sollte.
>
> Dennoch habe ich es geschafft die Sound_Component & das Sound_System vollständig zu integrieren. Die letzten Schritte sind nun die logische Programmierung für Abspielen der Sounds, Prüfen auf bereits spielende Sounds, sowie Fading und positionales abspielen. Ich rechne damit, dass ich damit zeitnah fertig werden sollte.

# 8. Woche [KW24]
[Snapshot](http://second-system.de/tests/week8/MagnumOpus.html)
## Florian
> Bei den gesetzten Aufgaben bin ich leider nicht groß weitergekommen aber ich konnte das Sound-System nach JS portieren und alle noch offenen Bugs beheben. Die einzigen beiden Showstopper sind damit also meine beiden Aufgaben: Elemente und Level-Generator

## Sebastian
> Eine wunderschöne Sommergrippe hat leider meine Planung diese Woche ziemlich aus der Bahn geworfen. Ich habe zum Anfang der Woche die Sound- & Musikverwaltung weiter optimiert. Florian hat die Channelverwaltung optimiert, sodass ich in der kommenden Woche mich nun weiter auf winkel- & positionsgetreue Implementation der Sounds und Fade-in / Fade-out der Musik konzentrieren kann. Sounds sind jetzt bereits an die blueprints anhängbar und spielen ordnungsgemäßg ab.

# 9. Woche [KW25]
[Snapshot](http://second-system.de/tests/week9/MagnumOpus.html)
## Florian
> Ich hab ein Loot-System geschrieben, damit die Elemente gespwaned werden, den Partikel-Renderer ins ECS integriert, einen schicken Renderer für die Element-Anzeige im HUD gebaut und einen ganzen Haufen Bugs erschlagen.
> Im Laufe der nächsten Woche könnte ich mit den Änderungen am Kampfsystem auch noch fertig werden, neben dem Fachseminar & den anderen Vorlesungen wird es aber wahrscheinlich etwas eng werden.

## Sebastian
> Diese Woche habe ich mich nicht wirklich intensiv mit dem Projekt beschäftigt.
> Florian hatte bereits die Positions- & Winkelanpassung für die Sounds übernommen.
> In der nächsten Woche werde ich noch einige kleinere Fehler im Soundsystem entfernen, sowie kleinere Optimierungen einpflegen. Im Anschluss werde ich mich mit dem Thema GUI auseinandersetzen.

# 10. Woche [KW26]
[Snapshot](http://second-system.de/tests/week10/MagnumOpus.html)
## Florian
> Wie erwartet hatte ich neben den anderen Modulen nicht viel Zeit zu erübrigen. Das spawnen und einsammeln von Elementen ist jetzt aber implementiert.
> Nächste Woche wird es denke ich nicht anders aussehen und da ich in KW28 planmäßig ausfalle, verschiebe ich den Milestone mal vorsorglich auf Ende Juli.

## Sebastian
> Ich habe diese Woche noch einmal die Sound-Darstellung dahingehend überarbeitet, dass rechts-links-Audio nun richtig positioniert und wiedergeben wird. Zudem habe ich einige Optimierungen und Reduktionen am Code vorgenommen, sowie einige kleinere Bugs gefixed.
>
>Anschließend habe ich begonnen mich dem Thema "Menu" zu widmen und werde dies auch die nächsten Wochen fortsetzen.

# 11. Woche [KW27]
[Snapshot](http://second-system.de/tests/week10/MagnumOpus.html)
## Florian
> Wie abzusehen, habe ich in dieser Woche nicht am Projekt arbeiten können.

## Sebastian
> Ich habe mich diese Wochen nicht mit dem Projekt beschäftigt. Dies wird sich auch in kommender Woche mit großer Wahrscheinlichkeit fortsetzen, da ich mich auf 2 Vorträge vorbereiten muss.

# 12. Woche [KW28]
[Snapshot](http://second-system.de/tests/week10/MagnumOpus.html)
## Florian
> Planmäßiger Urlaub

## Sebastian
> Wie bereits vorherzusehen war, habe ich mich auch diese Woche nicht mit dem Projekt beschäftigt, sondern meine Kapazitäten den anderen Modulen gewidment, vornehmlich meinen beiden Vorträgen in der übernächsten Woche.


# 13. Woche [KW29]
[Snapshot](http://second-system.de/tests/week13/MagnumOpus.html)
## Florian
> Zurück aus der kreativen Schaffenspause. Kombination von Elementen und damit der Wechsel zwischen verschiedenen Waffen ist umgesetzt. Jetzt fehlen nur noch die andauernden Effekte (verbrennen, verlangsamen, etc.) für die verschiedenen Elemente.

## Sebastian
> Diese Woche habe ich mich nicht mit dem Projekt näher beschäftigt.


# 14. Woche [KW30]
[Snapshot](http://second-system.de/tests/week14/MagnumOpus.html)
## Florian
> Verschiedene Schadensarten (physisch, feuer, kälte, etc.) inkl. Resistenzen von Gegnern sind implementiert. Komplexere andauernde Effekte sowie Content/Gegner die die neuen Features nutzen fehlen aber noch.

## Sebastian
> Ich habe meine freie Zeit genutzt um mich auf die 2 Vorträge, die ich zu halten habe, vorzubereiten. Daneben habe ich keine weitere Zeit für das Projekt aufgebracht.

# 15. Woche [KW31]
[Snapshot](http://second-system.de/tests/week15/MagnumOpus.html)
## Florian
> Andauernde Effekte und soziemlich alles was an Code noch für die Elemente nötig war sind fertig. Alles was wir jetzt noch brauchen ist mehr Content (Daten zu Element-Interaktion) und die paar notwendigen Menüs.

## Sebastian
> Aufgrund einer anstehenden Klausur und Entwicklungen im persönlichen Umfeld habe ich nicht die Zeit finden können, mich intensiver mit dem Projekt auseinanderzusetzen. Geplant ist, dass ich in der kommenden Woche mich wieder um den Bereich UI und zudem um den Bereich Contenterweiterung kümmere. Da allerdings in der kommenden Woche noch meine letzte Klausur ansteht, werde ich auch wieder Zeit dahingehend investieren.
> Nach der Klausurenphase sollte ich mich wieder mehr dem Projekt und um dessen Entwicklung kümmern können.


# 16. Woche [KW32]
[Snapshot](http://second-system.de/tests/week16/MagnumOpus.html)
## Florian
> Die wichtigsten Interaktionen sind abgebildet und es gibt jetzt verschiedene Endgegner, jeweils mit eigenen Fähigkeiten und Resistenzen. Außerdem hab ich dem Spiel ein paar post effects (Bloom, Beleuchtung) und neue Texturen spendiert.
>
> Die letzten verbleibenden Interaktionen werde ich demnächst auch noch niederschreiben und danach geht's dann nur noch an weitere polishing.

## Sebastian
> Ich habe mich diese Woche nicht mit dem Projekt beschäftigt.


# 17. Woche [KW33]
## Florian
> Hab von meiner Seite alles wichtige erledigt und schlage mich jetzt noch bis zur Abgabe mit dem Menü und den letzten Polishing-Versuchen rum.

## Sebastian
> Ich hatte versucht die Menüs zu implementieren, bin jedoch zu der Einsicht gekommen, dass ich dies nicht mehr bis zur Finalen Abgabe schaffen würde, daher habe ich die Implementierung an Florian übergeben. Ich konzentriere mich bis zur Abgabe auf das Testen, da ich in der kommenden Woche vorerst auch nicht in Trier sein werde.

