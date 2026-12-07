## Weitere Einstellungen

Die lokalen Premium-Funktionen einschließlich MQTT-/ioBroker-Backup und Restore stehen mit **Local PRO oder PRO** zur Verfügung. **IOB-Cloud-Backups** benötigen dagegen einen gültigen PRO-Zugang und einen angemeldeten IOB-Mobile-Account. Die Pakete kannst du unter [PRO & Käufe](./iob-pro) vergleichen.

Der Tab *Konfiguration* in den Einstellungen bietet noch folgende weitere Möglichkeiten:

* **Menü fixieren:** nutzt du dein Dashboard auf einem Tablet und diese Option ist aktiviert, wird das Drawer Menü mit der Liste deiner Seiten fix auf der linken Seite angezeigt und muss nicht extra geöffnet werden.
* **Zahlenwerte runden:** wenn aktiviert, werden alle Zahlenwerte in den Dashboard Karten auf ganze Zahlen gerundet, wenn deaktiviert, werden alle Zahlenwerte mit 2 Nachkommastellen angezeigt.
* **PIN Schutz:** du kannst deine gesamte Dashboard Konfiguration mit einem PIN schützen, beim Öffnen der Einstellungen des Dashboards muss dann zuerst dieser PIN eingegeben werden, um das Dashboard zu bearbeiten. So kannst du dein Dashboard zB. mit Familienmitgliedern teilen, stellst aber sicher, dass diese nichts verändern oder gar kaputt machen an deiner Konfiguration.
* **In ioBroker sichern (Local PRO oder PRO):** erlaubt es dir, das aktuelle Dashboard in ioBroker zu sichern. Wenn MQTT konfiguriert ist, erfolgt die Sicherung in einem automatisch erstellten Datenpunkt im MQTT Objektbaum, zudem können mehrere Dashboards direkt in ioBroker gesichert und wiederhergestellt werden. Wenn du MQTT nicht nutzt kann immer nur 1 Dashboard direkt in ioBroker gesichert werden, um dies zu tun musst du vorher den Datenpunkt **0_userdata.0.iobmobile.configurations** vom Typ *Zeichenkette* (String) anlegen, in diesem erfolgt dann die Sicherung. Ein IOB-Mobile-Account ist dafür nicht erforderlich.
* **Backups in ioBroker anzeigen (Local PRO oder PRO):** Wenn für deine Konfiguration MQTT aktiviert ist, hast du hier zusätzlich den Menüpunkt *Backups in ioBroker anzeigen*. Dieser öffnet ein Popup mit einer Liste aller in MQTT hinterlegten, automatischen Dashboard Backups für diese ioBroker Instanz. Das neueste Backup ist in der Liste immer ganz oben, anhand des Namens des Backups erkennst du, für welches Dashboard das Backup erstellt wurde. Der Name des Dashboards entspricht immer jenem Namen, den du beim Erstellen der Konfiguration gewählt hast.
* **Von ioBroker importieren:** Ohne aktiviertes MQTT kannst du eine Sicherung aus **0_userdata.0.iobmobile.configurations** importieren. Dieser Standardimport bleibt auch in FREE verfügbar; die Grenzen deines Pakets gelten weiterhin. Beachte die Bestätigung: Beim Wiederherstellen werden die Seiten und Datenpunkte des aktuellen Dashboards überschrieben.

<img style="margin: 16px 32px 16px 16px" src="https://github.com/peter9teufel/iobmobile-issues/blob/main/screenshots/framed/13-settings_framed.png?raw=true" width="247" height="500">

### PRO & Käufe

Die Übersicht **PRO & Käufe** ist auf der Startseite und in den Dashboard-Einstellungen erreichbar. Sie zeigt FREE, Local PRO und das PRO-Abo als getrennte Pakete, kennzeichnet das aktuell aktive Paket und zeigt die im Store verfügbaren Preise an.

Hier kannst du:

* Local PRO als Einmalkauf oder das monatlich automatisch verlängernde PRO-Abo kaufen
* Käufe mit deinem Store-Konto wiederherstellen
* einen vorhandenen IOB-Mobile-Account anmelden, sofern du dich nicht im Local-PRO-Modus befindest
* nach einem bestätigten Kauf oder Restore des PRO-Abos optional einen Account registrieren

Special PRO wird als aktiver PRO-Zugang mit einem Hinweis auf die direkte Account-Freischaltung angezeigt. Es handelt sich dabei nicht um ein gekauftes Store-Abo.

### Account-Einstellungen

Wenn ein IOB Mobile Account angemeldet ist, hast du im Drawer Menü über *Account* bzw. über den Tab *Account* Zugriff auf die Account-Einstellungen. Im Local-PRO-Modus werden Login und Account-Einträge ausgeblendet. Für Cloud-Backups und deren Wiederherstellung ist zusätzlich ein gültiger PRO-Zugang nötig.

Zu den Account-Funktionen gehören:

* **Status:** zeigt die E-Mail Adresse mit der die App aktuell angemeldet ist
* **PRO-Status:** zeigt den vorhandenen Zugang und dessen Gültigkeit; ein Account-Zugang kann auch aus einer laufenden Testphase oder Special PRO stammen
* **Backup prüfen:** lädt verfügbare Backups aus deinem IOB Mobile Account und zeigt Details dazu an
* **Konfiguration sichern:** ermöglicht das manuelle Sichern der gesamten App Konfiguration in deinem IOB Mobile Account
* **Backup wiederherstellen:** lädt wie *Backup prüfen* die verfügbaren Backups und zeigt deren Details an, klicke auf den Haken bei einem Backup um dieses wiederherzustellen
* **Passwort zurücksetzen und Logout:** Abmelden auf diesem Gerät; der Account und Store-Käufe bleiben erhalten
* **Account löschen:** entfernt den Account und zugehörige Cloud-Daten nach ausdrücklicher Bestätigung. Lokale Daten und Store-Käufe bleiben erhalten. Ein Store-Abo wird dadurch nicht gekündigt.

### Widgets und Widget Relay

**Homescreen-Widgets** benötigen einen gültigen PRO-Zugang. Mit einem auf dem Gerät gekauften oder wiederhergestellten PRO-Abo ist der direkte ioBroker-Zugriff auch ohne Login möglich.

**Widget Relay und der Cloud-Fallback** benötigen zusätzlich einen angemeldeten IOB-Mobile-Account. Dabei werden Widget-Werte im Account zwischengespeichert und anderen Geräten desselben Accounts für dieselbe ioBroker-Instanz bereitgestellt. Local PRO enthält weder Homescreen-Widgets noch Relay.

Details zur Einrichtung und Hintergrundaktualisierung findest du im Artikel [Widgets](./widgets).

## Hilfe und Fehlerberichte

Im Konfigurationsbereich findest du außerdem direkten Zugriff auf:

- die Hilfe
- den Issue Tracker für Bugs und Feature Requests

## Verwandte Themen

- [IOB Mobile Account](./account)
- [ioBroker-Konfiguration](./config)
- [IOB PRO](./iob-pro)
