# **PowerAmp Modul**

<!-- DOC HelpContext="Dokumentation" -->

<!-- DOCCONTENT
Eine vollständige Applikationsbeschreibung ist unter folgendem Link verfügbar: [folgt]
DOCCONTENT -->

Dieses Modul stellt eine Anbindung an die DIY-Produkte (Up2Stream) von Arylic bereit.  
Dazu wird die UART-Schnittstelle verwendet.

Es ermöglicht die Steuerung von Lautstärke, Quelle, Wiedergabe und weiteren Funktionen direkt über Gruppenadressen.  
Zusätzlich werden Statusinformationen, Metadaten sowie der Alive-Status zurückgemeldet.

## ⚙️ Hauptfunktionen

- Lautstärke Setzen und Rückmelden  
- Quelle wählen (NET, BT, USB, LINE-IN, OPT, COAX …)  
- Play, Pause, Stop, Next, Previous  
- Anzeige von Song-Metadaten (Titel, Künstler, Album, Vendor)  
- Alive-/Watchdog-System zur Überwachung der Kommunikation  
- Lock-, Day/Night, einfache Szenensteuerung  


## 🔄 Kommunikation (UART)
- Zur Vollständigkeit – nicht relevant für reine KNX-Nutzer
- Befehle gemäß [Arylic UART API](https://developer.arylic.com/uartapi/#uart-api)  
- Nachrichtenstruktur:  
  - Format: `CMD[:WERT];`  
  - Beispiele: `VOL:35;`, `SRC:NET;`, `STA;`  
- Empfangsverarbeitung zeichenweise, Abschluss mit `;`  
- Timeout- und Buffer-Schutz integriert  


## 🔧 Parameter (ETS)

| Parameter | Beschreibung | Einheit / Typ |
|----------|--------------|---------------|
| **ChActive** | Kanal in der Kanalauswahl deaktivieren oder aktivieren | Deaktiviert / Aktiviert |
| **ChSuspended** | Kanal auf dem Kanal-Tab suspendieren | Aus / Ein |
| **VolumeStepValue** | Schrittweite der Lautstärkeänderung | Zahl |
| **LimitMaxVolume** | Maximal erlaubte Lautstärke | Zahl (0–100) |
| **VolumeDay / VolumeNight** | Standardlautstärken für Tag/Nacht | Zahl |
| **Lautstärke beim Start** | Einschaltlautstärke senden oder die vom Verstärker gemerkte Lautstärke beibehalten | Einschaltlautstärke setzen / Letzte Lautstärke beibehalten |
| **Lock** | Bedienung sperren (Bedienbefehle per KO werden ignoriert, siehe „Zentrale Sperre“) | Bool |
| **DayNight** | Aktiviert Tag-/Nachtmodus | Bool |
| **AliveTimeInterval** | Alive-Meldungsintervall | Sekunden |
| **AliveCheckBox** | Alive-Status auf den Bus senden | Bool |
| **Mit Preset oder Szene starten** | Aktiviert Preset- oder Szenenstart nach Erkennung des Alive-Status | Ja / Nein |

Nach erkannter Alive-Verbindung wird das konfigurierte Start-Preset/Szene mit kurzer Verzögerung gestartet, frühestens nach der Lautstärke beim Start (ca. 1 s nach Alive).
Wird dabei ein Preset gestartet (direkt oder über die Start-Szene), wartet das Modul zusätzlich, bis der Verstärker eine Internetverbindung meldet, und danach noch ca. 3 s. Hintergrund: Ein Preset mit Internetinhalt (z.B. Internetradio) würde ohne Verbindung vom Verstärker ignoriert. Meldet der Verstärker nach 90 s noch kein Internet, wird das Preset trotzdem gesendet.
Ist zusätzlich AutoPlay aktiv, wartet AutoPlay auf das Start-Preset; wurde ein Preset gesendet, entfällt AutoPlay für diesen Start.

| **Starten mit** | Wählt bei aktivierten Szenen Preset oder Szene aus | Preset / Szene |
| **Preset beim Start** | Nummer des zu startenden Presets | Preset 1–8 |
| **Szene beim Start** | Szene, die beim Start angewendet wird (nur bei aktivierten Szenen und Auswahl „Szene“) | Auswahl |


## 🧩 Kommunikationsobjekte (KO)

| KO | Richtung | DPT | Beschreibung |
|----|----------|-----|--------------|
| **Volume Value** | IN | DPT_Scaling | Lautstärke setzen (0–100 %) |
| **Volume Status** | OUT | DPT_Scaling | Aktuelle Lautstärke |
| **Mute On/Off** | IN | DPT_Switch | Mute aktivieren/deaktivieren |
| **Mute Status** | OUT | DPT_Switch | Mute-Zustand |
| **Source** | IN | DPT_Value_1_Ucount | Quelle wählen |
| **Source Status** | OUT | DPT_String_8859_1 | Aktuelle Quelle (z. B. „NET“) |
| **Play / Pause / Stop / Next / Prev** | IN | DPT_Switch | Wiedergabesteuerung |
| **Song Title / Artist / Album / Vendor** | OUT | DPT_String_8859_1 | Metadaten |
| **Elapsed Time** | OUT | DPT_String_8859_1 | Aktuelle Abspielzeit |
| **Alive Status** | OUT | DPT_Switch | Gerät erreichbar (true/false) |
| **Lock** | IN/OUT | DPT_Switch | Bedienung sperren/freigeben |
| **Day/Night** | IN | DPT_Switch | Lautstärkeumschaltung Tag/Nacht |

## 🧠 Alive-System

Das Alive-System überwacht die Verbindung zwischen dem KNX-Modul und dem Arylic-Verstärker.  
Wird innerhalb des definierten Zeitraums (`alive_timeout`) keine Antwort empfangen,  
wird der **Alive-Status = FALSE** auf den Bus gesendet.

| Zustand | Beschreibung |
|--------|--------------|
| 🟢 **Alive** | Kommunikation aktiv, Daten werden empfangen |
| 🔴 **Dead** | Keine Antwort, Verbindung unterbrochen oder keine Spannungsversorgung |


## 📋 Hinweise

- Getestet mit Up2Stream Amp Stereo / Mono  

## **PowerAmp**

Mit diesem Modul können PowerAmp-Kanäle parametrisiert werden.

### **Kanaldefinition**

<!-- DOC -->
#### **Beschreibung des Kanals**

Der hier angegebene Name wird an verschiedenen Stellen verwendet, um diesen Kanal eindeutig zu identifizieren. z.B. Küche, Bad, etc.

<!-- DOC -->
#### **Kanalaktivität**

Die Aktivierung erfolgt im Tab **Kanalauswahl**. Die Beschreibung bleibt dort auch bei deaktiviertem Kanal sichtbar und bearbeitbar.

##### **Deaktiviert**

Der Kanal ist ausgeschaltet und sein Kanal-Tab wird nicht angezeigt.

##### **Aktiviert**

Der Kanal-Tab wird angezeigt und kann vollständig parametriert werden.

##### **Suspendiert**

Die Suspendierung wird separat im Kanal-Tab geschaltet. Ein suspendierter Kanal bleibt sichtbar und parametrierbar, sendet und empfängt jedoch keine Telegramme. Dies eignet sich zur Fehlersuche, ohne die Konfiguration zu verlieren.


<!-- DOC HelpContext="Lautstaerke-beim-Start" -->
#### **Lautstärke beim Start**

Legt fest, was mit der Lautstärke passiert, sobald der Verstärker erreichbar ist: nach einem Neustart des Moduls und wenn der Verstärker nach einem Ausfall wieder antwortet.

##### **Einschaltlautstärke setzen**

Das Modul sendet ca. 1 s nach der Alive-Erkennung die Einschaltlautstärke, bei aktivierter Tag-/Nacht-Funktion die Lautstärke für Tag bzw. Nacht. Läuft bereits eine Wiedergabe oder ist der Kanal gesperrt, wird nichts gesendet.

##### **Letzte Lautstärke beibehalten**

Das Modul ändert die Lautstärke beim Start nicht. Es gilt die Lautstärke, die sich der Verstärker selbst gemerkt hat. Ohne Tag-/Nacht-Funktion wird deshalb keine Einschaltlautstärke angezeigt.
Bei aktivierter Tag-/Nacht-Funktion wird die Tag- bzw. Nachtlautstärke weiterhin gesendet, wenn das Objekt "Tag / Nacht" nach dem Start ein Telegramm empfängt.

Telegramme auf "Tag / Nacht", die vor dem Start eintreffen (z.B. Antworten auf "Lesen bei Init"), legen nur fest, ob Tag oder Nacht gilt.
Eine Start-Szene mit eigener Lautstärke wird danach ausgeführt und überschreibt die Lautstärke in beiden Fällen.

<!-- DOC HelpContext="Lautstaerke" -->
<!-- DOCCONTENT
Hier wird die Einschaltlautstärke festgelegt. Sie wird beim Start gesendet, wenn "Lautstärke beim Start" auf "Einschaltlautstärke setzen" steht.  
Bei aktivierter Tag-/Nacht-Funktion können unterschiedliche Lautstärken definiert werden.
DOCCONTENT -->
#### **Lautstärke**
Hier wird die Einschaltlautstärke festgelegt. Sie wird beim Start gesendet, wenn "Lautstärke beim Start" auf "Einschaltlautstärke setzen" steht.  
Bei aktivierter Tag-/Nacht-Funktion können unterschiedliche Lautstärken definiert werden.

<!-- DOC HelpContext="Lautstaerke-Tag" -->
<!-- DOCCONTENT
Lautstärke für den Tag. Sie wird beim Umschalten auf Tag gesendet und, wenn "Lautstärke beim Start" auf "Einschaltlautstärke setzen" steht, auch beim Start, solange Tag gilt.  
DOCCONTENT -->

<!-- DOC HelpContext="Lautstaerke-Nacht" -->
<!-- DOCCONTENT
Lautstärke für die Nacht. Sie wird beim Umschalten auf Nacht gesendet und, wenn "Lautstärke beim Start" auf "Einschaltlautstärke setzen" steht, auch beim Start, solange Nacht gilt.  
DOCCONTENT -->


<!-- DOC -->
#### **Schrittweite Lautstärke**

Pro Schritt wird die Lautstärke um den angegebenen Wert erhöht oder verringert.  
Standardwert: **5**.

<!-- DOC -->
#### **Begrenzung max Lautstärke**

Die Lautstärke kann diesen Wert nicht überschreiten.  
Standardwert: **60 %** (maximal 100 %).

Wird die Lautstärke am Verstärker selbst höher eingestellt (z.B. per App oder Fernbedienung), setzt das Modul sie auf diesen Wert zurück. Der Status meldet immer die tatsächlich vom Verstärker gemeldete Lautstärke.

### **Sperre**

Einstellungen zur Sperre.

<!-- DOC -->
#### **Zentrale Sperre**

Hier wird festgelegt, ob und mit welcher Polarität der Kanal über das Objekt "Sperre" gesperrt werden kann.

Beim Sperren wird die Wiedergabe gestoppt. Solange die Sperre aktiv ist, gilt:

- Bedienbefehle über Objekte werden ignoriert: Lautstärke (Wert und +/-), Mute, Play/Pause, Stop, Weiter, Zurück, Quelle, Szene und Preset.
- Tag/Nacht wird umgeschaltet, die zugehörige Lautstärke aber nicht gesendet.
- AutoPlay, die Einschaltlautstärke und der Start mit Preset oder Szene werden übersprungen.
- Statusmeldungen, Alive und AutoMute laufen weiter.

Nach dem Entsperren sind alle Bedienbefehle wieder möglich. Ignorierte Befehle werden nicht nachgeholt.

<!-- DOC -->
#### **AutoPlay**

Autoplay startet die Wiedergabe nach einem Neustart automatisch.  
Ist Internetradio als Quelle gewählt, wird gewartet, bis eine Internetverbindung verfügbar ist.

Vor dem Start wird der Wiedergabestatus beim Verstärker abgefragt. Läuft die Wiedergabe bereits, wird nichts gesendet, damit sie nicht pausiert wird. Bei aktiver Sperre wird AutoPlay übersprungen.
Ist „Mit Preset oder Szene starten“ aktiv, wartet AutoPlay, bis das Start-Preset bzw. die Start-Szene ausgeführt wurde. Wurde dabei ein Preset gestartet, entfällt AutoPlay für diesen Start.

Nach jedem Neustart gilt die ETS-Einstellung. Über das Objekt "AutoPlay ein/aus" geänderte Werte gelten nur bis zum nächsten Neustart.

<!-- DOC -->
#### **AutoMute**

Ist Automute aktiv, so wird das Gerät gemutet gestartet. Im Hintergrund läuft ggfs. bereits die Wiedergabe weiter oder wurde gestartet.

Nach jedem Neustart gilt die ETS-Einstellung. Über das Objekt "AutoMute ein/aus" geänderte Werte gelten nur bis zum nächsten Neustart.



#### **Alive**	

<!-- DOC -->
#### **AliveEnable	**
Ein/Ausschalten des Alive-Signals.
Das Alive-System überwacht die Verbindung zwischen dem KNX-Modul und dem Arylic-Verstärker.  
Wird innerhalb des definierten Zeitraums (`alive_timeout`) keine Antwort empfangen,  
wird der Alive-Status = FALSE auf den Bus gesendet.

**Alive** | Kommunikation aktiv, Daten werden empfangen 
**Dead** | Keine Antwort, Verbindung unterbrochen oder keine Spannungsversorgung 


<!-- DOC -->
#### **AliveTimeInterval **

Sendet den Alive-Status zyklisch auf den Bus.  
Standardintervall: **30 Sekunden**.


### **Zusatzfunktionen**

Zusätzliche Funktionen stehen hier zur Verfügung.


<!-- DOC -->
#### **Szenen aktivieren**

Legt fest, ob Szenenfunktionen verwendet werden sollen.


### **Szene**

Hier finden sich Einstellungen zur jeweiligen Szene.

<!-- DOC -->
#### **Szene aktiv**
Aktiviert die ausgewählte Szene.

<!-- DOC -->
#### **Szene Nummer**
Auswahl der Szenennummer, auf die reagiert werden soll.  
Sind mehrere Szenen mit derselben Nummer aktiv, wird nur die zuerst aktivierte Szene berücksichtigt.

<!-- DOC -->
#### **Szene Verhalten**
Pro Szene kann festgelegt werden, was beim Aufruf passiert:

- **Quelle:** "Keine Änderung" oder die gewünschte Quelle.
- **Lautstärke:** 0 bedeutet "unverändert". Zum Stummschalten "Mute ein" verwenden.
- **Mute:** "Keine Änderung", "Mute ein" oder "Mute aus".
- **Preset:** "Nicht genutzt" oder das zu startende Preset.

Telegramme zum Lernen einer Szene werden ignoriert. Während einer aktiven Sperre werden Szenen nicht ausgeführt.
