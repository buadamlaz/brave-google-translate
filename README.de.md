![Rechtsklick und die ganze Seite übersetzen. Vollständige Google-Seitenübersetzung für Brave.](screenshots/hero.png)

# Google Übersetzer für den Brave-Browser

[English](README.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · **Deutsch** · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**Klicke in Brave mit der rechten Maustaste auf eine beliebige Seite und übersetze sie komplett mit Google Übersetzer.** Die Seite bleibt, wo sie ist: gleiche Adresse, gleiches Layout, gleiche Anmeldung. Nur die Sprache ändert sich.

**[Herunterladen](https://github.com/buadamlaz/brave-google-translate/releases)** · [Installation](#install) · [Datenschutz](#privacy)

Dies ist eine geänderte Version der offiziellen [Google-Übersetzer-Erweiterung](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb) (auf Basis von Version 2.0.18). Die offizielle Erweiterung überlässt die Seitenübersetzung dem eingebauten Übersetzer von Chrome, den Brave durch das eigene Brave Translate ersetzt. Diese Version baut die vollständige Seitenübersetzung mit Google direkt in die Erweiterung ein.

## Die ganze Seite übersetzen

**1. Klicke mit der rechten Maustaste auf eine leere Stelle und wähle *Translate page with Google*.**

![Kontextmenü mit hervorgehobenem Eintrag Translate page with Google](screenshots/right-click-menu.png)

**2. Die Seite wird an Ort und Stelle übersetzt.** Links funktionieren weiter, auch wenn sich die Wortstellung ändert.

| Vorher | Nachher |
|---|---|
| ![Spanische Seite vor der Übersetzung](screenshots/page-original.png) | ![Dieselbe Seite auf Englisch](screenshots/page-translated.png) |

**3. Scrolle einfach weiter.** Der Rest wird übersetzt, sobald du dort ankommst. Auch bei langen Seiten kannst du sofort loslesen.

**4. Lieber das Original?** Klicke in der Ecke auf *Show original*, und der ursprüngliche Text ist wieder da.

Das funktioniert auch mit:

- **Später geladenen Inhalten,** zum Beispiel neuen Kommentaren oder endlosen Feeds.
- **Seiten, auf denen du angemeldet bist.** Nichts wird über eine Proxy-Seite geöffnet.
- **Code und Textfeldern.** Sie bleiben unverändert, deine Entwürfe und Codebeispiele also auch.

<sub>Die Screenshots der Seiten sind echt. Das Kontextmenü ist zur Veranschaulichung gezeichnet. Unsere Menüeinträge gibt es nur auf Englisch und Türkisch.</sub>

## Markierten Text übersetzen

Markiere Text, klicke mit der rechten Maustaste und wähle *Translate selected text*. Das Symbol, das bei jeder Markierung erschien, ist weg. Das Übersetzungsfenster nimmt jetzt bis zu 1.000 statt 250 Zeichen auf. Längere Texte werden in Google Übersetzer geöffnet.

| Markierter Text | Fenster in der Symbolleiste |
|---|---|
| ![Übersetzungsfenster neben dem markierten Text](screenshots/selection.png) | ![Symbolleistenfenster mit einer Übersetzung](screenshots/popup.png) |

<a name="privacy"></a>
## Änderungen beim Datenschutz

In der offiziellen Erweiterung haben wir weder Analyse-Tools noch Werbe-Tracking gefunden, sie gab aber mehr weiter, als für eine Übersetzung nötig ist. Das haben wir entfernt:

| Offizielle Erweiterung | Diese Version |
|---|---|
| Übersetzungs- und Audioanfragen verraten, auf welcher Website du bist | Anfragen laufen im Hintergrund, ohne den Namen der Website |
| Übersetzungen im Symbolleistenfenster senden ein Google-Cookie (`NID`) | Es wird kein Cookie gesendet |
| Ein Klick auf das Symbol sendet den markierten Text sofort | Der Text wird nur ins Feld eingefügt; gesendet wird erst, wenn du die Eingabetaste drückst |
| Schriftart und Schließen-Symbol werden von Google geladen | Werden nicht mehr heruntergeladen |

Geprüft haben wir das, indem wir die Netzwerkanfragen der Erweiterung in Brave aufgezeichnet haben. Beim Surfen, Tippen und Markieren von Text wurde nichts gesendet.

**Das erhält Google weiterhin:** den übersetzten Text, deine IP-Adresse und die Information, dass die Anfrage von einer Erweiterung kommt. Öffnet sich ein Tab mit Google Übersetzer, gelten die normalen Google-Cookies. Übersetze keine Passwörter, Bankseiten oder privaten Nachrichten.

<a name="install"></a>
## Installation

1. Lade die Zip-Datei unter [Releases](https://github.com/buadamlaz/brave-google-translate/releases) herunter und entpacke sie in einen festen Ordner.
2. Öffne `brave://extensions` und aktiviere den **Entwicklermodus** (Developer mode).
3. Klicke auf **Entpackte Erweiterung laden** (Load unpacked) und wähle den Ordner, der `manifest.json` enthält.
4. Deaktiviere die offizielle Google-Übersetzer-Erweiterung, falls sie installiert ist.
5. Öffne die Optionen der Erweiterung, wähle deine Sprache und speichere.
6. Lade bereits geöffnete Tabs neu.

Automatische Updates gibt es nicht. Zum Aktualisieren ersetzt du die Dateien und klickst unter `brave://extensions` auf das Symbol zum Neuladen.

### Optional: Braves eigenen Übersetzungseintrag ausblenden (Windows)

Er kann im Menü bleiben, auch wenn Brave Translate in den Einstellungen ausgeschaltet ist. Führe dies in PowerShell **als Administrator** aus:

```powershell
reg add "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /t REG_DWORD /d 0 /f
```

Öffne danach `brave://policy` und klicke auf die Schaltfläche zum Neuladen der Richtlinien (Reload policies). Brave meldet dann möglicherweise, dass der Browser von deiner Organisation verwaltet wird. Der Grund ist diese Richtlinie. So machst du es rückgängig:

```powershell
reg delete "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /f
```

## Bekannte Einschränkungen

- Text in Bildern, eingebetteten Frames (iframes) und auf `brave://`-Seiten wird nicht übersetzt.
- Jede neue Seite muss erneut über das Menü übersetzt werden.
- Die Seitenübersetzung nutzt eine kostenlose Google-Adresse ohne Garantie. Wenn `HTTP 429` erscheint, warte kurz und klicke auf *Try again*.

## Quellcode und Lizenz

Der von uns geschriebene Code ist Open Source unter der [MIT-Lizenz](LICENSE): `sayfa_cevir.js` (Seitenübersetzung), `sayfa_arka.js` (Menü und Hintergrundanfragen) sowie unsere Änderungen an anderen Dateien. Neue Blöcke in den Originaldateien sind mit `EK` gekennzeichnet.

**Die MIT-Lizenz gilt nicht für die Dateien von Google.** Der übrige Code, die Symbole und der Name Google Translate gehören Google LLC. Im offiziellen Paket haben wir keine Open-Source-Lizenz gefunden.
