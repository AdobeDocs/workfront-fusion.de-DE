---
name: fusion-doc-request
description: Verarbeiten einer Fusion-Dokumentationsanfrage über #fusion-documentation Slack template - update the relevant Fusion docs article(s) in this repo, then create a matching task in the Product Documentation Workfront project with the feature description and a formatted release note filled in on the custom form. Use when the user shares a Slack documentation-request thread/message for a Fusion feature, or says something like "please update and create a task" for one.
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '1992'
ht-degree: 0%
---

# Fusion-Dokumentationsanfrage

Dies ist ein Befehl (`.claude/commands/fusion-doc-request.md`), keine Fertigkeit. Wenn der Benutzer darauf verweist, lesen Sie diese Datei und folgen Sie ihr direkt.

Verarbeitet das im Slack-Kanal `#fusion-documentation` veröffentlichte Muster „Neue Dokumentationsanfrage von {person}&quot;: Lesen Sie die Anfrage, aktualisieren Sie die Dokumente und erstellen Sie dann eine Tracking-Aufgabe mit demselben benutzerdefinierten Workfront-Formular, das für jede vorherige Anfrage dieser Art verwendet wird.

Dies ist ein anderer Workflow als die Qualifikation `fusion-release-notes`. Diese Qualifikation aktualisiert einen Referenzartikel und erstellt eine Workfront-Aufgabe. Sie erstellt oder aktualisiert keine wöchentliche Versionshinweisseite für Fusion in diesem Repository, selbst wenn in der Anfrage „Ankündigung erforderlich: Ja“ steht. Verwenden Sie `fusion-release-notes` nur, wenn der Benutzer separat nach einem wöchentlichen Versionshinweis fragt.

## Schritt 1: Anforderungsdetails abrufen

Wenn ein Slack-Link angegeben ist, analysieren Sie die `channel_id` und `message_ts` aus der URL und rufen Sie den Thread ab (`slack_get_thread_replies` oder `slack_read_thread`, je nachdem, welches Slack MCP-Tool verbunden ist - versuchen Sie beide, wenn einer fehlschlägt). Behalten Sie den Permalink/die URL des Threads bei - er wird in Schritt 4 benötigt.

Slack-Verbindungen in dieser Umgebung sind fehlerhaft (abgelaufene Token, trennt die Verbindung während der Sitzung). Wenn ein Abruf fehlschlägt:
- Einmal versuchen.
- Wenn der Abruf immer noch fehlschlägt, teilen Sie dem Benutzer einfach mit, dass der Abruf fehlgeschlagen ist, und bitten Sie ihn, den Anfrageinhalt direkt einzufügen. Raten Sie nicht über den Inhalt und geben Sie nicht leise auf, ohne es zu sagen.

Die Anfragevorlage enthält die folgenden Felder: „Jedes extrahieren“:

* **Funktionstitel**
* **Beschreibung**
* **Zu Dokumentation hinzuzufügende Punkte** *(manchmal vorhanden - spezifische Abschnitte/Details, die der Antragsteller behandelt haben möchte; behandeln Sie diese wie erforderlich, nicht optional, falls angegeben)*
* **Erwartetes Veröffentlichungsdatum**
* **Ankündigung erforderlich** *(Ja/Nein - nur zur Information; siehe Hinweis oben. Aktion für dieses Feld nicht ausführen.)*

Wenn die Anfrage mit der vollständigen Spezifikation auf eine Confluence-Wiki-Seite verweist, rufen Sie sie ab (`get_wiki_content`), bevor Sie die Dokumentation schreiben. Verlassen Sie sich nicht nur auf die Slack-Zusammenfassung für technische Details (exakte Feldnamen, Schritte, Benutzeroberflächen-Kennzeichnungen) - rufen Sie diese aus der Wiki-Spezifikation ab, wenn eine verknüpft ist.

Wenn in der Anfrage angegeben wird, dass die Funktion genauso funktioniert wie andere vorhandene Funktionen oder wie diese dokumentiert werden sollte (z. B. „So wie die Anwendungs-API-Verbindung für Azure DevOps und SharePoint„), lesen Sie diese gleichrangigen Artikel auf der Verzweigung und modellieren Sie die neue Dokumentation dazu. Gehen Sie hierzu nicht ins Wiki; der Wiki-Connector ist möglicherweise nicht verfügbar (401).

