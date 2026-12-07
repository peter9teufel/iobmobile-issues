## FREE, Local PRO und IOB Mobile PRO

Ab Version 2.0.0 kannst du zwischen der kostenlosen Nutzung, **Local PRO als Einmalkauf** und dem bestehenden **IOB-Mobile-PRO-Abo** wählen. Die Übersicht **PRO & Käufe** zeigt dein aktuelles Paket, die verfügbaren Store-Preise und die Möglichkeiten zum Kaufen und Wiederherstellen.

### Die Pakete im Vergleich

| Funktion | FREE | Local PRO | PRO-Abo |
| --- | --- | --- | --- |
| Dashboard-Konfigurationen | 1 | Unbegrenzt | Unbegrenzt |
| Seiten | Bis zu 3 Hauptseiten, keine Unterseiten | Unbegrenzt, einschließlich Unterseiten | Unbegrenzt, einschließlich Unterseiten |
| Datenpunkte | Bis zu 20 | Unbegrenzt | Unbegrenzt |
| Alle Datenpunkt-Typen, einschließlich Kamera, Mediensteuerung und aWATTar | Eingeschränkt | Ja | Ja |
| Sichern in ioBroker und MQTT-Backup/Restore | Nein | Ja | Ja |
| Import aus dem Standarddatenpunkt in ioBroker | Ja, innerhalb der FREE-Grenzen nutzbar | Ja | Ja |
| Gerätestatus per MQTT | Nein | Ja | Ja |
| Homescreen-Widgets mit direktem ioBroker-Zugriff | Nein | Nein | Ja, auch ohne IOB-Mobile-Login |
| Widget Relay mit Cloud-Fallback | Nein | Nein | Ja, mit IOB-Mobile-Login |
| IOB-Cloud-Backup und Restore der gesamten App-Konfiguration | Nein | Nein | Ja, mit IOB-Mobile-Login |
| Accountbasierte plattformübergreifende PRO-Nutzung | Nein | Nein | Ja, mit verifiziertem IOB-Mobile-Account |
| Bezahlung | Kostenlos | Einmalig | Monatlich, automatisch verlängernd |

Die Beschreibung von Local PRO und PRO bezieht sich auf den jeweiligen Funktionsumfang der aktuellen App-Version. Dashboard-Kacheln innerhalb der App sind von den Homescreen-Widgets außerhalb der App zu unterscheiden.

### Local PRO: lokale Premium-Funktionen ohne Abo

Local PRO enthält beliebig viele Konfigurationen, Seiten und Datenpunkte sowie alle lokalen Datenpunkt-Typen, einschließlich Kamera-Streams, Mediensteuerung für Alexa und Sonos sowie aWATTar.

Auch Backup und Restore eines Dashboards direkt in deiner ioBroker-Instanz sind enthalten:

- einzelne Sicherung im manuell angelegten String-Datenpunkt **0_userdata.0.iobmobile.configurations**
- mehrere Sicherungen und automatische Backups über MQTT

Der bisherige Import aus dem Standarddatenpunkt **0_userdata.0.iobmobile.configurations** bleibt auch in FREE verfügbar. Die FREE-Grenzen werden durch einen Import nicht aufgehoben.

Für Local PRO benötigst du **keinen IOB-Mobile-Account**. Homescreen-Widgets, Widget Relay, IOB-Cloud-Backups und Account-Sharing sind nicht enthalten.

### PRO-Abo: lokale Funktionen, Widgets und optionale Cloud-Funktionen

Das monatliche PRO-Abo enthält **alle Funktionen von Local PRO** und zusätzlich Homescreen-Widgets. Der direkte ioBroker-Zugriff der Widgets funktioniert auch ohne IOB-Mobile-Login.

Mit einem optionalen IOB-Mobile-Account kommen hinzu:

- Widget Relay: Werte werden im Account zwischengespeichert und stehen anderen angemeldeten Geräten als Cloud-Fallback zur Verfügung
- Backup und Restore der gesamten App-Konfiguration in der IOB-Cloud
- accountbasierte plattformübergreifende PRO-Nutzung auf bis zu 5 Geräten, auch auf der jeweils anderen Plattform

Details zu Login und Verifikation findest du unter [IOB Mobile Account](./account), die Einrichtung des Relays unter [Widgets](./widgets).

### Kaufen und Käufe wiederherstellen

Öffne **PRO & Käufe** auf der Startseite oder in den Dashboard-Einstellungen. FREE, Local PRO und PRO erscheinen als getrennte Pakete; das wirksame Paket ist mit **AKTIV** gekennzeichnet. Maßgeblich sind die dort und im Kaufdialog des Stores angezeigten Preise und Bedingungen.

Local PRO ist ein wiederherstellbarer Einmalkauf:

- Gerätewechsel oder weitere Geräte sind mit **demselben Store-Konto auf derselben Plattform** über die Kaufwiederherstellung möglich.
- Zwischen iOS und Android wird Local PRO nicht übertragen. Für die andere Plattform ist ein eigener Kauf erforderlich.
- Verschiedene Store-Konten benötigen eigene Käufe. IOB-Mobile-Accounts teilen Local PRO nicht; Family Sharing ist nicht enthalten.
- Nutze nach einer Neuinstallation oder einem Gerätewechsel die Funktion zum Wiederherstellen der Käufe unter **PRO & Käufe**.

Die Kaufwiederherstellung stellt deine **Lizenz** wieder her, nicht deine Dashboard-Daten. Für die Daten benötigst du eine entsprechende Sicherung. Ein IOB-Mobile-Login ersetzt die Kaufwiederherstellung von Local PRO nicht.

