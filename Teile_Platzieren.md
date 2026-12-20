**Platzierung der Teile (compt.)**

Neuer Ansatz: nicht in Dreiecke Teilen, sondern um die nicht viereckigen Teile das kleinstmögliche Reckteck ziehen

- Die Teile sollen der größe nach platziert werden; starte mit dem größten; das kleinste soll als letztens platziert werden
- 1. Teil wird links oben platziert
- für die Teile wird von links nach rechts und von oben nach unten nach platz auf der Platte gesucht

1. Es wird links oben angefangen zu prüfen ob ein Teil platz hat
2.  wenn es kein Platz hat --> wenn Teil ein Rechteck ist --> um 90° drehen und nochmal prüfen
3.  wenn es keinen Platz hat --> nach unten verschieben und verfahren von oben (1.) wiederholen
4. wenn es keinen Platz hat --> so lange nach unten schieben biss die grenze der Holzplatte erreicht wurde *(untere grenze)*
5. wenn es keinen Platz hat --> nach rechts verschieben *um wie viel?; um das größte Teil?; um das kleinste Teil?;*

solange wiederholen bis alle Teile platziert sind


**Mermaid Chart**

```mermaid
flowchart TD
    A[/"Eingabe: Bauplan mit Bauteilen und Holzplattengröße"/]
    B["Nicht rechteckige Teile durch kleinstmögliche umschließende Rechtecke ersetzen"]
    C["Teile nach Größe sortieren: größtes zuerst"]
    D["Nächstes Teil wählen und links oben beginnen"]
    E{"Passt das Teil ohne Überlappung auf die Platte?"}
    F{"Ist das Teil ein Quadrat?"}
    G["Einmal um 90° drehen"]
    H{"Passt das gedrehte Teil?"}
    I["Zurückdrehen"]
    J{"Weitere Suchposition nach unten möglich?"}
    K["Einen Schritt nach unten verschieben"]
    L["Einen Schritt nach rechts verschieben und oben anfangen zu suchen"]
    M{"Noch innerhalb des Suchbereichs der Platte?"}
    N["Teil in passender Orientierung platzieren"]
    O{"Alle Teile platziert?"}
    P[/"Ausgabe: Holzplatte mit platzierten Teilen"/]
    Q(["Fehlermeldung: Kein Platz für das Teil"])

    A --> B --> C --> D --> E
    E -->|Ja| N
    E -->|Nein| F
    F -->|Nein| G --> H
    F -->|Ja| J
    H -->|Ja| N
    H -->|Nein| I --> J
    J -->|Ja| K --> E
    J -->|Nein| L --> M
    M -->|Ja| E
    M -->|Nein| Q
    N --> O
    O -->|Nein| D
    O -->|Ja| P

    classDef process fill:#eef2ff,stroke:#818cf8,color:#000000
    classDef decision fill:#fff7ed,stroke:#fb923c,color:#000000
    classDef result fill:#f0fdfa,stroke:#2dd4bf,color:#000000
    classDef error fill:#fef2f2,stroke:#f87171,color:#000000
    class B,C,D,G,I,K,L,N process
    class E,F,H,J,M,O decision
    class A,P result
    class Q error
    linkStyle default color:#000000
```
