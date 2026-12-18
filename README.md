# 🎄 Drei Geschenke und dann?

Vor der Weihnachtsfeier stehen alle vor dem Automaten. Die ersten drei bekommen Schokolade. Was passiert beim vierten Versuch?

1. **5 min** – Klone dein Repo, starte `python automat.py` mit Python ab 3.10 und drücke viermal 1, jeweils mit Enter. Beende mit 0.
2. **20 min** – Öffne Issue 01, ergänze die Funktion und teste sie. Nutze vor dem Commit `git add automat.py`.
3. **20 min** – Bearbeite für Issue 02 die Mermaid-Blöcke und die Begründungen hier in der README.md. Nutze vor dem Commit `git add README.md`.
4. **5 min** – Verwende für jeden Commit den Befehl aus dem jeweiligen Issue. Prüfe mit `git status`, pushe mit `git push` und kontrolliere das Ergebnis auf GitHub.

## Klasse – welche Daten und Methoden gehören zusammen?

```mermaid
classDiagram
    class Geschenk {
        +str name
    }
    class Weihnachtsautomat {
        +List~Geschenk~ geschenke
        +Zustand zustand
        +ausgeben() Geschenk
        +nachfuellen() bool
    }
    class Zustand {
        <<enumeration>>
        BEREIT
        AUSGABE
        LEER
    }
    Weihnachtsautomat "0..1" --> "0..3" Geschenk : verwaltet
    Weihnachtsautomat --> Zustand : verwendet
```

Bei leerem Vorrat liefert `ausgeben()` den Wert `None`. Die Konsole ist eine Funktion.

**Deine Begründung** – Welche Klasse ist für den Vorrat verantwortlich? Warum?

## Sequenz – wer ruft wen auf?

```mermaid
sequenceDiagram
    actor B as Benutzer
    participant K as Konsole (main)
    participant A as Weihnachtsautomat
    B->>K: Taste 1
    K->>A: ausgeben()
    alt Vorrat leer
        A-->>K: None
        K-->>B: Leider leer!
    else Vorrat vorhanden
        A-->>K: Geschenk
        K-->>B: Name des Geschenks
    end
    %% GEÄNDERT (Issue 02): Menüwahl 2, Methodenaufruf und beide Rückmeldungen ergänzt
    B->>K: Taste 2
    K->>A: nachfuellen()
    alt Automat war LEER
        A-->>K: true
        K-->>B: Automat wurde mit 3 Geschenken nachgefüllt.
    else Vorrat noch vorhanden
        A-->>K: false
        K-->>B: Nachfüllen nicht möglich
    end

```

**Deine Begründung** – Woran erkennt die Konsole, welche Meldung sie anzeigen soll?

## Zustand – wie reagiert der Automat auf ein Ereignis?

```mermaid
stateDiagram-v2
    [*] --> BEREIT
    BEREIT --> AUSGABE : ausgeben()
    AUSGABE --> BEREIT : Entnahme beendet [Vorrat > 0]
    AUSGABE --> LEER : Entnahme beendet [Vorrat == 0]
    LEER --> LEER : ausgeben() / None

    LEER --> BEREIT : nachfüllen(leer) / true (3 Geschenke)
    BEREIT --> BEREIT : nachfüllen() [nicht leer] / false
    AUSGABE --> AUSGABE : nachfuellen [nicht leer]
 / false
```

AUSGABE dauert nur während des Methodenaufrufs. Die nächste Eingabe ist erst danach möglich.

**Deine Begründung** – Braucht das Nachfüllen einen eigenen Zustand? Begründe anhand deines Codes.