Wenn die Anfrage stattdessen auf eine sekundäre Nicht-Confluence-Quelle (z. B. einen Experience League-Community-Beitrag, einen Support-Artikel, eine von KI generierte Zusammenfassung) und nicht auf eine autorisierende Spezifikation verweist, können Sie diese verwenden, um technische Details auszufüllen, denen der Slack-Text fehlt, sie jedoch als weniger vertraulich behandeln als die Slack-Anfrage selbst. Wenn sie mit dem Slack-Text kollidiert oder ihn hinzufügt (ein anderer Name für dieselbe Schaltfläche/dasselbe Feld, ein Detail, das in Slack überhaupt nicht erwähnt wird), wählen Sie nicht schweigend einen aus - schreiben Sie das Dokument mit dem Wortlaut der Slack-Anfrage als Hauptquelle und kennzeichnen Sie die Diskrepanz inline mit einem HTML-Kommentar (z. B. `<!-- BECKY CHECK ME: Slack calls this "Activate," but the linked community post calls it "Reactivate" - confirm against the live UI. -->`) gemäß der Anleitung in Schritt 3.

## Schritt 2: Erstellen Sie eine Verzweigung für die Anfrage

Bevor Sie Dateien berühren, erstellen Sie eine neue Git-Verzweigung für diese Anfrage und checken Sie sie aus. Verzweigung von der aktuellen Standardverzweigung (`main`), nicht aus der Verzweigung, die ausgecheckt werden soll.

Wenn der/die Benutzende die Verzweigung bereits erstellt und benannt hat, verwenden Sie diese anstelle einer neuen und zeichnen Sie diesen Namen in Schritt 4 im Feld `Documentation Branch` der Aufgabe auf.

Benennen Sie die Verzweigung `becky-{short-kebab-case-description}`, abgeleitet vom **Funktionstitel** - das erste Wort muss `becky` sein, es entspricht der vorhandenen Verzweigungskonvention dieses Repositorys (z. B. `becky-webhook-update`, `becky-storage-beta-sos`). Halten Sie es kurz - ein paar Worte, nicht den ganzen Titel wörtlich.

Wenn der Arbeitsbaum nicht sauber ist (nicht zugesicherte Änderungen aus nicht verwandten Arbeiten), stoppen Sie und informieren Sie den Benutzer, anstatt ihn zu verzweigen. Unter Windows können Zeilenendunterschiede dazu führen, dass fast jede Datei in `git status` geändert erscheint. Mit `git diff --ignore-cr-at-eol --stat` auf tatsächliche Änderungen prüfen, bevor festgestellt wird, dass der Baum nicht sauber ist, und Zeilenendgeräusch nicht als nicht verwandte Arbeit behandeln.

Diese Fähigkeit übernimmt, pusht oder öffnet nie eine Pull-Anfrage. Der/die Benutzende überprüft die Änderungen und führt dies alles selbst durch.

## Schritt 3: Dokumentation aktualisieren

Suchen Sie die relevanten vorhandenen Artikel in diesem Repository (Grep für zugehörige Modulnamen, Benutzeroberflächen-Bezeichnungen oder Einstellungsnamen - raten Sie nicht auf die Datei). Aktualisieren Sie sie, um die Änderung widerzuspiegeln, wobei Sie der vorhandenen Struktur, Überschriftenebene und dem Hausstil dieses Artikels folgen.

* Erfinden Sie keine technischen Details (exakte Feldnamen, Berechtigungsumfänge, Konfigurationsschritte), die nicht in der Slack-Anfrage oder verknüpften Wiki-Spezifikation enthalten sind. Wenn etwas nicht bestätigt ist, kennzeichnen Sie es inline als HTML-Kommentar (z. B. `<!-- BECKY CHECK ME: confirm the exact permission scope before publishing -->`), anstatt es zu erraten - nie als sichtbarer Hinweis. Er darf nicht auf der veröffentlichten Seite gerendert werden.
* Wenn dies eine brandneue Artikeldatei erfordert (nicht nur eine Bearbeitung einer vorhandenen), folgen Sie den ständigen Konventionen dieses Repositorys: keine fabrizierten `exl-id`/`TQID` in frontmatter und konvertieren Sie die Datei nach der Erstellung in CRLF/no-BOM (das `Write`-Tool verwendet standardmäßig LF).
* Die Verkabelung einer neuen Seite in „das Inhaltsverzeichnis“ bedeutet beides, nicht nur eine - eine Seite kann von einem Unterindex aus verknüpft werden, während sie für die Leser weiterhin unsichtbar ist:
  - Die Master-Navigationsdatei für den Produktbereich (z. B. `help/workfront-fusion/TOC.md`) - diese steuert tatsächlich die veröffentlichte Navigationsstruktur.
  - Alle in-content-Unterindizes/Landingpages, die auch Links zu Artikeln dieser Art enthalten (z. B. `apps-and-modules-toc.md` für eine neue Seite mit Connector-Modulen).
    Überprüfen Sie beide explizit und bestätigen Sie, dass der neue Eintrag in derselben Liste auf derselben Verschachtelungsebene liegt, da seine nächsten gleichrangigen Artikel in jeder Datei - nehmen Sie nicht an, dass das Hinzufügen zu einer Datei die andere abdeckt.
