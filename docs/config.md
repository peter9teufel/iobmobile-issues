## ioBroker-Konfiguration

Damit IOB Mobile mit deiner ioBroker-Instanz arbeiten kann, müssen die passenden Adapter erreichbar sein.

### Benötigte Verbindungen

IOB Mobile benötigt weiterhin eine erreichbare Instanz von `simple-api`. Für Live-Daten wählst du zusätzlich eines dieser Protokolle:

- **Native WebSocket:** für den eigenständigen `ws`-Adapter oder den `web`-Adapter mit aktiviertem internem WebSocket-Server. Bei Web 10 ist Native WebSocket erforderlich; Socket.IO wird dort nicht mehr angeboten.
- **Socket.IO (Legacy):** für bestehende Installationen mit `socketio` oder einem älteren Web-Adapter mit aktiviertem Socket.IO. Vorhandene App-Konfigurationen bleiben bei diesem Protokoll und werden nicht automatisch umgestellt.

Neue Konfigurationen wählen **Native WebSocket** vor. Der Port für Live-Daten bleibt dabei zunächst leer: Trage den tatsächlich konfigurierten Port deines WS-/Web-Servers ein. Es gibt dafür keinen für alle Installationen passenden Standardport.

Für SimpleAPI ist `8087` ein typischer Standardport, für den bisherigen eigenständigen Socket.IO-Adapter `8084`. Maßgeblich sind immer die Einstellungen deiner laufenden Adapter. Die Protokollauswahl ändert bereits eingetragene Ports nicht automatisch. Eine automatische Erkennung oder ein Wechsel zum anderen Protokoll bei Verbindungsfehlern findet nicht statt.

### Optionaler MQTT-Support

Optional kannst du zusätzlich den Adapter `MQTT Broker/Client` verwenden.

MQTT wird in IOB Mobile für diese Funktionen genutzt:

- automatische Dashboard-Backups in ioBroker
- Anzeige und Wiederherstellung mehrerer MQTT-Backups
- Übertragung von Gerätestatus wie Akkustand und Ladezustand

MQTT-Backups, deren Wiederherstellung und das Senden von Gerätestatus benötigen **Local PRO oder PRO**. Dafür ist kein IOB-Mobile-Account erforderlich. Diese Sicherungen liegen in deiner ioBroker-Instanz und sind keine IOB-Cloud-Backups.

Typischer Standardport:

- MQTT: `1883`

### Host, Protokoll und Authentifizierung

Beim Erstellen einer Konfiguration gibst du im Host-Feld nur den Hostnamen oder die IP-Adresse deiner ioBroker-Instanz an.

- kein `http://`
- kein `https://`
- kein Port

Beispiele:

- richtig: `192.168.1.200`
- richtig: `iobroker.local`
- falsch: `http://192.168.1.200:8081`

Die App ergänzt Protokoll und Ports selbst.

Zusätzliche Optionen pro Konfiguration:

- Authentifizierung mit Benutzername und Passwort für SimpleAPI und die gewählte Verbindung für Live-Daten
- HTTPS für SimpleAPI und den Live-Daten-Server; bei Native WebSocket verwendet die App damit WSS
- MQTT aktivieren
- MQTT-Benutzername und Passwort
- Gerätename für MQTT
- Gerätestatus regelmäßig per MQTT senden

Die Authentifizierungs- und Verschlüsselungseinstellungen gelten gemeinsam für beide Server. Stelle deshalb sicher, dass SimpleAPI und dein WS-/Web-/Socket.IO-Server entsprechend eingerichtet sind. Eine interaktive OAuth2-/2FA-Anmeldung über Native WebSocket wird derzeit nicht unterstützt. Bei einer abgewiesenen Anmeldung zeigt die App den Grund und startet keine weiteren automatischen Anmeldeversuche. HTTPS/WSS wird nicht automatisch auf eine unverschlüsselte Verbindung zurückgestuft.

### Neue Konfiguration anlegen

<img style="margin: 16px 32px 16px 16px" src="https://github.com/peter9teufel/iobmobile-issues/blob/main/screenshots/gif/03-config.gif?raw=true" width="247" height="500">

Der Assistent in der App führt in mehreren Schritten durch:

1. Namen und Host festlegen
2. SimpleAPI-Port, Protokoll für Live-Daten und zugehörigen Port eintragen
3. optional Authentifizierung und HTTPS aktivieren
4. optional MQTT aktivieren
5. optional MQTT-Login hinterlegen
6. optional Gerätestatus per MQTT einschalten

Die Zusammenfassung zeigt das gewählte Protokoll, die Ports sowie Authentifizierung und Verschlüsselung. Über das Bearbeiten-Symbol kannst du die entsprechenden Angaben nochmals ändern. Ports müssen ganze Zahlen von `1` bis `65535` sein.

