# Die besondere Basis

Interaktive Lernumgebung zur Einführung der eulerschen Zahl e im Mathematikunterricht der Oberstufe.
Alles läuft direkt im Browser, auf PC, Tablet, Smartboard und Smartphone. Eine Installation oder Anmeldung ist nicht nötig.

**Online:** https://schmechelj.github.io/Basis-e/

## Leitfrage

Gibt es eine Basis *a*, für die die Ableitung von *f*(*x*) = *a*<sup>*x*</sup> wieder genau *f* ist?

Die Ableitung wird dabei näherungsweise mit dem Differenzenquotienten berechnet (*h* = 0,00001). Eine Wertetabelle und die Graphen von *f* und *f*′ mit der Tangente im Punkt (0|1) machen die Unterschiede sichtbar.

## Ablauf in acht Schritten

| Schritt | Inhalt |
|---|---|
| 1. a = 2 | Vergleich von *f* und *f*′, Steigung der Tangente in (0\|1) ablesen |
| 2. a = 3 | dasselbe für eine größere Basis |
| 3. Eingrenzen | Die gesuchte Basis liegt zwischen 2 und 3. |
| 4. a = 2,5 | Test der Mitte |
| 5. Genauer eingrenzen | Die gesuchte Basis liegt zwischen 2,5 und 3. |
| 6. Neue Spalte | Der Quotient *f*′(*x*) : *f*(*x*) ist für jede Basis konstant. |
| 7. Selbst forschen | Mit Schieberegler und Feinschritten die Basis finden, für die der Faktor 1 ist |
| 8. Auflösung | Die gesuchte Basis ist e = 2,718281828… |

Jeder Schritt enthält eine kurze Aufgabe mit sofortiger Rückmeldung. Der nächste Schritt wird erst nach einer richtigen Antwort freigegeben.

## Bedienung

- **Graph:** Beim Überfahren mit der Maus (oder beim Ziehen mit dem Finger) zeigt ein Fenster die Werte von *f*(*x*) und *f*′(*x*).
- **Helle und dunkle Ansicht:** Umschalter oben rechts; die Wahl wird im eigenen Browser gemerkt. Standard ist die dunkle Ansicht.
- **Neu starten:** setzt den Ablauf auf Schritt 1 zurück.
- **Lehrkraft: Pflichtteil überspringen:** springt nach Eingabe eines Passworts direkt zum freien Teil ab Schritt 6, z. B. für eine Demonstration am Smartboard. Das Passwort verhindert nur versehentliches Überspringen und ist kein echter Zugriffsschutz.

## Technik und Datenschutz

- Die gesamte Anwendung besteht aus einer einzigen Datei (`index.html`) ohne externe Bibliotheken oder Schriften. Sie funktioniert auch offline, z. B. heruntergeladen auf einem Schulrechner.
- Die Seite lädt nichts von fremden Servern. Es gibt kein Tracking und keine Cookies; nur die Wahl zwischen heller und dunkler Ansicht wird im `localStorage` des eigenen Browsers gespeichert.
- Beim Aufruf über GitHub Pages verarbeitet GitHub als Hoster technisch notwendige Verbindungsdaten (z. B. die IP-Adresse), wie bei jeder Webseite.

## Lizenz

Copyright (C) 2026 SchmechelJ

Dieses Programm ist freie Software: Sie können es unter den Bedingungen der **GNU General Public License**, wie von der Free Software Foundation veröffentlicht, weitergeben und/oder verändern, entweder gemäß Version 3 der Lizenz oder (nach Ihrer Wahl) jeder späteren Version. Es wird ohne jede Gewährleistung bereitgestellt. Den vollständigen Lizenztext enthält die Datei [`LICENSE`](LICENSE).

## Veröffentlichen mit GitHub Pages

1. Repository `Basis-e` anlegen und die drei Dateien dieses Ordners hochladen: `index.html`, `README.md`, `LICENSE`.
2. Im Repository unter **Settings → Pages** bei *Build and deployment* die Quelle **Deploy from a branch** wählen, Branch **main**, Ordner **/ (root)**, und speichern.
3. Nach ein bis zwei Minuten ist die Seite unter https://schmechelj.github.io/Basis-e/ erreichbar.
4. Für einen QR-Code die Adresse in einen beliebigen QR-Code-Generator eingeben.

Änderungen an `index.html` werden nach dem Hochladen automatisch neu veröffentlicht.