* Lassen Sie die Dokumentänderungen auf der Verzweigung unverbindlich. Führen Sie `git commit` oder `git add` nie aus, auch wenn Sie während der Aufgabe aufgefordert werden, „abzuschließen“ - der Benutzer übernimmt die Änderungen, nachdem er sie überprüft hat.
* Vorhandene Artikel in diesem Repository verwenden CRLF-Zeilenenden. Wenn Sie eine Datei bearbeiten, behalten Sie die CRLF bei. Das Tool `Edit` kann möglicherweise nicht mit mehrzeiligem Text in CRLF-Dateien übereinstimmen. Nehmen Sie die Änderung daher mit einem Skript vor (z. B. Python, Lesen und Schreiben von Bytes und Konvertieren von `\n` in `\r\n`) und bestätigen Sie anschließend mit `git diff --ignore-cr-at-eol --stat`, dass nur die beabsichtigten Zeilen geändert wurden.
* Schreiben Sie jede Tabellenzeile und jede Feldbeschreibung so, dass sie für sich steht. Die Leser lesen möglicherweise nicht den Rest des Artikels, also verwenden Sie keine Verweise wie „diese Berechtigung“, „die oben genannten“ oder „wie zuvor beschrieben“. Wiederholen Sie das Ding entweder, z. B. die „Server-zu-Server-Anmeldedaten“ von Adobe Developer Console, oder verweisen Sie mit einem Link darauf, z. B. „Wie in [Abschnittsname] (link) beschrieben“.
* Wenn der Benutzer einen Screenshot der Benutzeroberfläche freigibt, z. B. ein Verbindungsdialogfeld, verwenden Sie ihn zur Bestätigung genauer Kennzeichnungen und Felder und zur Auflösung offener `BECKY CHECK ME`-Flags. Es ist nur Referenzmaterial und geht nicht in den Artikel.

## Schritt 4: Workfront-Aufgabe erstellen

Projekt: **Produktdokumentationsaufgaben - für Entwicklungsprobleme, die Messaging erfordern**. Lösen Sie seine ID mit `insights_find_id_by_name` (Entität `project`) auf, anstatt sie hartcodiert zu haben, falls sie sich je ändert - siehe Bekannte Werte unten für die letzte aufgelöste ID.

Aufgabenfelder:

| Feld | Wert |
|---|---|
| `name` | `Becky - {Feature Title}` |
| `projectID` | Von der obigen Projektsuche |
| `parentID` | die ID der übergeordneten Aufgabe (`parentID`, ein Systemfeld - kein `DE:`-Präfix) - siehe Bekannte Werte unten. Dadurch wird die neue Aufgabe zu einer Teilaufgabe, nicht zu einer Aufgabe der obersten Ebene im Projekt. |
| `assignedToID` | Der aktuelle Benutzer von `insights_get_current_user` |
| `categoryID` | die benutzerdefinierte Formular-ID der Produktdokumentation - siehe Bekannte Werte unten. Wenn es jemals unklar ist, fragen Sie `task.task_categoryID` zur Bestätigung nach einer kürzlich durchgeführten gleichrangigen Aufgabe in diesem Projekt. |
| `description` | Der **vollständige Slack-Nachrichtentext** (alle Felder aus der Anfragevorlage, keine Umschreibung), gefolgt von einem Link zur Slack-Konversation |
| `DE:Release notes` | Ein formatierter Versionshinweis, siehe Format unten |
| `DE:Preview Date Known` | `Yes`, standardmäßig |
| `DE:Preview Date` | Standardmäßig das in der ursprünglichen Slack-Nachricht angegebene Datum (das **erwartete Veröffentlichungsdatum der Anfrage**) |
| `taskConstraint` + `constraintDate` | Legen Sie `taskConstraint` auf `MFO` (muss abgeschlossen sein am) fest mit `constraintDate` = dem in der ursprünglichen Slack-Nachricht angegebenen Datum (das **erwartete Veröffentlichungsdatum** der Anfrage), sodass das geplante Abschlussdatum der Aufgabe ebenfalls mit ihr übereinstimmt. |
| `DE:Articles to update` | Die Liste der Artikel, die Sie für diese Anfrage erstellt oder aktualisiert haben (siehe unten) |
| `DE:Documentation Branch` | Der Name der Git-Verzweigung, in der sich die Änderungen am Dokument befinden (siehe unten) |
| Produkt/Bereich | `Fusion` auswählen (ein Aufzählungsfeld im Produktdokumentationsformular; den genauen Feldnamen mit `insights_search_fields` bestätigen, wenn er unklar ist) |

