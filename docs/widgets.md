# Widgets – Funktionsweise, Relay & wichtige Hinweise

Widgets zeigen ausgewählte ioBroker-Datenpunkte direkt auf dem Home-Screen an, ohne dass die App geöffnet werden muss.
Je nach Plattform unterscheiden sich Darstellung und Konfiguration leicht.

Seit der aktuellen Widget-Version gibt es zusätzlich ein **Widget Relay** mit **Cloud-Fallback**. Damit können Widgets auch dann aktuellere Werte erhalten, wenn das Gerät selbst **nicht im Heimnetzwerk** ist und den ioBroker **nicht direkt erreichen** kann.

Dieser Artikel beschreibt **Homescreen-Widgets außerhalb der App**. Dashboard-Kacheln, Kamera-Streams und andere lokale Dashboard-Inhalte sind davon unabhängig und können bereits mit Local PRO genutzt werden.

---

## Kurz erklärt

- Widgets werden **pro Gerät lokal** konfiguriert
- Die Widget-Auswahl gehört immer zur **aktuell ausgewählten Konfiguration** auf diesem Gerät
- Die Anzeige im Widget wird weiterhin **lokal in der App zusammengesetzt**
- Widgets benötigen einen **gültigen PRO-Zugang**; mit einem auf dem Gerät gekauften oder wiederhergestellten PRO-Abo ist der direkte ioBroker-Zugriff auch **ohne Login** möglich
- Für angemeldete Nutzer mit **gültigem PRO-Zugang** kann die App die benötigten Widget-Datenpunkte zusätzlich im IOB Account registrieren
- Ein Gerät im Heimnetzwerk kann als **Widget Relay** arbeiten und aktuelle Widget-Werte in den IOB Account hochladen
- Andere Geräte können diese Werte als **Fallback** verwenden, wenn der ioBroker unterwegs nicht erreichbar ist
- Entscheidend für Relay ist neben dem **gleichen User Account** auch die **gleiche ioBroker-Instanz**
- Homescreen-Widgets einschließlich Relay sind **nicht in FREE oder Local PRO enthalten**

Das Ziel ist nicht, das Widget vollständig aus der Cloud zu betreiben, sondern einen **privaten Zwischenspeicher pro User** bereitzustellen.

Damit die Zuordnung korrekt funktioniert, liest die App von jeder verbundenen ioBroker-Instanz eine **eindeutige Instanz-ID** aus.
Über diese ID kann die App sauber unterscheiden, zu **welcher ioBroker-Instanz** eine Widget-Konfiguration oder ein Relay-Wert gehört.
Dadurch ist sichergestellt, dass Relay-Werte nur dann genutzt werden, wenn sie nicht nur vom **gleichen User Account**, sondern auch von der **gleichen ioBroker-Instanz** stammen.

---

## Voraussetzungen für Widgets, Relay und Cloud-Fallback

Für Homescreen-Widgets benötigst du einen **gültigen PRO-Zugang**. Dieser kann aus einem Store-Abo oder einer gültigen Account-Berechtigung stammen, zum Beispiel einer bestehenden Testphase, Special PRO oder einer geteilten PRO-Lizenz.

**Direkter ioBroker-Zugriff:** Wenn dein PRO-Abo auf diesem Gerät gekauft oder wiederhergestellt wurde, funktionieren Widgets auch ohne IOB-Mobile-Login. Der ioBroker muss dafür vom Gerät aus erreichbar sein. Bei PRO-Zugängen über einen Account ist die entsprechende Anmeldung erforderlich.

**Widget Relay und Cloud-Fallback:** Zusätzlich zum gültigen PRO-Zugang ist ein **Login auf beiden beteiligten Geräten mit demselben IOB-Mobile-Account** erforderlich. Nur dann können Werte im Account zwischengespeichert und von anderen Geräten abgerufen werden.

Für Relay müssen außerdem folgende Voraussetzungen erfüllt sein:

- auf den beteiligten Geräten besteht ein **gültiger PRO-Zugang**
- das Relay-Gerät kann den ioBroker **im lokalen Netzwerk** erreichen
- auf mindestens einem Gerät sind **Widgets konfiguriert**
- die Widget-Datenpunkte und das Relay gehören zur **gleichen ioBroker-Instanz**

**Local PRO enthält keine Homescreen-Widgets**, auch dann nicht, wenn du früher einen Account oder Widgets eingerichtet hattest. Das gilt ebenfalls für Relay und Cloud-Fallback.

