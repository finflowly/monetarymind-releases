<p align="center">
  <img src="bilder/banner.png" alt="Monetary Mind: Deine Finanzen gehören dir. Deine Daten auch. Kein Konto bei uns, kein Vermittler, kein ungebetener Mitleser. Daneben die Seite „Heute“ der App." width="100%">
</p>

<p align="center">
  <a href="https://github.com/finflowly/monetarymind-releases/releases/latest/download/Monetary-Mind-Setup.exe"><img src="bilder/knopf-download.png" alt="Für Windows herunterladen" height="60"></a>
</p>

<p align="center">
  Kostenlos · ohne Nutzerkonto · ohne Werbung · ohne Telemetrie<br>
  <a href="https://monetarymind.app/de/">Website</a> · <a href="#wer-liest-eigentlich-mit">Wer liest mit?</a> · <a href="#was-die-app-dir-zeigt">Was sie zeigt</a> · <a href="#installieren">Installieren</a> · <a href="#was-sie-nicht-kann">Was sie nicht kann</a> · <a href="https://github.com/finflowly/monetarymind-releases/releases/latest">Neu in dieser Version</a> · <a href="README.en.md">English</a>
</p>

Wie viel kannst du bis zum nächsten Gehalt noch ausgeben? Was zahlst du insgesamt noch ab? Und wer liest eigentlich mit, wenn du das alles einer App anvertraust?

Monetary Mind ist Haushaltsbuch, Vertragsordner und Vermögensübersicht in einer App, kostenlos für Windows.

**Deine Finanzen gehören dir. Deine Daten auch.** Kein Konto bei uns, kein Vermittler, kein ungebetener Mitleser: Deine Finanzdaten liegen in einer verschlüsselten Datenbank auf deinem Rechner, nicht beim Hersteller.

**Skeptisch? Verständlich.** Du kannst dich umschauen, ohne eine einzige eigene Zahl einzugeben: Die App bringt zwei erfundene Beispielhaushalte mit. Auch später musst du keine Bank verbinden. Du kannst Kontoauszüge als Datei importieren oder von Hand buchen.

## Auf einen Blick

