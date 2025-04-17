Bei der loscon25 nutzen wir Remo für den Abend an Tag 1. Dafür bauen wir eine eigene Karte im Design der Veranstaltung:

- U-Bahn-Darstellung, keine Tube-Map (zu abstrakt), aber auch kein Fotorealismus (zu schwierig) -> isometrische, einfache Darstellung
- In der Karte sollen keine realen Orte (Nürnberg, Burg etc.) genannt werden, die Karte ist für Onliner
- Die Karte wird hier im Repo unter Code/remo verwaltet und von dort in Remo importiert (spätestens 7 Tage vor der Veranstaltung)

Aus der [Dokumentation zum Bau von Remo-Karten](https://help.remo.co/en/support/solutions/articles/63000252840-how-to-create-a-custom-floor-plan):

1. [Beispiele von custom maps](https://hi.remo.co/custom-floor-plan-examples) von anderen
1. Als Grafik-Tool empfiehlt Remo Adobe Illustrator oder Sketch. Beide sind nicht Open Source. Wir versuchen, [Inkscape](https://inkscape.org/de/) zu verwenden.
1. Eine Karte besteht aus "MAP BACKGROUND" (map-background), "CONFERENCE AREA" (conference-area), "STAGE", "CONTENT BANNER", "TABLE" (table-...) und "SEAT" (seat-...).
1. Die Conference Area sollte 2200x1300px groß sein (16:10). Der Map Background einer Beispielkarte von Remo ist 3600x1766px.
1. Tische können einen Namen haben (name).
1. Stühle sollten so sein, dass die Avatare (55px) von der Größe gut passen. Stühle können auch einfach Kreise sein.
1. Jede Karte wird nur zu 80% gefüllt, damit Leute die Möglichkeit haben, Plätze zu wechseln (danach wird ein neues "Stockwerk" mit der gleichen Karte aufgemacht).
1. Eine Karte kann maximal 125 Sitze haben, minimal 25.
1. Es gibt eine [Liste häufig gemachter Fehler](https://help.remo.co/en/support/solutions/articles/63000257486).
1. Bei Layer-Namen kommt es auf Groß-/Kleinschreibung an.
1. Beim Export des SVG muss decimal=2 und responsive=unchecked sein (Simon: keine Ahnung, was das ist).
1. Die Karte darf max. 4MB groß sein.
1. Mit dem [Custom Floor Plan Validator](https://live.remo.co/custom-floor-plan-validator) können Karten auf Gültigkeit geprüft werden (Remo Login notwendig).