---

## Was genau macht das Widget Relay?

Das Widget Relay ist für Geräte gedacht, die zuhause dauerhaft oder regelmäßig laufen, zum Beispiel:

- ein Smarthome-Tablet an der Wand
- ein iPad auf einer Docking-Station
- ein Android-Tablet im Wohnzimmer

Wenn auf so einem Gerät **Widget Relay** aktiviert ist, arbeitet es für die **aktuell ausgewählte Konfiguration** dieses Geräts wie folgt:

1. Die App meldet an den IOB Account, welche Datenpunkte von Widgets deiner Geräte für diese Konfiguration benötigt werden.
2. Das Relay-Gerät lädt diese Liste regelmäßig.
3. Das Relay-Gerät liest die aktuellen Werte direkt vom ioBroker.
4. Diese Werte werden in deinem IOB Account als letzter bekannter Stand gespeichert.

Dadurch steht für dieselbe Konfiguration ein aktueller Wertestand bereit, den andere Geräte nutzen können.

Wichtig für das Verständnis:

- Relay funktioniert nicht deshalb, weil auf beiden Geräten „dasselbe Dashboard“ aktiv ist
- entscheidend ist, dass beide Geräte mit **demselben IOB Mobile Account** angemeldet sind
- zusätzlich müssen die Widget-Datenpunkte auf beiden Geräten derselben **ioBroker-Instanz** zugeordnet sein

Das bedeutet:

- auf dem Relay-Gerät kann ein ganz anderes Dashboard geöffnet oder konfiguriert sein als auf dem Smartphone
- die Dashboards müssen nicht identisch sein
- die Relay-Werte funktionieren trotzdem, solange die benötigten Widget-Datenpunkte zur **gleichen ioBroker-Instanz** gehören

Wichtig:

- Ein Relay arbeitet **nicht global für alle lokalen Konfigurationen**, sondern nur für die **derzeit ausgewählte Konfiguration** auf diesem Gerät.
- Mehrere Relay-Geräte dürfen parallel aktiv sein.
- Es gibt **keine Ablaufzeit (TTL)** für relaye-te Werte. Der letzte bekannte Relay-Wert bleibt als Fallback verwendbar.

---

## Was passiert unterwegs außerhalb des Heimnetzwerks?

Wenn ein Widget aktualisiert werden soll, versucht die App zuerst immer den **direkten Zugriff auf den ioBroker**.

### Fall 1: ioBroker ist erreichbar

Dann gilt wie bisher:

- der Wert wird direkt vom ioBroker geladen
- dieser direkte Wert hat immer Vorrang
- das Widget zeigt den lokal frisch geladenen Stand

### Fall 2: ioBroker ist nicht erreichbar

Dann prüft die App, ob ein Cloud-Fallback möglich ist:

- Login vorhanden
- gültiger PRO-Zugang
- für diese Konfiguration wurden bereits Relay-Werte in den IOB Account geschrieben

Wenn dort ein neuerer Wert vorhanden ist als lokal gespeichert, wird dieser übernommen und im Widget angezeigt.

Das bedeutet:

- dein Smartphone kann unterwegs ein aktuelleres Widget anzeigen
- obwohl dieses Gerät den ioBroker gerade nicht direkt erreichen kann
- vorausgesetzt, zuhause läuft ein Relay-Gerät, das die Werte regelmäßig aktualisiert

Auch hier gilt:

- das Relay-Gerät muss nicht dasselbe Dashboard nutzen wie das Widget-Gerät
- entscheidend ist nur, dass beide Geräte derselben **ioBroker-Instanz** zugeordnet sind

---

## So aktivierst du Widget Relay

### Schritt 1: Widgets wie gewohnt konfigurieren

Widgets sind ein **PRO-Feature**. Zum Konfigurieren benötigst du einen gültigen PRO-Zugang. Für direkte Widget-Abfragen mit einem Store-PRO-Abo ist kein Login nötig. Für die weiteren Relay-Schritte meldest du beide Geräte mit demselben IOB-Mobile-Account an.

Öffne in der App:

**Dashboard → Widgets**

Dort wählst du die Datenpunkte aus, die im Widget angezeigt werden sollen.

Wichtig:

- die Widget-Konfiguration bleibt **lokal auf dem jeweiligen Gerät**
- jedes Gerät kann seine **eigene Widget-Auswahl** haben
- die Auswahl gilt immer für die **aktuell ausgewählte Konfiguration** dieses Geräts