Das PRO-Abo kannst du ebenfalls ohne IOB-Mobile-Account kaufen oder wiederherstellen. Nach Bestätigung des Abos wird die optionale Account-Registrierung angeboten. Ein bereits vorhandener Account mit PRO-Berechtigung kann gezielt angemeldet werden, ohne erneut zu kaufen.

### Du hast bereits PRO?

Dann sind die lokalen Funktionen bereits enthalten. Ein zusätzlicher Local-PRO-Kauf schaltet während deines gültigen PRO-Zugangs **keine weiteren Funktionen** frei. Die App weist vor einem solchen Kauf darauf hin.

Du kannst beide Käufe besitzen. PRO hat solange Vorrang, wie der Zugang gültig ist. Danach bleibt ein vorhandener Local-PRO-Kauf für die lokalen Premium-Funktionen nutzbar. Der Einmalkauf wird nicht auf Abogebühren angerechnet und **kündigt kein Abo**.

Bereits gewährte **Testphasen** behalten bis zu ihrem ursprünglichen Ablauf den vollen PRO-Umfang. Die neue Version bewirbt keine neuen kostenlosen Testphasen. **Special PRO** ist eine direkt beim Account hinterlegte PRO-Freischaltung mit vollem PRO-Umfang, kein gekauftes Store-Abo. In der Kaufübersicht steht der AKTIV-Hinweis beim PRO-Paket mit einer entsprechenden Erklärung.

### Was passiert beim Wechsel oder nach einer Kündigung?

Eine Kündigung beendet zunächst die automatische Verlängerung. Der bezahlte PRO-Zugang bleibt bis zum angezeigten Ablauf gültig. Besteht danach kein anderer PRO-Zugang, gilt ein vorhandener Local-PRO-Kauf; ohne diesen gelten die FREE-Grenzen.

Beim tatsächlichen Wechsel zu Local PRO wird ein vorhandener IOB-Mobile-Account **nur auf diesem Gerät abgemeldet**, nicht gelöscht. Account-Einträge und Login werden ausgeblendet. Lokale Daten bleiben erhalten; Einträge oder Funktionen außerhalb des jeweiligen Pakets können gesperrt oder ausgeblendet werden. Vorhandene ioBroker-Sicherungen bleiben ebenfalls erhalten. Mit einem später erneut aktiven PRO-Abo können die Account-Funktionen wieder genutzt werden.

Widgets benötigen weiterhin PRO. Local PRO ermöglicht nach dem Ende des PRO-Zugangs weder neue Widget-Werte noch Relay-Aktualisierungen. Ein bestehendes Homescreen-Widget zeigt stattdessen einen PRO-Hinweis.

Ein Abo wird im jeweiligen Store verwaltet und gekündigt. Abmelden, Account-Löschen oder der Kauf von Local PRO ersetzen diese Kündigung nicht.

### Gibt es eine Lifetime-Lizenz?

**Ja: Local PRO ist der Einmalkauf für die lokalen Premium-Funktionen.** Für Widgets und die zusätzlichen Account-/Cloud-Funktionen bleibt PRO erforderlich. Eine Einmallizenz für den gesamten PRO-Umfang einschließlich Cloud-Funktionen wird nicht angeboten.

## Fehler, Bugs und Wünsche für Erweiterungen

Wenn du Fehler in der App findest, eine Idee für eine Erweiterung der App hast oder ein spezielles Gerät hast, welches noch nicht optimal unterstützt wird (zB. eine andere Art von Rollladen Aktor), dann öffne gern ein neues Issue in unserem Issuetracker. Wir finden natürlich nicht alle Fehler selbst und so mancher Nutzer kommt auf Ideen die wir selbst noch nicht hatten. So haben wir eure Ideen, Wünsche und Bugreports an einem Punkt gesammelt und können uns bestmöglich darum kümmern. Für Wünsche zu Erweiterungen und neuen Geräten geben wir hier IOB PRO Abonnenten höhere Priorität, da diese die Entwicklung aktiv unterstützen. Bei Fehlern gilt dies natürlich nicht.

## Skripte

Es macht nicht immer Sinn jeden Adapter oder Gerätetyp direkt zu unterstützen, oft lassen sich die gewünschten Daten problemlos mit einem Skript in Userdata Datenpunkten ioBroker aufbereiten, damit
diese dann in der App eingebunden und angezeigt werden können. Wenn du für einen Adapter ein solches Skript geschrieben hast, lass es uns gerne zukommen. Hier im Issue Repo gibt es einen Ordner
"scripts", in diesem sollen, nach Adaptern sortiert, Skripte gesammelt werden. So finden andere IOB Mobile Nutzer schneller ans Ziel. Die Skripte werden gegebenenfalls noch etwas angepasst, damit
diese möglichst einheitlich sind und sich über ein paar Variablen am Beginn des Skriptes konfigurieren lassen.

Ein erstes Beispiel dafür gibt es bereits für den Trashschedule Adapter.

## Warum ist IOB Mobile nicht Open Source?

IOB Mobile wird als Closed-Source-App entwickelt. Store-Veröffentlichung, Weiterentwicklung und der Betrieb der Account-/Cloud-Funktionen verursachen laufende Kosten. Local PRO und das PRO-Abo unterstützen diese Arbeit; du kannst das für deine Nutzung passende Paket wählen.

### Verwandte Themen

- [IOB Mobile Account](./account)
- [Einstellungen](./settings)
- [Widgets](./widgets)

