# Systemische Einordnung und Begründungen

Diese Datei sammelt begriffliche und konzeptionelle Klärungen,
die für mein eigenes Verständnis der Systemintegration relevant sind.
Sie dient nicht der Einführung für Anfänger*innen,
sondern der Einordnung dessen, was ich tue und warum.

---

## 1. Was mit „Netzwerkdiagnose“ gemeint ist

Netzwerkdiagnose bezeichnen hier nicht
„Netzwerk konfigurieren“ oder „optimieren“, sondern
das systematische Prüfen von Verbindungen, um Fehler einzugrenzen.

Kernfragen sind:
- Ist ein Ziel grundsätzlich erreichbar?
- Scheitert die Verbindung lokal, im Netz oder am Ziel?
- Betrifft das Problem alle Verbindungen oder nur bestimmte?

Werkzeuge wie `ping` oder `traceroute` beantworten mir diese Fragen (Stand: 12/25).
Sie liefern Informationen über den Zustand der Verbindung selbst.

Netzwerkdiagnose ist damit kein Selbstzweck,
sondern Voraussetzung für jede weitere Fehleranalyse.
Ohne diese Einordnung bleibt jede Maßnahme spekulativ.

---

## 2. Warum es sinnvoll ist zu prüfen, *wo* eine Verbindung scheitert

Ein Verbindungsproblem ist kein einheitliches Phänomen.
Es kann entstehen durch:
- lokale Ursachen
- Netzwerkpfade (Router, Provider)
- entfernte Systeme (Zielserver, Dienste)

Das Prüfen des Scheiterpunkts dient dazu,
Ursachen logisch auszuschließen und den Fehlerpunkt zu lokalisieren.
Ich möchte Probleme nicht sofort „lösen“, sondern sie erst eingrenzen.

---

## 3. Was mit „Systemverständnis“ gemeint ist

Systemverständnis bedeutet hier nicht umfassendes Detailwissen,
sondern die Fähigkeit, Systeme in Ebenen zu denken.

Beispiele für solche Ebenen:
- physische Verbindung
- Netzwerkebene
- Namensauflösung
- Dienste
- Anwendungen

Ein Test wie Beispielweise:

- `ping 8.8.8.8`
- `ping google.com`

trennt diese Ebenen voneinander.
Probleme werden nicht als diffuse Störungen betrachtet,
sondern als Effekte bestimmter Systemschichten.

*****************************************************************

      Exkurs: Ebenentrennung durch IP- und Namensaufrufe

*****************************************************************

Ein Vergleich zwischen `ping 8.8.8.8` und `ping google.com`
ermöglicht die analytische Trennung beteiligter Systemebenen.

Der IP-basierte Aufruf prüft ausschließlich die IP-Erreichbarkeit
und testet Routing sowie Paketübertragung unabhängig von DNS.
Der Namensaufruf erweitert diesen Test um einen vorgelagerten
Schritt der Namensauflösung, bevor die eigentliche
Paketübertragung beginnt.

Die gemessenen Round-Trip-Zeiten (`min/avg/max/stddev`)
beziehen sich ausschließlich auf die ICMP-Paketlaufzeit
und enthalten keine DNS-Auflösung, da diese einmalig
vor dem ersten Paket erfolgt.

Unterschiedliche Messergebnisse zwischen IP- und Namensaufrufen
lassen daher keine unmittelbare Aussage über die DNS-Leistung zu,
sondern verengen den Suchraum auf Systemebenen,
die beim Namensaufruf zusätzlich beteiligt sind
(z. B. Namensauflösung oder zielabhängige Netzwerkpfade).


             DNS und Routing
     lösen unterschiedliche Probleme.

DNS liefert die Zieladresse (Name → IP).
Routing bestimmt den Weiterleitungsweg (IP → Pfad).

DNS ist Voraussetzung für die Adressierung,
Routing realisiert den Transport.

DNS bestimmt, welches Ziel angesprochen wird.
Routing bestimmt, wie dieses Ziel erreicht wird.

******************************************************************

---

## 4. Warum reproduzierbare Befehle relevant sind

Ein reproduzierbarer Befehl ist ein Befehl,
dessen Ausführung unter gleichen Bedingungen
vergleichbare Ergebnisse liefert.

Reproduzierbarkeit ist notwendig, um:
- Ergebnisse zu vergleichen (vorher / nachher)
- Tests zu dokumentieren
- Beobachtungen nachvollziehbar zu machen
- Aussagen zu begründen statt zu vermuten

Beispiel:
`ping -c 10 google.com`
ist reproduzierbarer als ein unbegrenzter Ping,
weil Umfang und Dauer definiert sind.

Reproduzierbarkeit ist somit Voraussetzung für Zusammenarbeit,
Dokumentation und Fehlerkommunikation.

---

## 5. Warum eine klare Ordnerstruktur sinnvoll ist

Die Ordnerstruktur dient nicht der Ästhetik,
sondern der funktionalen Trennung unterschiedlicher Arbeitsarten:

- Werkzeuge und Befehle
- Testergebnisse
- Erläuterungen
- Analysen

Diese Trennung ist notwendig in Kontexten, in welchen
Dokumentation, Tests und Auswertung
nicht vermischt, sondern zugeordnet werden. Hier entstehen Inhalte
nicht zufällig sondern bewusst.
