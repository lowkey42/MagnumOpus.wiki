1. Log
  1. [1. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#1-woche-kw17)
  1. [2. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#2-woche-kw18)
  1. [3. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#3-woche-kw19)
  1. [4. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#4-woche-kw20)
  1. [5. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#5-woche-kw21)
  1. [6. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#6-woche-kw22)
  1. [7. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#7-woche-kw23)
  1. [8. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#8-woche-kw24)
  1. [9. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#9-woche-kw25)
  1. [10. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#10-woche-kw26)
  1. [11. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#11-woche-kw27)
  1. [12. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#12-woche-kw28)
  1. [13. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#13-woche-kw29)
  1. [14. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#14-woche-kw30)
  1. [15. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#15-woche-kw31)
  1. [16. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#16-woche-kw32)
  1. [17. Woche](https://github.com/lowkey42/medienprojekt/wiki/Project-log#17-woche-kw33)
2. [Postmortem] (https://github.com/lowkey42/medienprojekt/wiki/Project-log#postmortem-florian)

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



***
[Abgabenversion (V1.0)](http://second-system.de/tests/v1.0/MagnumOpus.html)

# Postmortem (Florian)
Insgesamt ist der Projektablauf sowie das Endergebnis sehr positiv zu bewerten. Alle wichtigen im vorhinein festgelegten Features (Levelgenerierung, Kampfsystem, Elemente) konnten wie geplant umgesetzt werden und es ist auch noch ausreichend Zeit für zusätzliche Erweiterungen geblieben (lokaler Multiplayer, Grafik-Effekte, online Highscore). Da auch im Laufe des Projektes kein Artist mehr requiriert werden konnte und auch als Ergebnis der ersten Tests des Gameplays, wurden einige kleinere Änderungen am Design vorgenommen (weniger Gegenervarianz, weniger Elemente, keine manuell gebauten Levelabschnitte), die grundlegende Vision war davon aber nicht betroffen.

Der Projektstart lief (vor allem aufgrund der guten Vorbereitung) sehr flüssig, wodurch die grundlegenden Funktionen (Grafik, Steuerung) bereits sehr schnell in einfacher Form zur Verfügung standen. Gegen Ende gab es in der Projektplanung leichte Schwächen, wodurch es zu einer leichten Verzögerung beim Erreichen der Milestones kam.

## Was gut lief ##
Das ECS und das Screen-Konzept haben zu einer sauberen und vergleichsweise einfachen Strukturierung der Klassen beigetragen. Aufgrund der im ECS verwendeten Datenstrukturen (zusammenhängender Speicherbereich für Komponenten eines Typs und Lookup-Table für Verbindung von Entities mit Komponenten), ist die Performance während der gesamten Entwicklungszeit kein Problem gewesen, was auf lange Sicht einiges an Arbeitszeit eingespart haben dürfte.

Die denke ich beste Entscheidung die ich getroffen habe, ist der sehr starke Fokus auf eine datengetriebene Entwicklung. Da nahezu alle Konstanten und Parameter (Archetypen von Entities, Droprates, Levelaufbau, etc.) als Dateien vorliegen und der Assetmanager Ressourcen zur Laufzeit automatisch nachladen kann, wurde gerade die Anpassungen an Texturen/Animationen und die Feinabstimmung des Gameplays sehr erleichtert und beschleunigt.

Ein etwas zweischneidiges Schwert war dagegen die Entscheidung möglichst alle Teile des Projektes selbst zu programmieren und nur auf das Minimum an 3rd-Party Libraries zurückzugreifen (OpenGL, SDL für Sound, Steuerung und Fenstererzeugung, glm für mathematische Strukturen, SOIL für das Laden von Grafiken und physicsFS als Dateisystem-Abstraktion). Dadurch hat sich der Aufwand zwar deutlich erhöht und es sind einige Fehler aufgetreten die mit einem fertigen Framework hätten vermieden werden können, allerdings hatten wir dadurch auch einiges an Freiheiten und ich konnte Zahlreiche neue Erkenntnisse gewinnen. Nur aufgrund dieser Entscheidung war auch eine einfache Portierung nach JavaScript möglich, da kaum Rücksicht auf fremden Code genommen werden musste und auftretende Probleme/ Inkompatibilitäten schnell und gezielt angegangen werden konnten.

Eine kleiner Teil des System der besonders hervorzuheben ist, ist unserer Error/Signal-Handler. Dieser wird bei jedem auftretenden Fehler aufgerufen und bricht die Ausführung des Programms mit einem menschenlesbaren Stacktrace (Auflistung der Funktionen mit Dateiname und Zeilennummern) ab. Dadurch konnten wir viele Fehler frühzeitig erkennen und auch sehr seltenen Fehler relativ gut lokalisieren. In Verbindung mit der hervorragenden Unterstützung durch Clang (Static-Analysis und Sanitize) und regelmäßigen Tests mit Valgrind konnten wir ein Produkt mit sehr wenig kritischen Fehlern abliefern.

Insgesamt bin ich vor allem mit dem Assetmanager und den grundlegenden Datenstrukturen wie dem ECS sehr zufrieden und konnte einiges an neuen Erkenntnissen aus der Entwicklung mitnehmen.


## Was nicht so gut lief ##
Das größte Problem (das sich auch durch das gesamte Projekt gezogen hat) war ohne Frage die Entscheidung für ein synchrones Eventsystem. Ursprünglich aufgrund der einfacheren Struktur und des Performancevorteils gewählt, hat diese Datenstruktur - die im Kern des Projektes liegt - eine Vielzahl von Fehlern verursacht (Undefined Behavior, use after free, Segfaults) und hatte im nachhinein einen nur geringen Einfluss auf die Gesamtperformance. Um den dadurch entstandenen Problemen zu begegnen mussten viele andere Teile des Systems komplexer gestaltet werden und es gibt deutlich mehr Abhängigkeiten zwischen Subsystemen als mit einem alternativen Ansatz nötig gewesen wären.

**Lessons learned:** In Zukunft würde ich den Gameplaycode mit einem zentralen Messagebus entwerfen, an den alle Subsysteme Nachrichten senden können, welche dann in Mailboxen (multiple producer single consumer queue) bei den als Empfängern registrierten Systemen eingereiht werden. Dadurch würden sich denke ich die Abhängigkeiten zwischen den Systemen deutlich reduzieren lassen (sowohl was direkte Kommunikation als auch was die Ausführungsreihenfolge von Operationen angeht). Mit einem solchen System wäre es auch denkbar, die Subsysteme mit geringem Aufwand auf mehrere Threads aufzuteilen. Dazu müsste nur das ECS entsprechend modifiziert werden, dass es von außerhalb des Subsystems nur read-only Zugriffe erlaubt und alle schreibenden Operationen über Events versendet werden. Insgesamt also sehr ähnlich zum Actor-Model.

Ebenfalls eher unzufrieden bin ich mit der Renderer-API. Diese deckt zwar alle notwendigen Funktionen ab, ist aber an einer Stelle noch zu "low-level". Für das Zeichnen eines Objektes muss sowohl neben der Geometrie und der Textur, immer auch ein Shader-Objekt erzeugt und gebindet werden. Dies führte im Laufe des Projektes zu einigen doppelten Shadern und erneut unnötiger Komplexität im Gamecode.

**Lessons learned:** Es sollten von Anfang an mindestens noch einige Renderer-Klassen bereitgestellt werden (evtl. auch als Instanzen über der Grafik-Context), welche das einfache Zeichnen von bestimmten häufigen Konstrukten erlauben. z.B. wie der Sprite_renderer unter primitives.hpp

Zuletzt sind die GUI-Klassen aktuell noch sehr "hacky", sprich unstrukturiert und fehleranfällig/fehlerhaft. Das würde ich aber vor allem darauf zurückführen, dass dieser Code in den letzten 2 Tagen entstanden ist. Da unsere Anforderungen an die Menüs ohnehin sehr gering waren sind daraus aber auch keine nennenswerten Probleme entstanden.

**Lessons learned:** Eine gute GUI-Library braucht mehr als zwei Tage ;-)

Insgesamt haben sich die Probleme bei der Entwicklung glücklicherweise in Grenzen gehalten und konnten größtenteils relativ schnell beseitigt werden. Die während der Entwicklung erkannten architektonischen Schwächen lassen sich leider nicht ohne weiteres beheben. Sie waren allerdings auch kein unüberwindbares Problem bei der weiteren Entwicklung und die daraus gewonnenen Erkenntnisse werden sicherlich in spätere Projekte einfließen.