### Schritt 2: Auf dem Relay-Gerät mit deinem Account anmelden

Das Gerät, das als Relay dienen soll, muss:

- mit **demselben IOB Mobile Account** angemeldet sein
- einen **gültigen PRO-Zugang** haben
- den ioBroker im Heimnetzwerk erreichen können
- dieselbe **ioBroker-Instanz** nutzen wie das Gerät, dessen Widget später die Relay-Werte verwenden soll

### Schritt 3: Widget Relay einschalten

Öffne auf dem gewünschten Relay-Gerät:

**Dashboard → Einstellungen**

Dort findest du den Bereich:

**Widget Relay**

Aktiviere dort die Option:

**„Widget Relay“**

Bedeutung dieser Option:

- dieses Gerät aktualisiert Widget-Werte für andere Geräte in deinem IOB Account

### Schritt 4: App geöffnet lassen

Damit das Relay möglichst zuverlässig arbeitet:

- die App nicht komplett per Multitasking „wegwischen“
- das Gerät möglichst regelmäßig mit aktiver App verwenden oder stationär laufen lassen
- idealerweise ein Gerät verwenden, das zuhause häufig aktiv ist

Zusätzlich zur normalen Hintergrund-Aktualisierung läuft bei aktivem Relay auch ein **Foreground-Timer alle 5 Minuten**, solange die App im Vordergrund geöffnet ist.

---

## Wann werden Relay-Werte aktualisiert?

Bei aktiviertem Widget Relay gibt es zwei typische Wege:

### Im Hintergrund

Ähnlich wie bei den normalen Widget-Updates kann die App über Hintergrund-Tasks aktiv werden.

Dabei gilt:

- die tatsächliche Häufigkeit wird weiterhin vom Betriebssystem beeinflusst
- iOS und Android können Hintergrundläufe verzögern oder auslassen

### Im Vordergrund

Wenn die App geöffnet ist und Widget Relay aktiviert ist:

- läuft zusätzlich ein Timer
- dieser stößt alle **5 Minuten** eine Relay-Aktualisierung an

Das ist besonders für stationäre Geräte sinnvoll, damit unterwegs möglichst aktuelle Werte zur Verfügung stehen.

---

## Registrierung der Widget-Datenpunkte

Sobald du Widget-Einstellungen änderst, berechnet die App neu, welche Datenpunkte für Widgets auf diesem Gerät benötigt werden.

Wenn du angemeldet bist und einen gültigen PRO-Zugang hast, wird diese Information im IOB Account hinterlegt. Ohne Login bleiben Widgets mit direktem ioBroker-Zugriff bei gültigem Store-PRO-Abo lokal nutzbar; eine Account-Registrierung der Datenpunkte oder ein Cloud-Fallback findet dann nicht statt.

Außerdem gibt es eine automatische Nachregistrierung:

- beim App-Start mit angemeldetem Account und gültigem PRO-Zugang
- beim Wiederaufnehmen der App unter denselben Voraussetzungen

Das ist wichtig für bestehende Installationen:

- wenn du bereits Widgets eingerichtet hattest und dann auf eine Version mit Relay aktualisierst,
- werden diese vorhandenen Widget-Konfigurationen nachträglich registriert,
- sobald die App wieder gestartet wird und die Konfiguration sauber geladen werden kann.

Falls dafür die interne ioBroker-Instanz-ID noch nicht bekannt ist, wird sie bei erreichbarem ioBroker automatisch nachgeladen. War der ioBroker beim Start nicht erreichbar, kann die Registrierung nach erfolgreicher Wiederverbindung nachgeholt werden.

---

## Abmelden, PRO-Ende und Wechsel zu Local PRO

- **Abmelden mit weiterhin gültigem Store-PRO-Abo:** Widgets können den ioBroker weiterhin direkt abfragen. Die Account-Registrierung, Widget Relay und Cloud-Fallback stehen ohne Login nicht zur Verfügung.
- **Abmelden bei rein accountbasiertem PRO:** Ohne einen anderen gültigen PRO-Zugang sind auch Homescreen-Widgets gesperrt.
- **Abo gekündigt:** Bis zum tatsächlichen Ablauf bleibt PRO gültig. Erst wenn kein gültiger PRO-Zugang mehr besteht, werden Widgets gesperrt.
- **Local PRO oder FREE:** Ein vorhandenes Widget zeigt einen Hinweis, dass PRO erforderlich ist. Gespeicherte Messwerte werden bei fehlendem PRO-Zugang nicht weiter als aktive Widget-Anzeige dargestellt; direkte und Relay-Aktualisierungen werden nicht ausgeführt.
- **PRO wieder aktiv:** Nach Bestätigung des Zugangs können Widgets wieder Werte anzeigen. Öffne die App und prüfe die Widget-Auswahl sowie für Relay zusätzlich die Anmeldung.