Beim ersten Speichern legt die App automatisch eine erste Seite `Home` an. Die Abbildung oben zeigt einen älteren Assistentenstand; die Protokollauswahl ist darin noch nicht enthalten.

### Bestehende Konfiguration auf Native WebSocket umstellen

Bearbeite die vorhandene Konfiguration, wähle **Native WebSocket** und trage im Feld **Port für Live-Daten** den Port des WS-/Web-Servers ein. Prüfe bei Bedarf auch Benutzername, Passwort und HTTPS/WSS. Erst beim Speichern wird die Änderung übernommen.

Ein Wechsel von Socket.IO zu Native WebSocket und ein dafür geänderter Live-Port behalten die vorhandene Instanz-/Relay-Zuordnung und die übrigen Dashboard-, MQTT- und Schutzeinstellungen bei. Kontrolliere den Port ausdrücklich: Die App ersetzt den alten Socket.IO-Port nicht automatisch durch einen vermuteten WebSocket-Port.

### Mehrere Konfigurationen

In FREE kannst du **eine Konfiguration** verwenden. Mit **Local PRO oder PRO** kannst du mehrere Konfigurationen anlegen, auch für dieselbe ioBroker-Instanz. Das ist sinnvoll, wenn du verschiedene Dashboards getrennt pflegen willst, zum Beispiel:

- ein kompaktes Smartphone-Dashboard
- ein Wandtablet-Dashboard
- ein separates Dashboard für Gäste oder einzelne Räume

Auf dem Startbildschirm kannst du Konfigurationen:

- öffnen
- bearbeiten
- duplizieren
- löschen

### Verbindungsprüfung

Beim Öffnen einer Konfiguration prüft die App zuerst `simple-api` und danach die gewählte Verbindung für Live-Daten. Bei Native WebSocket müssen auch Bereitschaft und Anmeldung bestätigt sein, bevor das Dashboard geöffnet wird. Der native Startcheck hat ein Budget von zehn Sekunden, der bisherige Socket.IO-Startcheck weiterhin drei Sekunden.

Schlägt eine Prüfung fehl, bleibt die Konfiguration lokal erhalten. Die Startseite zeigt den Fehler und bietet einen erneuten Versuch an. Bei nativen Anmeldefehlern wird der konkrete sichere Hinweis angezeigt; ein anderer Port oder ein anderes Protokoll wird nicht automatisch ausprobiert.

Ist das zuletzt verwendete Dashboard beim App-Start nicht erreichbar, zeigt die Startseite einen Hinweis und bietet **Erneut versuchen** an. Sobald die Verbindung wieder verfügbar ist, kannst du darüber das zuletzt geöffnete Dashboard erneut laden oder stattdessen eine andere Konfiguration wählen.

Bricht die Verbindung in einem bereits geöffneten Dashboard ab, versucht die App bei vorübergehenden Netzwerkfehlern erneut zu verbinden. Nach erfolgreicher Verbindung werden die benötigten Live-Daten neu abonniert und die aktuellen Anfangswerte geladen. Bei einem nicht automatisch behebbaren nativen Anmeldefehler erklärt der Hinweis, dass keine weiteren automatischen Versuche erfolgen. Über **Dashboard schließen** kannst du zur Konfigurationsübersicht zurückkehren. Ein fehlender ioBroker-Zugriff löscht weder deine Konfiguration noch deinen Kauf.

### MQTT-Besonderheiten

- Für automatische MQTT-Backups verwendet die App die erste MQTT-Instanz, also praktisch `mqtt.0`.
- Verwende pro Gerät einen eindeutigen MQTT-Gerätenamen.
- Dieser Name wird auch für Gerätestatus-Themen verwendet.

### Typische Fehlerquellen

- Host mit Protokoll oder Port eingetragen
- SimpleAPI oder der zum gewählten Protokoll passende WS-/Web-/Socket.IO-Server nicht gestartet
- Socket.IO für einen Web-10-Server ausgewählt oder interner WebSocket-Server nicht aktiviert
- falscher Live-Port oder alter Socket.IO-Port nach einem Protokollwechsel
- nicht unterstützte interaktive OAuth2-/2FA-Anmeldung am nativen Server
- HTTPS in der App aktiviert, aber nicht in ioBroker eingerichtet
- Authentifizierung in der App aktiviert, aber Zugangsdaten passen nicht
- MQTT aktiviert, aber Broker oder Zugangsdaten sind falsch

### Verwandte Themen

- [Dashboard konfigurieren](./dashboard-config)
- [Einstellungen](./settings)
