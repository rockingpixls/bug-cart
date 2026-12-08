# VT Kart – Grau-Prototyp

Zwei Dateien:

- **index.html**: der Screen (Laptop, Beamer, LED-Wand). 3D-Strecke mit Three.js, Lobby mit QR-Code, Splitscreen für bis zu 4 Spieler, 3 Runden.
- **controller.html**: der Handy-Controller. Lenken durch Drehen des quer gehaltenen Handys (wie ein Lenkrad), dazu Buttons für Gas, Bremse und Item.

Die Verbindung läuft über WebRTC (PeerJS). Der öffentliche PeerJS-Server stellt nur den Kontakt her, danach gehen die Daten direkt vom Handy zum Laptop. Beide Geräte brauchen Internet.

## Online stellen (nötig, weil Handys Sensoren nur über https:// freigeben)

Den Ordner mit beiden Dateien auf einen kostenlosen statischen Hoster legen, z. B.:

- **GitHub Pages**: neues Repository anlegen, beide Dateien hochladen, unter Settings → Pages aktivieren.
- **Netlify Drop**: den Ordner auf app.netlify.com/drop ziehen.

Danach auf dem Laptop `https://…/index.html` öffnen und `F` für Vollbild drücken.

## Spielen

1. Handy scannt den QR-Code, Name eingeben, „Verbinden & Sensor freigeben“ tippen.
2. Handy quer halten. Die Haltung beim ersten Quer-Halten ist „geradeaus“. Mit **Zentrieren** neu setzen.
3. Item-Button am Handy (oder Leertaste am Laptop) startet das Rennen.
4. Falls die Lenkung falsch herum ist: **Richtung umkehren**. **Lenkung: ruhig/normal/scharf** ändert die Empfindlichkeit.

Ohne Handy testen: in der Lobby `1` (Pfeiltasten, Item = Shift rechts) oder `2` (WASD, Item = Q) drücken.
Die Seite funktioniert dafür auch als lokale Datei.

## Wo man was anpasst (index.html)

- `CTRL`: Kontrollpunkte der Strecke [x, Höhe, z]
- `P`: Fahrphysik (Beschleunigung, Höchstgeschwindigkeit, Lenkung, Grip)
- `LAPS`, `TRACK_W`, `COLORS`
- `makeKart()`: Kart-Modell. Der graue Kopf ist der Platzhalter für die Mitarbeiter-Figuren.
- `onItemPress()`: Hier kommen später die echten Items rein (gerade ein Test-Turbo).