`DE:Articles to update` (ein Textfeld im Produktdokumentationsformular) listet jede Artikeldatei auf, die Sie in Schritt 3 erstellt oder geändert haben, einen repo-relativen Pfad pro Zeile (z. B. `help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md`). Neue Artikel (fügen Sie `(new)` nach dem Pfad hinzu) und alle bearbeiteten Inhaltsverzeichnisdateien oder Indexdateien. Da die Dokumentbearbeitungen in Schritt 3 erfolgen, ist die Liste zum Zeitpunkt der Erstellung der Aufgabe bekannt. Legen Sie sie daher im selben Erstellungsaufruf fest. Wenn der/die Benutzende Sie auffordert, die Aufgabe zu erstellen, ohne Änderungen am Dokument vorzunehmen, lassen Sie das Feld leer und aktualisieren Sie es später, wenn Änderungen am Dokument vorgenommen wurden.

`DE:Documentation Branch` (ein Textfeld im Produktdokumentationsformular) enthält den genauen Namen der Git-Verzweigung, in der die Änderungen am Dokument vorgenommen werden, z. B. `becky-explain-errors-with-ai`. Verwenden Sie die Verzweigung des Benutzers mit dem Namen oder der Person, die derzeit in dem von Ihnen bearbeiteten Repository ausgecheckt ist. Erfinden Sie keinen Namen. Legen Sie sie im selben Erstellungsaufruf wie die anderen Felder fest. Wenn der/die Benutzende Sie auffordert, die Aufgabe zu erstellen, ohne Änderungen am Dokument vorzunehmen, und noch keine Verzweigung vorhanden ist, lassen Sie das Feld leer und aktualisieren Sie es später.

Legen Sie die Felder für das Vorschaudatum und das geplante Abschlussdatum im Rahmen desselben Erstellungsaufrufs fest - lassen Sie sie nicht auf später oder warten Sie, gefragt zu werden. Wenn der/die Benutzende später ein anderes Datum angibt oder sagt, dass das Datum noch nicht wirklich bekannt ist, aktualisiert dies entsprechend, füllt es aber standardmäßig jedes Mal aus.

Für neue Aufgaben wird standardmäßig die Beschränkung „So bald wie möglich“ mit der Dauer 0 verwendet, unter der `plannedStartDate`/`plannedCompletionDate` von der Planung abgeleitet sind und ein direktes Schreiben an beide im Hintergrund gelöscht wird (kein Fehler, das Datum ändert sich einfach nicht). Das Festlegen von `taskConstraint: "MFO"` mit `constraintDate` ist die zuverlässige Methode, das geplante Abschlussdatum an das in der Slack-Nachricht angegebene Datum anzuheften. Vor diesem Schreiben `workfront://knowledge/task/update` lesen : Es handelt sich um ein Feld für Planung/Datum gemäß den Regeln des MCP-Servers.

Das Feld `description` hat eine feste Beschränkung auf 4.000 Zeichen. Wenn der vollständige Slack-Nachrichtentext nicht passt:

1. Erstellen Sie die Aufgabe zuerst mit einer kurzen `description`: Funktionstitel, erwartetes Veröffentlichungsdatum, Ankündigung erforderlich, eine einzeilige Zusammenfassung der Anfrage, eine Anmerkung, dass der vollständige Anfragetext als erster Kommentar zur Aufgabe gepostet wird, und der Slack-Thread-Link.
1. Veröffentlichen Sie dann den vollständigen, wörtlichen Slack-Nachrichtentext (alle Vorlagenfelder, keine Paraphrase) als Kommentar zu der neu erstellten Aufgabe über `comment-stream_create_comment` (`objectCode` `task`, `objectID` die ID der neuen Aufgabe) - für dieses Tool gibt es keine vergleichbare Längenbeschränkung. Schließen Sie sowohl `content` (Nur-Text) als auch `contentHTML` (strukturiert mit Überschriften/Listen, nicht nur bloße `<p>` Tags) ein.

Wortlaut des Versionshinweises für das Feld `DE:Release notes`: Beginnen Sie die Beschreibung mit dem Benutzervorteil in der Form „An {benefit}, wir haben {change}&quot;. Zum Beispiel: „Damit Ihre Integrationen nicht unterbrochen werden, wenn eine Person Ihr Unternehmen verlässt, haben wir hinzugefügt …“.

Format der Versionshinweise für das Feld `DE:Release notes`. Beginnen Sie immer mit `***FUSION***` in einer eigenen Zeile, dann mit einer leeren Zeile, dann mit dem Titel - dadurch wird die Anmerkung auf einen Blick als zu Fusion gehörend (im Gegensatz zu Core Workfront) markiert:

```markdown
***FUSION***

## {Feature Title}

{Description of what changed and why it matters, in second person. A sentence or two is enough for a simple change - use multiple paragraphs and/or a bulleted list for anything with several parts or steps, the same way a full weekly release note would.}

For more information, see [{Article title}](/help/workfront-fusion/{path-to-article}.md).
```

Rufen Sie vor dem Aufruf „Create“ `read_workflow_docs` mit `workfront://tools/create-any-object` auf. Dieser Aufruf legt benutzerdefinierte Felder und einen Aufzählungswert (`DE:Preview Date Known`) fest, der gemäß den Regeln des MCP-Servers erforderlich ist.

## Schritt 5: Zurück an den Benutzer bestätigen

Klarer Bericht:

* Die Verzweigung, an der Sie gearbeitet haben (nichts wurde übertragen, gepusht oder als Pull-Anfrage geöffnet - pro Schritt 2).
* Welche DOC-Datei(en) Sie geändert haben und was Sie hinzugefügt haben.
* Dass die geänderten Artikel im Feld `Articles to update` der Aufgabe aufgeführt sind.
* Der Zweigname, den Sie in das Feld `Documentation Branch` der Aufgabe eingegeben haben.
* Vergewissern Sie sich, dass die Änderungen in der Verzweigung nicht bestätigt wurden und die Überprüfung durch den Benutzer aussteht.
* Aufgabenname und URL.
* Die genauen Feldwerte, die Sie festgelegt haben, einschließlich der Felder für das Vorschaudatum.
* Alles, worauf man nicht ganz vertrauen konnte - z.B. Slack war nicht erreichbar und man arbeitete nur aus eingefügtem Text, der Zielartikel war mehrdeutig oder ein technisches Detail war nicht im Quellmaterial vorhanden und wurde markiert, anstatt geraten zu werden.

## Bekannte Werte (aus früheren Ausführungen)

Bestätigen Sie, dass diese immer noch aufgelöst werden, anstatt davon auszugehen, dass sie dauerhaft sind:

* Projekt „Produktdokumentationsaufgaben - für Entwicklungsprobleme, die Messaging erfordern“ ist der ID `5e69583f00236b9f767c3e3944100ee4` zugeordnet
* Die übergeordnete Aufgabe „Becky - Aufgaben aus dem Fusion-Documentation-Kanal“ ist der ID `6a9b065100003a7554832780c2015e93` (im selben Projekt) zugeordnet und wird mit `insights_find_id_by_name` (Entität `task`) anstatt mit hartcodierender aufgelöst, falls sie sich ändert
* Benutzerdefiniertes Formular für die Produktdokumentation (`categoryID`) ist `5d7275b9000514604bd969d418725843`
* Benutzerdefinierte Felder: `DE:Release notes`, `DE:Preview Date Known`, `DE:Preview Date`, `DE:Articles to update`, `DE:Documentation Branch`