Der zusätzliche Kauf von Local PRO beendet weder dein Abo noch einen laufenden PRO-Zugang. Solange PRO gültig ist, bleiben seine Widget-Funktionen verfügbar.

---

## iOS Widgets

### Verfügbare Widget-Größen

Unter iOS gibt es **drei feste Widget-Größen**:

| Widget-Größe | Anzahl Datenpunkte |
|--------------|--------------------|
| Klein        | 1                  |
| Mittel       | 1–4                |
| Groß         | 1–8                |

Für **jede Größe** kann eine eigene Auswahl an Datenpunkten hinterlegt werden.

### Anzeige-Logik

- das **kleine Widget** zeigt genau **einen** Datenpunkt
- das **mittlere Widget** zeigt bis zu **vier** Datenpunkte
- das **große Widget** zeigt bis zu **acht** Datenpunkte
- sind weniger Datenpunkte konfiguriert als Platz vorhanden ist, werden nur diese angezeigt

Aktuell gibt es unter iOS weiterhin **genau ein Widget pro Größe**.

---

## Android Widgets

### Flexible Widget-Größe

Unter Android gibt es **ein einzelnes Widget**, dessen Größe frei verändert werden kann.

- es können **1–9 Datenpunkte** konfiguriert werden
- das Widget passt sich dynamisch an die verfügbare Fläche an

### Anzeige-Logik

Die **Reihenfolge der Datenpunkte** ist unter Android besonders wichtig:

- ist das Widget klein, wird **nur der erste Datenpunkt** angezeigt
- wird es größer, erscheinen die **ersten 2, 3, 4, ... Datenpunkte**
- maximal werden **9 Datenpunkte** dargestellt

Tipp:

- ordne die Datenpunkte in der Reihenfolge, in der sie dir am wichtigsten sind

---

## Aktualisierung der Widgets

### Grundsätzlich

Widgets werden nicht permanent aktualisiert.
Die tatsächliche Update-Häufigkeit hängt stark vom Betriebssystem ab und kann nicht garantiert werden.

### Wichtiger Hinweis

Die App sollte nicht komplett beendet werden, also nicht im Multitasking „weggewischt“ werden.
Andernfalls können Hintergrund-Tasks für Widget- und Relay-Aktualisierungen ausbleiben.

### iOS

- iOS entscheidet selbst, wann Widgets und Hintergrund-Tasks laufen
- Aktualisierungen können verzögert oder ausgelassen werden
- vor allem zu Beginn kann es dauern, bis iOS die Aktualisierung regelmäßig einplant
- Verzögerungen bei der Hintergrundaktualisierung sind eine **Systemeinschränkung von iOS** und kein Fehler der App
- auf dem iPhone kann ein aktivierter **Datensparmodus** (Low Data Mode) bei Mobilfunk Hintergrundaktualisierungen verhindern oder stark einschränken
- wenn Widgets unterwegs über Mobilfunk nicht aktualisieren, prüfe daher in den Einstellungen der verwendeten SIM/eSIM, ob der **Datensparmodus deaktiviert** ist

Es kann daher vorkommen, dass sich Widgets (vor allem zu Beginn) längere Zeit nicht sichtbar aktualisieren, obwohl die App korrekt arbeitet.

### Android

- Android erlaubt häufigere Aktualisierungen
- trotzdem können Energiesparmodi oder Hersteller-Anpassungen Updates verzögern

---

## Was tun, wenn der Cloud-Fallback nicht greift?

Prüfe in dieser Reihenfolge:

