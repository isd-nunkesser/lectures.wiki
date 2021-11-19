# Beschreibung

Zum Wintersemester 2021 / 2022 habe ich die ISD Companion App ([App Store](https://apps.apple.com/app/id1457002064), [Google Play](https://play.google.com/store/apps/details?id=de.hshl.isd.isdcompanion), [Source Code](https://github.com/RobinNunkesser/isd-companion)) auf Xamarin Forms umgestellt. Einige Teile wie der Stundenplan haben dabei noch nicht den Funktionsumfang der Vorgängerapps, andere Teile wie der Übungsbereich bieten enormes Potential weiterentwickelt zu werden. Dies könnte im Rahmen einer Projekt- oder Bachelorarbeit bearbeitet werden. 

Hier ein paar ausgewählte konkrete Verbesserungsmöglichkeiten:

## Stundenplan

- Export in Kalender App
- Dynamisches Laden aus beispielsweise ASP.NET, Kinvey oder Firebase 

## Übungsaufgaben

### Bitcodierungen

- Grafische Anzeige der Lösungen

### CRC

- Schönere Darstellung der Rechnungen

### Minimaler Spannbaum und Kürzeste Wege

- Grafische Anzeige der Graphen. Mögliche Lösungen:
    + Finden eines passenden nugets
    + Integration der Graphviz-Bibliothek (In C geschrieben (Dokumentation)[https://www.graphviz.org/pdf/libguide.pdf]; Einen Ansatz für die Integration von C Code gibt es (hier)[https://kerry.lothrop.de/c-libraries/#:~:text=However%2C%20it%20is%20entirely%20possible%20to%20call%20C,call%20to%20compile%20it%20for%20iOS%20and%20Android.])
    + Aufbau eines Graphviz-Servers

### Quiz

- Schöneres Design
- Besseres Feedback über das "Ergebnis" des Quiz

### Seitenersetzung

- Alternative Anzeige z.B. mit der Möglichkeit sich Einzelschritte anzeigen zu lassen

### Buddy

- Schöneres Design

### Scheduling

- Anzeige der Rechnungen

### Echtzeitscheduling

- Grafische Anzeige

