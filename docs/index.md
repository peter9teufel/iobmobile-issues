## Inhalt

* <a href="./account">IOB Mobile Account</a>
* <a href="./config">Konfiguration</a>
* <a href="./dashboard-config">Dashboard konfigurieren</a>
* <a href="./settings">Einstellungen</a>
* <a href="./view-options">Darstellungs-Optionen</a>
* <a href="./iob-pro">FREE, Local PRO und PRO-Abo</a>
* <a href="./widgets">Homescreen-Widgets und Widget Relay</a>
* <a href="./thermostat">Datenpunkt Typ Thermostat</a>

## Erste Schritte

Der Start mit IOB Mobile kurz zusammengefasst:

* App direkt ohne Registrierung oder Login starten
* Konfiguration erstellen, um die App mit deinem ioBroker zu verbinden
* Seiten erstellen
* Datenpunkte auswählen und konfigurieren
* Dashboard ansehen und über die Darstellungsoptionen Sortierung und Gliederung verfeinern

### Welches Paket passt zu dir?

* **FREE:** kostenlos mit einer Konfiguration, bis zu drei Hauptseiten und 20 Datenpunkten. Keine Unterseiten.
* **Local PRO:** alle lokalen Premium-Funktionen als Einmalkauf, einschließlich MQTT-/ioBroker-Backup und Restore. Ohne IOB-Mobile-Account; keine Homescreen-Widgets oder Cloud-Funktionen.
* **IOB Mobile PRO:** monatliches Abo mit allen Local-PRO-Funktionen und Homescreen-Widgets. Mit optionalem Account zusätzlich Widget Relay mit Cloud-Fallback, Cloud-Backups und accountbasierte plattformübergreifende PRO-Nutzung.

Unter **PRO & Käufe** kannst du die Pakete vergleichen, deinen aktuellen Zugang sehen und Käufe wiederherstellen. Einen neuen <a href="./account">IOB Mobile Account</a> kannst du nach dem Kauf oder der Wiederherstellung eines PRO-Abos anlegen. Bestehende Accounts lassen sich dort gezielt anmelden, um vorhandene PRO-Berechtigungen zu laden.

Die Hilfe beschreibt den Stand ab Version **2.0.0**. Eine neue Registrierung wird nicht mehr mit einem kostenlosen PRO-Test beworben. Bereits gewährte Testphasen bleiben bis zum angezeigten Ablauf mit vollem PRO-Umfang gültig.

Für die Verbindung brauchst du **SimpleAPI** sowie einen Server für Live-Daten: **Native WebSocket** über den WS-Adapter oder den Web-Adapter mit aktiviertem internem WebSocket-Server. Für vorhandene Socket.IO-Installationen bleibt **Socket.IO (Legacy)** verfügbar. Web 10 benötigt Native WebSocket.

Neue Konfigurationen wählen Native WebSocket vor; vorhandene Profile behalten ihr bisheriges Protokoll. Trage den zum gewählten Server passenden Live-Port selbst ein. Ein Protokollwechsel ändert eingetragene Ports nicht automatisch.

Gib als Host nur die IP-Adresse oder den Hostnamen an, ohne `http://`, `https://`, Port oder Pfad, zum Beispiel `192.168.1.200` oder `iobroker.local`. Einzelheiten zu Ports, Authentifizierung, HTTPS/WSS und zum Umstellen einer bestehenden Konfiguration findest du unter <a href="./config">Konfiguration</a>.

## Fragen, Wünsche oder Probleme?
Für Fragen oder auch wenn du einen Fehler in der App entdeckts hast oder einen Wunsch für eine Erweiterung hast... hier auf Github bist du dafür goldrichtig. Eröffne jederzeit gerne ein Ticket und es
wird dir geholfen, entweder direkt von mir oder der Community.

Schau auch gerne auf https://answer.iobmobile.thweb.net vorbei, dort kannst du dich gerne registrieren und Fragen stellen. Der Vorteil der Plattform ist, dass zukünftige User die Fragen einfach
durchsuchen können und sich ebenfalls die Community gegenseitig helfen könnte.

Last but not least gibt es auch noch einen Thread im ioBroker Forum (https://forum.iobroker.net/topic/75104/iob-mobile-app-f%C3%BCr-android-und-ios), dies sei aber nur der Vollständigkeit halber hier
erwähnt. Der Thread wird doch mit der Zeit sehr unübersichtlich und schwer zu verfolgen, deshalb Fragen, Wünsche oder Fehler lieber als Github Issue oder der IOB Mobile Answer Plattform.
