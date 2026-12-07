---
title: Szenarien beschleunigen
description: Erfahren Sie, wie sich Worker-Pools, Szenario-Einstellungen und Szenario-Design darauf auswirken, wie schnell Szenarien ausgeführt werden und wie Sie sie beschleunigen, verlangsamen oder steuern können.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# Szenarien beschleunigen

In Szenarien wird ein Worker-Pool gemeinsam genutzt. Jede Einstellung oder jedes Muster in diesem Artikel verschiebt ein Szenario entlang einer Zeile, vom schnellsten zum am meisten kontrollierten. Die Geschwindigkeit hängt davon ab, wie viele Arbeitskräfte ein Szenario gleichzeitig verwenden kann und wie lange jeder Durchlauf einen hält.

![Fünf Möglichkeiten zur Verarbeitung von 20 Nachrichten, von parallelen Sekundären zu geplanten Batches](assets/speed-options-overview.gif)

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe Workfront-Paket</td>
   <td>
   <p>Ein beliebiges Adobe Workfront Workflow- und Adobe Workfront Automation and Integration-Paket</p>
   <p>Workfront Ultimate</p>
   <p>Workfront Prime- und Select-Pakete bei zusätzlichem Kauf von Workfront Fusion.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Adobe Workfront-Lizenzen</td>
   <td>
   <p>Standard</p>
   <p>Work oder höher</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Produkt</td>
   <td>
   <p>Wenn Ihre Organisation über ein Workfront Select- oder Prime-Paket ohne Workfront Automation and Integration verfügt, muss Ihre Organisation Adobe Workfront Fusion erwerben.</p>
   </td>
  </tr>
 </tbody>
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Wie Szenarien Arbeitskräfte gemeinsam nutzen

Szenarien werden einem Worker-Pool zugewiesen, und ihre Webhooks fügen Nachrichten in die einzige Warteschlange des Pools ein. Der Pool hat Dutzende von Arbeitern, und jeder freie Arbeiter nimmt die nächste Nachricht sofort. Nachrichten werden parallel ausgeführt. Dies ist die schnellste Möglichkeit, eine Warteschlange zu leeren.

![Drei Szenarien stellen Nachrichten in eine gemeinsame Warteschlange, während freie Mitarbeiter jeweils die nächste Nachricht annehmen](assets/speed-shared-queue-and-workers.gif)

Weitere Informationen zu Arbeitspools finden Sie unter [Arbeitspools](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md).

## Wege zu mehr Geschwindigkeit

Sie können ein Szenario wie folgt beschleunigen:

* **Parallelarbeitende verwenden:** Dies ist der normale Fluss, der in [Wie Szenarien Arbeitskräfte gemeinsam nutzen](#how-scenarios-share-workers) beschrieben wird. Jeder freie Arbeiter nimmt die nächste Nachricht.
* **Sequenzielle Verarbeitung deaktivieren:** In einem Szenario können dann so viele Arbeitskräfte verwendet werden, wie frei sind. Weitere Informationen finden Sie unter [Sequenzielle Verarbeitung](#sequential-processing).
* **Größere Batches verwenden:** Verarbeiten Sie mehr Nachrichten pro Aufruf oder pro Durchgang. Weitere Informationen finden Sie unter [Batch nach einem Zeitplan](#batch-on-a-schedule).
* **Schlaf entfernen oder verkürzen:** Jeder Schlaf enthält einen Arbeiter, der nichts tut. Weitere Informationen finden Sie unter [Standplätze](#sleeps).

Weitere Informationen zum Ändern der Szenario-Einstellungen finden Sie unter [Szenario-Einstellungen konfigurieren](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md).

### Batch nach Zeitplan

Wenn eine API Dateien in Massen von 5 akzeptiert, importiert ein minütlich geplantes Szenario 5 Dateien pro Ausführung. Der Durchsatz ist die Batch-Größe pro Intervall, egal wie groß der Stapel ist.

![Pro Minute wird ein Szenario ausgeführt, das fünf Dateien pro Durchgang importiert](assets/speed-scheduled-batching.gif)

Weitere Informationen zur Planung finden Sie unter [Szenario planen](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

## Möglichkeiten zur Verlangsamung oder Steuerung eines Szenarios

### Sequenzielle Verarbeitung

Normalerweise nehmen freie Arbeiter Nachrichten parallel entgegen. Ein Webhook-basiertes Szenario kann stattdessen sequenziell ausgeführt werden. Bei aktivierter [!UICONTROL sequenzieller Verarbeitung] reserviert das Szenario höchstens einen Worker, sodass es für jeweils eine Nachricht in der richtigen Reihenfolge funktioniert, auch wenn viele Worker frei sind. Mit 1.000 Nachrichten in der Warteschlange wartet die letzte auf die 999 Nachrichten.

![Ein Raster mit 1.000 Punkten wird einzeln ausgefüllt, um die sequenzielle Verarbeitung anzuzeigen](assets/speed-sequential-processing.gif)

Weitere Informationen zur Einstellung finden Sie unter [Sequenzielle Verarbeitung](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing) im Artikel Konfigurieren von Szenario-Einstellungen.

### Sequenzieller Batch

Ein paralleles Webhook-Szenario kann für das Zielsystem zu schnell und ein sequenzielles zu langsam sein. Die [!UICONTROL sequenzielle Verarbeitung] bleibt aktiviert, aber jeder Durchgang kann einen Batch aus der Warteschlange übernehmen, indem [!UICONTROL Maximale Anzahl von Zyklen] festgelegt wird. Das Szenario behält weiterhin einen Worker bei und führt jeweils einen Aufruf durch, und die Batch-Größe legt die Geschwindigkeit fest. Das Zielsystem sieht nie mehr als einen Aufruf gleichzeitig.

Im folgenden Beispiel dauern 20 Nachrichten 10 Sekunden, wenn sie parallel zu 4 Aufrufen gleichzeitig verarbeitet werden, 16 Sekunden mit einem sequenziellen Batch von 5 und 40 Sekunden, wenn sie sequenziell verarbeitet werden.

![20 Nachrichten werden parallel, einzeln und in sequenziellen Fünf-Batches verarbeitet](assets/speed-sequential-batching.gif)

Weitere Informationen zur Einstellung finden Sie unter [Maximale Anzahl von Zyklen](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles) im Artikel Konfigurieren von Szenario-Einstellungen.

### Geplante Ausführungen

Geplante Ausführungen überschneiden sich nie. Wenn beim Eintreffen der nächsten Markierung noch ein Durchlauf stattfindet, wird diese Markierung übersprungen. Es beginnt keine neue Ausführung, bis die aktuelle abgeschlossen ist, und die nächste Ausführung beginnt mit dem folgenden Häkchen. Ein langer Lauf kostet ganze Intervalle.

![Ein Zeitplan-Tick wird zurückgehalten, solange noch ein langer Durchlauf ausgeführt wird](assets/speed-scheduled-runs.gif)

Weitere Informationen zur Planung finden Sie unter [Szenario planen](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Warteschlange in einem Datenspeicher

Wenn das Zielsystem, z. B. ein DAM, jeweils einen Schreibvorgang akzeptiert, ist die Schreibreihenfolge die einzige Möglichkeit, die Geschwindigkeit zu steuern. Zunächst einmal wartet ein kleines Projekt hinter allen Assets eines großen Projekts, das zuerst angekommen ist. Mit einem fairen Auftrag wechseln sich die beiden Projekte ab.

Im folgenden Beispiel hat Projekt A 1.000 Assets und Projekt B 10 Assets mit 10 Sekunden pro Schreibvorgang. Bei „first in“, „first out“ wartet Projekt B etwa 2,8 Stunden. Bei einem fairen Auftrag wartet Projekt B 3 Minuten und 20 Sekunden, und Projekt A verzögert sich um 100 Sekunden.

![Zwei Balken zeigen die Reihenfolge der DAM-Schreibvorgänge an, wobei der erste Eintrag im Vergleich zum zweiten Eintrag liegt](assets/speed-fair-order.gif)

Um eine faire Reihenfolge zu erstellen, legen Sie die Arbeit in einem Datenspeicher ab und lassen Sie jedes Mal ein sequenzielles Szenario das Element mit dem niedrigsten Rang schreiben.

![Ein Aufnahmeszenario füllt einen sortierten Datenspeicher, und ein Dispatcher schreibt den niedrigsten Rang in das DAM](assets/speed-fair-queue-pattern.gif)

Das Muster verwendet zwei Szenarien:

* **Aufnahmeszenario:** Ein schnelles, sequenzielles Szenario, das mit einem Webhook beginnt. Pro Asset wird ein Datensatz in den Datenspeicher geschrieben. Es führt keine DAM-Aufrufe durch und verfügt über keinen Schlaf.
* **Dispatcher-Szenario:** Ein geplantes, sequenzielles Szenario und das einzige Szenario, das in das DAM schreibt. In jedem Zyklus werden ausstehende Datensätze nach Rang und dann nach Ankunft gesucht, mit einer Beschränkung von 1. Er markiert den laufenden Datensatz, schreibt ihn und markiert ihn als erledigt.

Die Runde ist der Rang des Datensatzes, den der Dispatcher zuletzt aufgenommen hat. Ein neues Projekt beginnt in der aktuellen Runde, sodass es sich der Rotation anschließt, anstatt die ganze Linie zu springen oder hinter ihr zu laufen. Verwenden Sie die folgende Formel, um den Rang jedes Datensatzes zu berechnen:

`rank = max(round, project's last rank) + 1`

Weitere Informationen zum Erstellen eines Datenspeichers finden Sie unter [Erstellen und Verwalten von Datenspeichern](/help/workfront-fusion/create-scenarios/map-data/data-stores.md). Weitere Informationen zum Hinzufügen, Suchen und Aktualisieren von Datensätzen in einem Datenspeicher finden Sie unter [Datenspeichermodule](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md). Weitere Informationen zum Planen des Dispatcher-Szenarios finden Sie unter [Planen eines Szenarios](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Schlaf

Benutze einen Schlaf nur als letztes Mittel. Ein Schlaf wird auf jede Nachricht bezahlt und hält einen Arbeiter nichts tun.

In einem sequenziellen Szenario gibt es nur einen Worker, sodass jeder Schlaf die gesamte Warteschlange verzögert. Im folgenden Beispiel dauert jede Nachricht 2 Sekunden Arbeit, und ein Ruhezustand erhöht sich um 3 Sekunden. Bei einem Worker benötigen 1.000 Nachrichten 33 Minuten ohne Schlaf und 83 Minuten damit.

![Ein sequenzielles Szenario mit und ohne Schlafmodul](assets/speed-sleeps-sequential.gif)

Ohne sequenzielle Verarbeitung gehen die anderen Arbeiter weiter. Mit den gleichen 4 Arbeitern löscht sich die Warteschlange noch 2,5-mal langsamer und dauert 20 Minuten 50 Sekunden statt 8 Minuten 20 Sekunden. Jeder Schlafende ist auch nicht für jedes andere Szenario im Pool verfügbar.

![Ein Szenario mit mehreren Arbeitern mit und ohne Schlafmodul](assets/speed-sleeps-not-sequential.gif)

Weitere Informationen zum Sleep-Modul finden Sie unter [Sleep](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep) im Artikel Tools-Module.

## Möglichkeiten, Arbeit aufzuteilen oder andere Szenarien aufzurufen

### Aufrufen eines untergeordneten Szenarios mit HTTP

Ein übergeordnetes Szenario kann ein untergeordnetes Szenario mit einem [!UICONTROL HTTP]-Modul aufrufen. Das untergeordnete Szenario beginnt mit einem benutzerdefinierten Webhook. Ob das übergeordnete Element wartet, hängt davon ab, ob das untergeordnete Element mit einem [!UICONTROL Webhook-Antwort]-Modul endet:

* **Das Kind hat kein Webhook-Antwortmodul:** Der Webhook antwortet `200 Accepted` gleichzeitig. Das übergeordnete Szenario wird ohne Ergebnis fortgesetzt, während das untergeordnete Szenario eigenständig ausgeführt wird.
* **Das untergeordnete Element endet mit einem Webhook-Antwortmodul:** Das [!UICONTROL HTTP]-Modul des übergeordneten Elements wartet und ruft das Ergebnis des untergeordneten Elements ab. Das übergeordnete Element wartet bis zu 5 Minuten. Danach erhält sie in der Regel `200 Accepted` ohne Ergebnis, weil kein Worker frei war.

Die Wartezeit umfasst die Wartezeit für die Warteschlange des Kindes plus die Laufzeit des Kindes, bis zu 5 Minuten.

![Ein übergeordnetes Szenario ruft ein untergeordnetes Szenario mit und ohne Webhook-Antwortmodul auf](assets/speed-http-to-child-webhook.gif)

Weitere Informationen zum Erstellen eines benutzerdefinierten Webhooks und Hinzufügen eines Webhook-Antwortmoduls finden Sie unter [Webhooks](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md). Weitere Informationen zum Konfigurieren des HTTP-Moduls finden Sie unter [HTTP-Module](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md). Weitere Informationen zum 5-minütigen Webhook-Antwort-Timeout finden Sie unter [Leitplanken für die Fusion-Leistung](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks).

### Kette: warten oder feuern und vergessen

Der [!UICONTROL Kette]-Connector ruft ein untergeordnetes Szenario auf. Standardmäßig wartet das übergeordnete Szenario und ruft die Ausgabe des untergeordneten Elements ab. Die Wartezeit wird dann nicht auf die maximale Wartezeit von 40 Minuten des übergeordneten Elements angerechnet. Mit [!UICONTROL Feuer und Vergessen] fährt das übergeordnete Element sofort fort, lernt jedoch nie, ob das untergeordnete Element ausgeführt wurde, erfolgreich war oder fehlgeschlagen ist. [!UICONTROL Feuern und Vergessen] ist standardmäßig deaktiviert.

Das untergeordnete Szenario muss auf jeder Route die [!UICONTROL Antwort an das übergeordnete]-Modul zurückgeben. Andernfalls wartet das übergeordnete Element ewig.

Im folgenden Beispiel dauert der übergeordnete Durchlauf 30 Sekunden, wenn er auf das untergeordnete Element wartet, und gibt die Ausgabe zurück, und 10 Sekunden mit [!UICONTROL Auslösen und vergessen] und ohne Ausgabe.

![Ein übergeordnetes Szenario, das auf ein untergeordnetes Szenario wartet, im Vergleich zu „Feuer und Vergessen“](assets/speed-chain-connector.gif)

Weitere Informationen zur Funktionsweise von verketteten Szenarien finden Sie unter [Verketten mehrerer Szenarien](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md). Weitere Informationen zum Konfigurieren der Kettenmodule finden Sie unter [Kettenmodule](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md). Weitere Informationen zu Szenario-Timeouts finden Sie unter [Leitplanken für die Fusion-Leistung](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios).

### Iterator und Aggregator

Ein Iterator wandelt ein Array in separate Bundles um. Die Module danach werden einmal pro Bundle nacheinander im selben Durchlauf auf demselben Worker ausgeführt. Ein Aggregator sammelt die Bundles wieder zu einem zusammen, sodass 8 Aufrufe zu einem Massenaufruf oder zu einer Datei werden.

Im folgenden Beispiel dauern 8 Elemente 16 Sekunden bei einem -Aufruf pro Element und 5 Sekunden bei einem Massenaufruf.

![Acht Elemente werden mit einem Aufruf pro Element und mit einem Aggregator und einem Massenaufruf verarbeitet](assets/speed-iterator-and-aggregator.gif)

Weitere Informationen finden Sie unter [Iteratormodul](/help/workfront-fusion/references/modules/iterator-module.md) und [Aggregatormodul](/help/workfront-fusion/references/modules/aggregator-module.md).

### Auf untergeordnete Szenarien ausweiten

Ein Iterator verarbeitet Elemente einzeln. Senden Sie stattdessen jedes Element an ein untergeordnetes Szenario, wobei [!UICONTROL Kette] auf [!UICONTROL Auslösen und vergessen] eingestellt ist oder mit einem HTTP-Aufruf an einen Webhook. Freie Arbeiter betreiben dann die Kinder parallel. Durch das Warten auf jedes untergeordnete Element wird der Prozess wieder sequenziell.

Im folgenden Beispiel dauern 20 Elemente jeweils 10 Sekunden. Ein Iterator in einem Durchgang dauert 3 Minuten 20 Sekunden. Feuern und vergessen mit 4 freien Arbeitern dauert 51 Sekunden. Das Warten auf jedes Kind dauert 3 Minuten und 25 Sekunden.

![20 Elemente, die von einem Iterator in einem Durchgang verarbeitet werden, werden zu untergeordneten Szenarien aufgefächert und warten auf jedes untergeordnete Element](assets/speed-fan-out.gif)

Weitere Informationen zum Konfigurieren der Kettenund der HTTP-Module finden Sie unter [Kettenmodule](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) und [HTTP-Module](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md).

### Webhook-Priorität

Alle Szenarien in einem Pool teilen sich eine Warteschlange. Wenn viele Automatisierungen um Arbeiter konkurrieren, kann eine wichtige Botschaft hinter anderen warten. Geben Sie seinem Webhook eine höhere Priorität, und freie Arbeiter nehmen seine Nachrichten an erste Stelle. Ein laufender Durchgang wird nicht unterbrochen. Sie haben die Priorität in der Spalte [!UICONTROL Priorität] auf der Seite [!UICONTROL Webhooks] festgelegt. Teamadministratoren, Organisationsadministratoren und Organisationseigentümer können sie ändern.

Im folgenden Beispiel ist ein Worker frei und sechs Nachrichten von Webhook A werden in die Warteschlange gestellt, wenn eine wichtige Nachricht von Webhook B eingeht. Jede Nachricht dauert 4 Sekunden. Mit derselben Priorität wartet B 23 Sekunden. Mit hoher Priorität wartet B 3 Sekunden.

![Ein Worker nimmt Nachrichten von zwei Webhooks mit derselben Priorität und Webhook B mit hoher Priorität an](assets/speed-webhook-priority.gif)

Weitere Informationen zum Festlegen der Priorität eines Webhooks finden Sie unter [Festlegen der Priorität eines Webhooks](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority) im Artikel Bearbeiten von Webhooks.

## Zusammenfassung der Geschwindigkeitseinstellungen

| Ansatz | Funktion | Geschwindigkeit |
| --- | --- | --- |
| Parallelarbeiter | In Szenarien gibt es einen Arbeitspool und eine Warteschlange, und jeder freie Arbeiter erhält die nächste Nachricht. Durch den Schlaf bleibt ein Arbeiter beschäftigt, daher zählt er als Zeit pro Nachricht. | Nachrichten pro Sekunde ≈ freie Arbeiter ÷ Zeit pro Nachricht |
| Sequenzielle Verarbeitung | reserviert höchstens einen Worker, sodass Nachrichten nacheinander ausgeführt werden. | Nachrichten pro Sekunde = 1 ÷ (Arbeit + Schlaf) |
| Sequenzieller Batch | Behält jeweils einen Worker und einen Aufruf, benötigt jedoch einen Batch pro Ausführung. | Nachrichten pro Sekunde = Batch-Größe ÷ Zeit pro Ausführung |
| Batch-Zeitplan | Der Haufen kann eine beliebige Größe haben. Die Geschwindigkeit wird durch die Anzahl der Elemente festgelegt, die ein Durchlauf benötigt und wie oft er gestartet wird. | Elemente pro Minute = Batch-Größe ÷ Intervall |
| Geplante Ausführungen | Durchgänge überschneiden sich nie. Ein Häkchen, das während eines Durchgangs ankommt, wird übersprungen. | Nur ein Durchlauf auf einmal |
| Single-Thread-Target | Ordnung ist der einzige Hebel. Ein Datenspeicher und ein sequenzieller Dispatcher haben den niedrigsten Rang zuerst. | Rang = max(Runde, letzter Rang des Projekts) + 1 |
| HTTP zu einem untergeordneten Webhook | Die Eltern warten bis zu 5 Minuten auf die Antwort des Kindes, nur wenn das Kind über ein Webhook-Antwortmodul verfügt. | Übergeordnete Wartezeit = Wartezeit der untergeordneten Warteschlange + untergeordnete Laufzeit, bis zu 5 Minuten |
| Verketten | Warten gibt die Ausgabe des Kindes zurück. „Feuer und Vergessen“ gibt den Elternteil sofort frei, verbirgt aber das Ergebnis des Kindes. | Übergeordneter Durchgang = eigene Arbeit + untergeordneter Durchgang (Warten) oder eigene Arbeit (Auslösen und vergessen) |
| Iterator und Aggregator | Ein Iterator führt die nächsten Module einmal pro Element aus. Ein Aggregator wandelt viele Bundles in einen Aufruf oder eine Datei um. | Aufrufe = Elemente (Iterator) oder 1 (mit Aggregator) |
| Ausfächern | Übergibt jedes Element an ein untergeordnetes Szenario, ohne zu warten. | Zeit ≈ Elemente × Zeit pro Element ÷ freie Arbeiter |
| Webhook-Priorität | Webhooks mit höherer Priorität werden zuerst behandelt. | Höhere Priorität, zuerst aufgenommen |
| Schlaf | Auf jede Nachricht bezahlt, und der Arbeiter tut nichts. | Zeit pro Nachricht = Arbeit + Schlaf |
