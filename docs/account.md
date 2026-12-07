## IOB Mobile Account

Ein IOB Mobile Account ist optional. FREE, Local PRO und ein auf diesem Gerät gekauftes oder wiederhergestelltes PRO-Abo lassen sich ohne Login verwenden. Ein Account ergänzt einen gültigen PRO-Zugang um Cloud-Backups, Widget Relay mit Cloud-Fallback und accountbasierte plattformübergreifende PRO-Nutzung.

Ein Account allein schaltet keine Premium-Funktionen frei. Dafür ist ein gültiger PRO-Zugang erforderlich, zum Beispiel ein gekauftes Abo, eine gültige Account-Freigabe, eine bestehende Testphase oder Special PRO.

### Was der Account bringt

- Cloud-Backups deiner gesamten lokalen App-Konfiguration
- Wiederherstellung dieser Konfiguration auf anderen Geräten
- Vergleich verfügbarer Online-Backups mit deinem aktuellen lokalen Stand
- kontoabhängige, plattformübergreifende PRO-Nutzung auf bis zu 5 Geräten - auch auf der jeweils anderen Plattform
- Widget Relay: Zwischenspeichern von Widget-Werten im Account und Cloud-Fallback auf anderen angemeldeten Geräten

### Registrierung und Anmeldung

- Der Einstieg in die App erfolgt direkt ohne Registrierung.
- Öffne **PRO & Käufe**, um ein PRO-Abo zu kaufen oder wiederherzustellen. Erst nach bestätigtem PRO-Abo wird die Neuregistrierung angeboten; sie bleibt optional.
- Wenn du bereits einen Account mit PRO-Freigabe, einer laufenden Testphase oder Special PRO hast, kannst du diesen über **PRO & Käufe** anmelden, ohne erneut ein Abo zu kaufen.
- Registriert wird mit E-Mail-Adresse und Passwort.
- Nach der Registrierung wird eine Verifizierungs-E-Mail verschickt.
- Die Verifizierung muss auf einem Gerät geöffnet werden, auf dem IOB Mobile installiert ist.

### Bestehende Testphasen und Special PRO

Bereits gewährte Testphasen behalten bis zum ursprünglichen Ablauf den vollen PRO-Umfang, einschließlich Widgets und der Account-Funktionen. Ein Update verkürzt diese Testphasen nicht. Die neue Version bewirbt keine neuen kostenlosen Testphasen; verlasse dich auf den für deinen Account angezeigten Status.

**Special PRO** ist eine direkt beim Account hinterlegte PRO-Freischaltung. Sie entspricht im Funktionsumfang PRO, ist aber kein gekauftes oder automatisch verlängerndes Store-Abo. In **PRO & Käufe** wird sie entsprechend gekennzeichnet.

### E-Mail-Verifikation

Die Verifikation ist Voraussetzung dafür, dass plattformübergreifiges PRO-Sharing über den Account genutzt werden kann.

In den Account-Einstellungen siehst du:

- ob deine E-Mail verifiziert ist
- ob Cross-Platform-Abo-Sharing verfügbar ist
- auf wie vielen Geräten ein geteiltes Abo derzeit verwendet wird

### Passwort zurücksetzen

- Das Zurücksetzen wird per E-Mail-Link gestartet.
- Der Link muss auf einem Mobilgerät mit installierter IOB-Mobile-App geöffnet werden.

### Cloud-Backups

Wenn du mit einem Account angemeldet bist und einen gültigen PRO-Zugang hast, kannst du die gesamte lokale App-Konfiguration in der IOB-Cloud sichern. Dazu gehören:

- alle Konfigurationen
- alle Seiten
- alle Datenpunkte
- MQTT-Einstellungen je Konfiguration

Die App speichert serverseitig die letzten 4 Backups pro Benutzerkonto. Beim Wiederherstellen wird die komplette lokale Konfiguration überschrieben.

Diese Cloud-Backups sind von den **MQTT-/ioBroker-Backups eines Dashboards** zu unterscheiden. MQTT-/ioBroker-Backup und Restore sind bereits in Local PRO enthalten und benötigen keinen IOB-Mobile-Account.

### Backup prüfen und wiederherstellen

In den Account-Einstellungen findest du:

- `Backup prüfen`
- `Konfiguration sichern`
- `Backup wiederherstellen`

Beim Prüfen oder Wiederherstellen zeigt die App:

- Zeitpunkt des Backups
- enthaltene Konfigurationen
- Seiten und Datenpunkte je Konfiguration
- lokale und Online-Stände im Vergleich

### PRO über den Account

- Freigabe einer aktiven iOS- oder Android-PRO-Lizenz auf bis zu 5 Geräte, auch der jeweils anderen Plattform
- Erhalt vorhandener Testphasen und direkt hinterlegter Special-PRO-Freischaltungen

Wichtig:

- Die App prüft das Gerätelimit, ist das Limit erreicht, kann kein weiteres Gerät die geteilte Lizenz nutzen, bis ein Gerät entfernt wird.
- Die Geräteverwaltung ist direkt in der App erreichbar.
- Ein **Local-PRO-Kauf** wird nicht über den IOB-Mobile-Account geteilt. Er wird mit demselben Store-Konto auf derselben Plattform wiederhergestellt.

### Wechsel zu Local PRO

Wenn Local PRO dein wirksames Paket wird, wird ein vorhandener Account **nur auf diesem Gerät abgemeldet**. Login und Account-Funktionen werden ausgeblendet. Der Account selbst wird dabei nicht gelöscht; lokale Konfigurationen und ioBroker-Sicherungen bleiben erhalten.

Solange ein gültiger PRO-Zugang besteht, hat dieser Vorrang. Ein zusätzlicher Local-PRO-Kauf meldet dich daher nicht sofort ab und kündigt kein Abo. Erst wenn der PRO-Zugang endet, wird Local PRO verwendet. Mit einem später erneut aktiven PRO-Abo kannst du die Account-Funktionen wieder nutzen.

### Account löschen

Beim Löschen des Accounts:

- werden Cloud-Backups entfernt
- geht Cross-Platform-Sharing verloren
- bleiben lokale Daten auf dem Gerät erhalten
- bleiben Store-Käufe erhalten; ein laufendes Store-Abo wird dadurch **nicht gekündigt** und muss bei Bedarf separat im jeweiligen Store verwaltet werden

Das Löschen eines Accounts kann **nicht** rückgängig gemacht werden.

### Verwandte Themen

- [IOB PRO](./iob-pro)
- [Einstellungen](./settings)
