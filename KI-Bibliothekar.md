Der **loscon25 KI Bibliothekar** (KIB) sorgt im Hintergrunde dafür, dass wir im Lauf der lernOS Convention und danach eine ordentliche Dokumentation bekommen, die wir im Nachgang weiter verwenden können. Der KIB besteht aus einem "KI Agent", der aus verschiedenen Systemen Inhalte holt und mithilfe eines LLM im Github Repostory "loscon25 Un-Konferenzband" (loscon25doku) bereitstellt.

## Quellen
- **Pretalx:** alle Programmpunkte inkl. Titel, Beschreibung (lang/kurz), Dokumente, Referent:innen (Bewertung?)
- **Etherpad:** je ein Pad pro Programmpunkt (vorstrukturiert), in das textuelle Dokumentation (keine Tabellen) eingetragen werden kann
- **Teams:** Aufzeichnung, Transkript, Zusammenfassung (Teilnehmende remote)

## Workflow
```mermaid
graph LR;
    pretix-->githubAction;
    A-->C;
    B-->D;
    C-->D;
```

## Automatisierung
tdd. Noch offen, ob das rein mit Skripten und Github Actions geht, oder ob wir Tools wie make oder n8n einsetzen müssen/wollen.