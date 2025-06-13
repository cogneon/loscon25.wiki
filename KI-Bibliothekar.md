Der **loscon25 KI Bibliothekar** (KIB) sorgt im Hintergrunde dafür, dass wir im Lauf der lernOS Convention und danach eine ordentliche Dokumentation in Form des loscon25 Un-[Konferenzbands](https://de.wikipedia.org/wiki/Tagungsband) bekommen, die wir im Nachgang weiter verwenden können. Der KIB besteht aus einem "KI Agent", der aus verschiedenen Systemen Inhalte holt und mithilfe eines LLM im Github Repostory "loscon25 Un-Konferenzband" ([loscon25doku](https://github.com/cogneon/loscon25doku)) bereitstellt.

## Quellen
- **Pretalx:** alle Programmpunkte inkl. Titel, Beschreibung (lang/kurz), Dokumente, Referent:innen (Bewertung?)
- **Etherpad:** je ein Pad pro Programmpunkt (vorstrukturiert), in das textuelle Dokumentation (keine Tabellen) eingetragen werden kann
- **Teams:** Aufzeichnung, Transkript, Zusammenfassung (Teilnehmende remote? Chat?)

## Workflow
Aus **pretix** werden für die Kapitel der Titel des Programmpunkts, die Kurzbeschreibung und die Akteure (Referent:innen, Session Owner, Podcaster) geholt. Zusammen mit der textuellen Dokumenation aus dem **Etherpad** (ZUMpad?) und dem Transkript des Programmpunkts aus **Teams** wird daraus ein Kapitel für den Unkonferenzband erzeugt. Die Standard **lernos Produktionskette** erzeugt daraus den Unkonferenzband in den üblichen Formaten.

```mermaid
graph LR;
    Titel-->pretalx;
    Beschereibung-->pretalx;
    Speaker-->pretalx;
    notes-->etherpad;
    recording-->teams;
    transkript-->teams;
    chat-->teams;
    pretalx-->LLM;
    etherpad-->LLM;
    teams-->LLM;
    LLM-->chapter;
    LLM-->markdown;
    chapter-->productionchain;
    chapter-->markdown;
    productionchain-->proceedings;
    markdown-->chatbot;
    Speaker-->speakerindex;
    speakerindex-->LLM;
```

## The Brain (Mac mini)
Konfiguration und Software auf dem Mac Mini:

- Ollama (als Service)
- Chatbox (als GUI)
- lernOS Produktionskette (für Produktion von Web- und Download-Versionen, im lernOS Template Leitfaden beschrieben)
   - Github Desktop
   - Pandoc
   - TeX (MacTex)
   - Wandmalfarbe TeX-Template (für PDF-Version)
   - ImageMagick (für Generierung E-Book-Cover)
   - Python (3.12)
   - mkdocs (für Web-Version)
   - mkdocs-material (Theme für Web-Version)
- Sonstiges
   - Nextcloud-Client oder Onedrive-Client (für Datei Sync)?
   - MacWhisper Pro (ACHTUNG: nicht Whisper Translation aus dem App Store)
   - MarkText (WYSIWYG Markdown-Editor)

## Offene Fragen
1. Automatisierung tdd. Noch offen, ob das rein mit Skripten und Github Actions geht, oder ob wir Tools wie make oder n8n einsetzen müssen/wollen.
1. LLM: reicht GPT-4o mini oder brauchen wir etwas mächtigeres? Nutzen wir europäisches LLM?
1. Generieren wir Doku immer neu, oder können wir schauen, wo sich was geöndert hat (Caching, Fingerprinting)?

## Nützliches Wissen
1. Durch Anhängen von *export/txt* an die URL erhält man den Text-Export eines Etherpads.

## Ideen
1. Wie beim CLC Hackathon 2017 den Un-Konferenzband