1. Ist auf dem Widget-Gerät ein **Login** vorhanden?
2. Besteht auf den beteiligten Geräten ein **gültiger PRO-Zugang**?
3. Ist auf einem Gerät im Heimnetz ein **Widget Relay** aktiviert und dort derselbe IOB-Mobile-Account angemeldet?
4. Läuft dieses Relay-Gerät regelmäßig mit geöffneter App oder bekommt es Hintergrundläufe?
5. Sind auf dem Widget-Gerät die gewünschten Datenpunkte in **Dashboard → Widgets** wirklich konfiguriert?
6. Wurde die App nach Änderungen an Widgets oder Login einmal neu geöffnet?
7. Ist auf dem iPhone bei Mobilfunk der **Datensparmodus** deaktiviert?
8. Prüfe bei Bedarf die **Widget Debug Logs**, um zu sehen, ob Hintergrundaktualisierungen zuletzt erfolgreich gelaufen sind.

Wichtig:

- Ohne erfolgreich geschriebenen Relay-Wert gibt es keinen Cloud-Fallback.
- Der direkte ioBroker-Zugriff hat immer Vorrang.
- Solange der PRO-Zugang gültig ist, können bereits geladene Widget-Daten sichtbar bleiben, wenn gerade kein neues Update möglich ist. Ein gespeicherter Wert ist nicht automatisch ein aktueller Messwert.
- Ohne gültigen PRO-Zugang wird stattdessen der PRO-Hinweis angezeigt. Ein Local-PRO-Kauf ersetzt die Widget-Berechtigung nicht.

---

## Zusammenfassung

- Widgets zeigen ausgewählte ioBroker-Datenpunkte direkt auf dem Home-Screen
- Die Konfiguration erfolgt in der App unter **Dashboard → Widgets**
- iOS nutzt feste Größen, Android ein flexibles Layout
- Die Reihenfolge der Datenpunkte ist besonders unter Android wichtig
- Widgets mit direktem ioBroker-Zugriff funktionieren mit Store-PRO-Abo auch ohne IOB-Mobile-Login
- Für Relay werden die Widget-Datenpunkte bei gültigem PRO-Zugang und bestehender Anmeldung im IOB Account registriert
- Ein Gerät zuhause kann mit gültigem PRO-Zugang und demselben angemeldeten Account als **Widget Relay** arbeiten
- Relay-Werte werden genutzt, wenn der ioBroker auf dem Widget-Gerät **nicht direkt erreichbar** ist
- Die Aktivierung erfolgt auf dem Relay-Gerät unter **Dashboard → Einstellungen → Widget Relay**
- Für möglichst aktuelle Werte ist ein stationäres Gerät mit regelmäßig geöffneter App ideal
- Die Aktualisierung im Hintergrund wird vom Betriebssystem gesteuert und ist nicht erzwingbar
- FREE und Local PRO enthalten keine Homescreen-Widgets

Widgets sind für **schnelle Statusübersichten** gedacht, nicht als Ersatz für das vollständige Dashboard, können mit Widget Relay aber nun auch **außerhalb des Heimnetzwerks** deutlich sinnvoller genutzt werden.

---

## Support

Wenn Widgets oder Relay nicht wie erwartet funktionieren, prüfe bitte zuerst die **Widget Debug Logs** in der App.

Du findest sie hier:

**Dashboard → Widgets → Log-Icon rechts oben**

Dort ist nachvollziehbar, ob und wann Hintergrundaktualisierungen gelaufen sind und ob dabei direkte Updates oder Relay-Updates verwendet wurden.

Wenn du einen Fehler melden möchtest, erstelle bitte ein **Issue auf GitHub** und gib unbedingt einen **Screenshot der Widget Debug Logs** mit dazu.

Zusätzlich sollte dein Issue das Setup möglichst genau beschreiben, zum Beispiel:

- welches Gerät als **Relay-Gerät** verwendet wird
- welches Gerät die Widgets **unterwegs** anzeigt
- ob das Relay-Gerät die App durchgehend geöffnet hat (zB. stationär genutztes Smarthome Tablet)
- ob das Widget-Gerät über **Mobilfunk** oder **WLAN** online war
- ob auf dem iPhone der **Datensparmodus** deaktiviert ist
- ob beide Geräte mit dem **gleichen IOB Mobile Account** angemeldet sind
- ob beide Geräte derselben **ioBroker-Instanz** zugeordnet sind
- ob ein **gültiger PRO-Zugang** angezeigt wird und ob du direkte Widget-Abfragen oder Relay/Cloud-Fallback verwendest

Je genauer diese Angaben sind, desto besser lässt sich nachvollziehen, warum ein Widget oder Relay-Update nicht wie erwartet funktioniert hat.