| Angabe | Monetary Mind 0.16.2 |
|---|---|
| **Preis** | Kostenlos, ohne Abo, Werbung oder Nutzerkonto |
| **System** | Windows, 64 Bit |
| **Sprachen** | Deutsch und Englisch |
| **Bankabruf** | Direkt bei vielen deutschen Banken (FinTS), nur lesend, freiwillig |
| **Dateiimport** | CSV, Excel, CAMT.052 und CAMT.053 (auch als ZIP), MT940, OFX, QFX und SUPA |
| **Speicherort** | Verschlüsselte Datenbank auf deinem PC, keine Cloud des Herstellers |
| **Lizenz** | Kostenlos nutzbar, nicht quelloffen |
| **Website** | [monetarymind.app](https://monetarymind.app/de/) |

## Wer liest eigentlich mit?

Der Hersteller nicht. Er betreibt keinen Server, an den deine Buchungen gehen, und du legst bei ihm kein Nutzerkonto an.

Ganz ohne Internet arbeitet die App trotzdem nicht. Deshalb zeigt sie dir unter **Einstellungen › Verbindungen**, mit wem sie spricht und was dabei übertragen wird:

<p><img src="bilder/verbindungen.png" alt="Die Seite Verbindungen nennt für Bank, Update-Prüfung und Wechselkurse jeweils Ziel und übertragene Angaben." width="100%"></p>

- **Deine Bank:** nur wenn du sie einrichtest. Die App liest nur. Überweisen kann sie nicht.
- **Update-Prüfung bei GitHub:** beim Start, abschaltbar. Eingespielt wird nur, was du bestätigst.
- **Kurse für Währungen, Wertpapiere und Krypto:** nur wenn du sie nutzt. Der jeweilige Dienst erfährt dann, wonach gefragt wird, zum Beispiel das Kürzel einer Kryptowährung.
- **Eine KI deiner Wahl:** nur wenn du den KI-Zugang einschaltest. Dann kann ein KI-Programm, das du selbst aussuchst, Ausgaben je Monat und Kategorie, Budgets und laufende Verträge ohne Namen lesen, aber nichts ändern. Läuft es bei einem Anbieter im Internet, gehen diese Zahlen an ihn. Anonym sind sie nicht. Der Schlüssel für den Zugang kann im KI-Programm lesbar gespeichert sein. Die App selbst bringt keine KI mit und ruft keine auf.
- **Windows selbst:** Die Oberfläche läuft in WebView2, einem Baustein von Microsoft. Er kann technische Daten an Microsoft senden. Das steuert die App nicht.

Ehrlich gesagt gehört auch das dazu: Beim ersten Start legst du eine PIN oder ein Passwort fest. Die App fragt bei jedem Start danach und sperrt sich nach zehn Minuten Pause selbst. Entfernst du die PIN in den Einstellungen, fällt diese Sperre weg. Der Schlüssel zur Datenbank hängt an deinem Windows-Benutzerkonto. Wer sich auskennt und an deinem angemeldeten PC sitzt, kommt deshalb auch an der Sperre vorbei. Sperr den PC also, wenn du gehst, und lege regelmäßig eine Sicherung an.

## So sieht sie aus

Hell oder dunkel, wie du magst. Klick auf ein Bild, um es groß zu sehen.

<p><img src="bilder/ansicht-buchungen-hell.png" alt="Die Seite Buchungen im hellen Modus: eine Zeitleiste mit Tagessummen, Kontostand am Tagesende, Suche und Filtern." width="100%"></p>

**Buchungen:** jeder Tag mit Summe und Kontostand. „Ungeprüft“ heißt: Hier fragt die App dich, statt zu raten.

| **Vermögen:** was wo liegt und wie es sich entwickelt | **Auswertungen:** was Monat für Monat übrig blieb |
|---|---|
| <img src="bilder/ansicht-vermoegen-hell.png" alt="Die Seite Vermögen im hellen Modus mit Nettovermögen, Verteilung und Verlauf."> | <img src="bilder/ansicht-auswertungen-dunkel.png" alt="Die Seite Auswertungen im dunklen Modus mit Einnahmen, Ausgaben und Ergebnis je Monat."> |

## Was die App dir zeigt

Drei erfundene Haushalte, drei verschiedene Fragen. Alle Bilder auf dieser Seite zeigen erfundene Daten.

### „Reicht es bis zum Gehalt?“

Bei Familie Sommer muss es jeden Monat passen. Ein Blick am Morgen genügt: So viel ist insgesamt noch drin, so viel am Tag, so viel diese Woche.

<p><img src="bilder/sommer-bis-zum-gehalt.png" alt="Kontoverlauf bis 1. Februar mit ausgewähltem Tag, daneben der Restrahmen: 767,06 € insgesamt, 38,35 € am Tag, 230,10 € diese Woche." width="100%"></p>

Wird ein Abo teurer, fällt es auf. Läuft eine Kündigungsfrist ab, erinnert die App. Und ob der Abschlag für den Strom reicht, schätzt sie vor der Abrechnung.

### „Was ist das alles zusammen?“

29 € fürs Handy, 39 € fürs Sofa, 45 € für den Laptop. Lea kennt jede Rate, aber nicht die Summe. Hier steht sie, mit dem Monat, in dem die letzte Rate kommt. Und mit der Antwort darauf, was ein paar Euro mehr im Monat ändern.

<p><img src="bilder/lea-schulden.png" alt="Zusammensetzung und Ende der Schulden: 2.118,00 € in Ratenverträgen, nach Vertrag bis Januar 2029, mit Weitergabe frei werdender Raten bis August 2028." width="100%"></p>

### „Können wir uns das leisten?“

Karin und Paul haben ein Polster und möchten das Dach erneuern. Die App rechnet durch, was 30.000 € ändern würden und wie viele Monate ihr Geld danach noch reicht.

<p><img src="bilder/karin-was-waere-wenn.png" alt="Was wäre, wenn: Nach einer einmaligen Ausgabe von 30.000 € reichen die liquiden Mittel 28 statt 43 Monate." width="100%"></p>

### Und außerdem

| Bereich | Was drinsteckt |
|---|---|
| **Buchungen** | Von der Bank geholt, ohne Zwischendienst, aus einer Datei importiert oder von Hand eingetragen. |
| **Ordnung** | 57 Kategorien und mehr als 3.400 Händler- und Anbieternamen. Was die App nicht kennt, rät sie nicht. Das entscheidest du. |
| **Amazon und PayPal** | Auf dem Kontoauszug steht oft nur der Name des Zahlungswegs. Aus den Dateien, die du dort selbst herunterlädst, ergänzt die App Artikel und Händler. |
| **Planung** | Monatsplan mit Budgets, Sparziele, Rechnungen, Verträge und Kündigungsfristen. |
| **Überblick** | Auswertungen, Vermögen, auf Wunsch auch Krypto, und eine Mappe für die Steuer. |
| **Geben** | Spenden mit Summe je Organisation und Jahresvergleich. Dazu eigene Rechner für Zakat, Ma’aser und Zehnt mit kurzen Erklärungen. |
| **Denkanstöße** | Fragen statt Urteile, ohne Produktempfehlung. Die Antwort gibst du. |

Was du nicht brauchst, schaltest du aus.

## Installieren

Du brauchst einen PC mit 64-Bit-Windows und genau eine Datei:

**[Monetary-Mind-Setup.exe herunterladen](https://github.com/finflowly/monetarymind-releases/releases/latest/download/Monetary-Mind-Setup.exe)** (rund 60 MB)

1. **Datei öffnen.** Windows zeigt voraussichtlich den Hinweis „Der Computer wurde durch Windows geschützt“. Klick auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.
2. **Installation erlauben.** Windows fragt nach Administratorrechten und nennt den Herausgeber „Unbekannt“.
3. **Erst umschauen.** Mit **Mit Beispieldaten ausprobieren** öffnest du einen erfundenen Haushalt, ohne eigene Daten einzugeben.

> **Warum warnt Windows?** Der Installer trägt noch kein kostenpflichtiges Herausgeber-Zertifikat. Windows kennt den Absender deshalb nicht. Die Warnung bedeutet nicht, dass etwas gefunden wurde, und sie ist trotzdem sinnvoll: Führe die Datei nur aus, wenn du sie von dieser Seite geladen hast.

<details>
<summary><b>Windows blockiert ganz, ohne „Trotzdem ausführen“</b></summary>

<br>

Dann ist vermutlich die „Intelligente App-Steuerung“ (Smart App Control) von Windows 11 aktiv. Sie lässt Programme ohne Zertifikat nicht zu und [kennt keine Ausnahme für einzelne Apps](https://support.microsoft.com/de-DE/Windows/Security/threat-malware-protection/smart-app-control-frequently-asked-questions). Auf so einem PC lässt sich Monetary Mind derzeit nicht installieren. Schalte den Schutz bitte nicht nur für diese App ab.

</details>

<details>
<summary><b>Prüfen, ob die Datei echt ist</b></summary>

<br>

Öffne PowerShell im Download-Ordner und gib ein:

```powershell
Get-FileHash .\Monetary-Mind-Setup.exe
```

Der angezeigte Wert muss mit der Prüfsumme (SHA-256) auf der [Seite der aktuellen Version](https://github.com/finflowly/monetarymind-releases/releases/latest) übereinstimmen.

</details>

<details>
<summary><b>Wozu sind die anderen Dateien da?</b></summary>

<br>

| Datei | Wofür |
|---|---|
| `Monetary-Mind-Setup.exe` | **Die richtige für dich.** |
| `Monetary.Mind_…_x64-setup.exe` | Dieselbe Datei mit Versionsnummer im Namen, für die Update-Funktion. |
| `….exe.sig` und `latest.json` | Damit prüft die App, ob ein Update echt ist. |
| `lib-fints…` | Quellen einer Open-Source-Bibliothek, siehe [Lizenz](#lizenz). |
| `Source code (zip / tar.gz)` | Legt GitHub automatisch an. Enthalten ist nur diese Seite, nicht die App. |

</details>

## Was sie nicht kann

Damit du es vor dem Installieren weißt:

- Es gibt sie nur für Windows, nicht für Mac, Linux oder das Handy.
- Sie gleicht keine Daten zwischen mehreren Geräten ab.
- Nicht jede Bank lässt sich direkt abrufen. Für Österreich und die Schweiz und für Banken ohne passenden Zugang bleibt der Import per Datei.
- Sie ersetzt keine Anlage-, Steuer- oder Rechtsberatung.

## Wer dahintersteckt

Hinter Monetary Mind steht keine Firma, sondern ich, Gunnar. Ich habe mehr als zehn Haushaltsbücher ausprobiert, auf Windows, Mac, Linux und Android. Programmieren habe ich nie gelernt. Mein eigenes gebaut habe ich trotzdem, mit Claude Code.

Vor der Veröffentlichung von 0.16.2 liefen 46.125 automatische Tests. Denn wenn eine App sagt, was bis zum Gehalt noch übrig ist, muss die Zahl stimmen. Und wenn du ihr nicht glaubst: Neben vielen Zahlen steht „So wird gerechnet“.

## Fragen, Fehler, Ideen

Schreib an [support@monetarymind.app](mailto:support@monetarymind.app) oder [eröffne hier einen Eintrag](https://github.com/finflowly/monetarymind-releases/issues/new/choose).

> **Einträge auf GitHub sind öffentlich.** Bitte keine Kontonummern, Zugangsdaten, Kontoauszüge oder Bildschirmfotos mit echten Beträgen. Eine Sicherheitslücke meldest du bitte [vertraulich](SECURITY.md).

## Lizenz

Monetary Mind ist kostenlos, aber nicht quelloffen. Du darfst die App dauerhaft und auf beliebig vielen eigenen Geräten nutzen. Hier liegen deshalb die fertigen Versionen, nicht der Quellcode. Es gelten die Nutzungsbedingungen in der App unter **Einstellungen › Rechtliches**. Dort stehen auch die Datenschutzerklärung und die Lizenzen aller mitgelieferten Bausteine.

Für den Bankabruf nutzt die App eine geänderte Fassung der Bibliothek [lib-fints](https://github.com/robocode13/lib-fints) (LGPL). Original und Änderungen liegen dauerhaft im [Quellangebot](https://github.com/finflowly/monetarymind-releases/releases/tag/lgpl-quellen). Danke an alle, die daran arbeiten.

Amazon, PayPal und andere genannte Produkt- und Firmennamen können Marken ihrer jeweiligen Inhaber sein. Sie stehen hier nur, um Funktionen zu beschreiben. Monetary Mind ist unabhängig und wird von diesen Unternehmen weder angeboten noch empfohlen.
