# 📖 Beatrice Rossi Flipbook

Ein interaktives Flipbook zur Anzeige von Beatrice Rossi's Bildern.

## 🌐 Wie sehe ich die Seite?

Es gibt mehrere Möglichkeiten, das Flipbook anzuzeigen:

### Option 1: GitHub Pages (Empfohlen)

1. Gehe zu den **Repository Settings** (Einstellungen)
2. Scrolle zum Abschnitt **"Pages"** in der linken Seitenleiste
3. Unter **"Source"** (Quelle) wähle **"Deploy from a branch"**
4. Wähle den **"main"** Branch und **"/ (root)"** als Ordner
5. Klicke auf **"Save"** (Speichern)
6. Nach wenigen Minuten ist die Seite unter folgender URL verfügbar:
   ```
   https://melajana.github.io/beatricerossi-flipbook/
   ```

### Option 2: Lokale Anzeige

1. **Lade das Repository herunter:**
   - Klicke auf den grünen **"Code"** Button
   - Wähle **"Download ZIP"**
   - Entpacke die ZIP-Datei

2. **Öffne die Datei:**
   - Navigiere zum entpackten Ordner
   - Doppelklicke auf die Datei `index.html`
   - Das Flipbook öffnet sich in deinem Standard-Browser

### Option 3: Mit Git (für Entwickler)

```bash
# Repository klonen
git clone https://github.com/Melajana/beatricerossi-flipbook.git

# In den Ordner wechseln
cd beatricerossi-flipbook

# Mit einem lokalen Server öffnen (z.B. mit Python)
python3 -m http.server 8000

# Dann im Browser öffnen: http://localhost:8000
```

## 🎮 Bedienung

- **Weiter-Button** oder **Pfeil-rechts-Taste**: Zur nächsten Seite
- **Zurück-Button** oder **Pfeil-links-Taste**: Zur vorherigen Seite
- **Auf Mobilgeräten**: Wische nach links/rechts zum Blättern
- **Fortschrittsbalken**: Zeigt den aktuellen Fortschritt im Flipbook

## 📂 Inhalt

Das Flipbook enthält 24 Bilder aus der Beatrice Rossi Fiona Serie vom 25.10.23.

## 🔧 Technische Details

- Reine HTML/CSS/JavaScript Implementierung
- Keine externen Abhängigkeiten erforderlich
- Responsive Design für Desktop und Mobile
- Tastatur- und Touch-Unterstützung

## 📝 Hinweis

Falls die Bilder nicht laden, stelle sicher, dass:
1. Alle Bilddateien im gleichen Ordner wie `index.html` sind
2. Die Dateinamen korrekt sind (BRO_Rossi_Fiona_*.jpg)
3. Du die Seite von einem Webserver (nicht nur als Datei) öffnest, wenn du GitHub Pages nutzt
