---
title: Anzeigen des Insights-Dashboards für eine Organisation
description: Fusion-Administratoren können ein Dashboard anzeigen, das Ausführungsmetriken für eine Organisation anzeigt.
author: Becky
feature: Workfront Fusion
exl-id: 8f80f86a-69e5-48a1-9812-87322a4959a6
TQID: 'https://experienceleague.adobe.com/tBZCbpImQxY42gOE8e04aQwCJC8EKgrDTIAt6Sw1KaU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: b0a524e2094c407d6696011564ca1cba77f871ad
workflow-type: tm+mt
source-wordcount: '2127'
ht-degree: 2%
---
# Anzeigen des Insights-Dashboards für eine Organisation

Mit dem Fusion Insights-Dashboard können Sie schnell feststellen, welche Szenarien am häufigsten ausgeführt werden, wo Verzögerungen auftreten und wie effektiv Ihre Worker-Pools funktionieren. Dies bietet Echtzeiteinblicke in Ausführungsvolumen, Warteschlangentiefe, Poolauslastung und Leistung auf Szenario-Ebene.

Insights ist die standardmäßige Landingpage für Workfront Fusion. Wenn Sie Workfront Fusion öffnen, landen Sie auf Insights. Über die linke Navigationsleiste können Sie immer noch alle anderen Bereiche erreichen.

<!-- BECKY CHECK ME: The request says Insights is the landing page for all Fusion users. The Access requirements table below says you must be a Workfront Fusion administrator for your organization. Confirm what access requirements should say now, and confirm that the widgets and the Performance widget access rules in this article are unchanged for users who are not administrators. -->

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>Adobe Workfront Workflow Ultimate und Adobe Workfront Automatisierung und Integration Ultimate</p><p>Workfront Ultimate</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront-Lizenzen</td> 
   <td> <p>Standard</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> 
     <p>Sie müssen ein Workfront Fusion-Administrator für Ihr Unternehmen sein.</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Komponenten des Insights-Dashboards

>[!NOTE]
>
>Metriken werden nach Worker-Pool angezeigt. Um einen anderen Arbeitskraft-Pool anzuzeigen, klicken Sie auf das Feld Pool in der oberen linken Ecke des Dashboards und wählen Sie dann den Pool aus, für den Sie Metriken anzeigen möchten.

<!--

>[!NOTE]
>
>Organizations can request provisioning for one additional worker pool (for a total of 2).

-->

Im Dashboard „Fusion Insights“ können Sie Metriken in den folgenden Bereichen anzeigen.

### Protokolle zu fehlgeschlagenen Ausführungen

* **Protokolle zu fehlgeschlagenen Ausführungen**
In dieser Tabelle werden alle fehlgeschlagenen oder warnenden Szenarien in Ihrer Organisation aufgelistet, sodass Sie Problemausführungen finden und beheben können, ohne das Dashboard verlassen zu müssen.

### Vorgänge

* **Organisationsvorgänge**
In diesem Diagramm können Sie die Anzahl der in Ihrer Organisation verwendeten Vorgänge anzeigen. Sie können bestimmte Teams oder Szenarien auswählen und Vorgänge in der letzten Woche, im letzten Monat oder im letzten Jahr anzeigen.
* **Vorgänge nach Connector**
Dieses Ringdiagramm zeigt, welche Connectoren die meisten Vorgänge Ihres Unternehmens in der letzten Woche, im letzten Monat oder im letzten Jahr ausgeführt haben. Die acht wichtigsten Connectoren werden einzeln aufgeführt, der Rest wird als **Sonstige** gruppiert.

  Um Details zu einem Connector anzuzeigen, bewegen Sie den Mauszeiger über den entsprechenden Abschnitt des Diagramms. In einem Fenster werden der Name des Connectors, die Anzahl der Vorgänge und sein Anteil an den gesamten Vorgängen angezeigt.
* **Vorgänge nach Team**
Diese Rangliste zeigt die Teams, die in der letzten Woche, im letzten Monat oder im letzten Jahr die meisten Vorgänge ausgeführt haben, zusammen mit dem Anteil der einzelnen Teams an der Gesamtzahl. Um die anderen Widgets nach einem Team zu filtern, einschließlich der **Webhook-Warteschlangen**, klicken Sie auf das Team.
* **Top-Szenarien nach Vorgängen**
In diesem Diagramm können Sie sehen, welche Szenarien die meisten Vorgänge verwenden. Sie können bestimmte Teams auswählen oder Daten des letzten Tages, der letzten Woche oder des letzten Monats anzeigen.
* **Datenspeicher**
Dieses Widget zeigt an, wie voll die Datenspeicher Ihres Teams sind, sodass Sie einen Store erkennen können, dem der Speicherplatz ausgeht.

  * Das Widget listet die Datenspeicher des ausgewählten Teams auf, die größten zuerst, die leeren zuletzt. Jede Zeile zeigt den Namen des Stores an. Klicken Sie auf den Namen, um den Store zu öffnen.
  * Jede Leiste zeigt an, wie viel der eigenen Kapazität des Stores verwendet wird, mit `size / max size` gekennzeichnet. Die Farbe der Leiste zeigt an, wie voll das Geschäft ist:

    * Blau: Der Laden befindet sich auf einem normalen Niveau.
    * Orange, mit Abzeichen **[!UICONTROL Hoch]**: Der Store hat eine Kapazität von mindestens 50 %.
    * Rot, mit einem Abzeichen **[!UICONTROL Nah am Limit]**: Der Store hat eine Kapazität von mindestens 80 %.

  * Oben rechts im Widget wird angezeigt, wie viel Speicher das Team über alle seine Datenspeicher hinweg im Vergleich zum Speicherlimit des Teams zugewiesen hat. Beispiel: „70 MB von 500 MB zugewiesen“. Wenn das Team keine Beschränkung hat, zeigt das Widget nur die zugewiesene Menge an, z. B. „70 MB zugewiesen“.
  * Das Widget zeigt die Datenspeicher für jeweils ein Team an. Um das Team auszuwählen, verwenden Sie die Team-Auswahl in der Kopfzeile Ressourcen . Wenn Sie im Widget **Vorgänge nach Team** auf ein Team klicken, wird dieses Team auch in diesem Widget ausgewählt.
  * Die Liste lädt beim Scrollen weitere Datenspeicher. Wenn das Team keine Datenspeicher hat, zeigt das Widget „Noch keine Datenspeicher“ an. Wenn das Widget nicht geladen werden kann, wird „Datenspeicherplatz konnte nicht geladen werden“ angezeigt. Um das Widget zu aktualisieren, klicken Sie auf **[!UICONTROL Aktualisieren]**.

  <!-- BECKY CHECK ME: The request refers to "the team picker in the Resources header", but this article does not describe a Resources section or header. Confirm the exact name and location of that header and picker in the live UI. Also confirm whether the Refresh button in the request is the widget's own Refresh button or the page-level Refresh button described under "Refresh the Insights dashboard", and whether "the top-right corner" is the top-right corner of the widget. -->

>[!NOTE]
>
>Der oben in den Abschnitten Vorgänge ausgewählte Zeitrahmen gilt für alle Metriken in diesem Abschnitt.

### Ressourcen

>[!NOTE]
>
>Das Widget zeigt die Webhooks für jeweils ein Team an. Um das Team auszuwählen, verwenden Sie die Team-Auswahl in der Kopfzeile Ressourcen . Wenn Sie im Widget **Vorgänge nach Team** auf ein Team klicken, wird dieses Team auch in diesem Widget ausgewählt.

* **Webhook-Warteschlangen**
Dieses Widget zeigt an, welche Ihrer Webhooks Ereignisse aufweisen, die darauf warten, verarbeitet zu werden, sodass Sie einen Rückstand erkennen können, bevor Ereignisse verzögert werden oder verloren gehen.

  * Das Widget listet nur Webhooks auf, die über eine Warteschlange verfügen, die größte zuerst. Jede Zeile zeigt den Szenarionamen mit dem Webhook-Namen darunter an. Um das Szenario oder den Webhook zu öffnen, klicken Sie auf den Namen.
  * Jede Leiste zeigt den Anteil der Warteschlange am Limit Ihrer Organisation an, benannt mit `queued / limit – percent`. Die Farbe der Leiste zeigt an, wie voll die Warteschlange ist:

    * Blau: Die Warteschlange befindet sich auf einem normalen Niveau.
    * Orange mit einem Abzeichen **[!UICONTROL Hoch]**: Die Warteschlange hat mindestens 50 % des Limits.
    * Rot, mit einem Abzeichen **[!UICONTROL Nah am Limit]**: Die Warteschlange liegt bei 80 % oder mehr des Limits.

  * Ein **[!UICONTROL Deaktiviert]**-Badge bedeutet, dass Ereignisse warten, aber nichts sie verarbeitet.
  * Die Liste lädt beim Scrollen weitere Webhooks. Wenn keine Ereignisse in der Warteschlange sind, zeigt das Widget „Keine Ereignisse in der Warteschlange“ an. Wenn das Widget nicht geladen werden kann, wird „Webhook-Warteschlangen konnten nicht geladen werden“ angezeigt.

<!--

* **Executions waiting to be processed**
   This chart shows the number of executions waiting to be processed (also known as the execution backlog) at a given point in time. 

   A high number of executions waiting to be processed may affect performance in your Fusion instance. You will receive a notification if your execution backlog reaches 5000 executions. We recommend identifying responsible scenarios and modifying or disabling them. If the high execution backlog persists, the Fusion team will protect the performance of your Fusion instance by disabling the responsible scenarios.
* **Pool Utilization**
   This chart shows worker pool utilization over time. If this chart routinely shows worker pool utilization, you may want to assign some scenarios to another pool.

   If a pool is nearing 100% utilization, other resources that use the same pool may be delayed or disrupted. If this occurs, we recommend reassigning a high-usage scenario to another worker pool, or modifying existing scenarios to be less resource intensive.
* **Executions per scenario**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify which scenarios may be causing an execution backlog or high worker pool utilization. 
* **Duration of executions**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify scenarios that are taking longer than usual, including those affected by issues with a connected app or service.

-->

## Anzeigen des Fusion Insights-Dashboards

Sie können das Fusion Insights-Dashboard über die linke Navigation öffnen, um Ausführungsmetriken für Ihre gesamte Organisation anzuzeigen, oder es über ein Szenario öffnen, um das Widget **[!UICONTROL Organisationsvorgänge]** anzuzeigen, das bereits nach diesem Szenario und seinem Team gefiltert wurde.

### Anzeigen des Fusion Insights-Dashboards für die gesamte Organisation

1. Klicken Sie in Fusion im linken Navigationsbereich auf **Insights**.

   Das Dashboard wird geöffnet. Insights wird auch automatisch geöffnet, wenn Sie Workfront Fusion öffnen.

1. Um Daten für einen bestimmten Zeitpunkt anzuzeigen, bewegen Sie den Mauszeiger über ein Dashboard und passen Sie Ihren Cursor an den Zeitpunkt an, den Sie anzeigen möchten.

   In allen Diagrammen wird zu diesem Zeitpunkt eine Linie angezeigt, und in jedem Diagramm wird ein Fenster mit den Daten für diese Zeit angezeigt.
1. Um Daten für ein bestimmtes Szenario im Diagramm Ausführungen pro Szenario oder im Diagramm Dauer der Ausführungen anzuzeigen, klicken Sie auf einen Balken mit der Farbe für das Szenario, für das Sie Daten anzeigen möchten. Um zur Ansicht mit allen Szenarien zurückzukehren, klicken Sie erneut auf das Diagramm.
1. Um zu einem bestimmten Szenario zu wechseln, das im Diagramm Ausführungen pro Szenario oder im Diagramm Dauer der Ausführungen angezeigt wird, klicken Sie mit der rechten Maustaste auf einen Balken in der Farbe für das Szenario und wählen Sie **Szenario in neuer Registerkarte öffnen**.
1. Um ein Diagramm zu erweitern, klicken Sie auf das Symbol **Erweitern** ![Symbol für Erweitern](assets/expand-icon.png) in der oberen rechten Ecke des Diagramms.
1. Um den Zeitbereich des Dashboards zu ändern, klicken Sie in das Feld Zeitbereich in der oberen rechten Ecke des Dashboards und wählen Sie dann einen neuen Zeitrahmen aus. Der längste verfügbare Zeitraum beträgt 24 Stunden, der kürzeste 15 Minuten.
1. Um die Diagramme zu aktualisieren, klicken Sie auf das Aktualisierungssymbol oben rechts im Dashboard.
1. Um einen anderen Pool anzuzeigen, klicken Sie auf das Feld Pool in der oberen linken Ecke des Dashboards und wählen Sie dann den Pool aus, den Sie anzeigen möchten.

### Öffnen des Insights-Dashboards aus einem Szenario heraus

Sie können das Insights-Dashboard mit dem Widget **[!UICONTROL Organisationsvorgänge]** öffnen, das nach einem bestimmten Szenario und Team gefiltert wurde.

So gehen Sie von einem Szenario aus zur Insights-Seite:

1. Öffnen Sie die Seite mit den Szenario-Details:

   1. Klicken Sie im linken Bereich auf die Registerkarte **[!UICONTROL Szenario]** und dann auf ein Szenario, zu dem Sie Details wünschen.

      ODER

      Wenn Sie an dem Szenario im Szenario-Editor arbeiten, klicken Sie auf den Pfeil nach links ![Bearbeiten-Pfeil beenden](assets/exit-editing-arrow.png) in der oberen linken Ecke des Fensters.
1. Klicken Sie oben auf der Seite auf die Registerkarte **Berichte**.

   Das Widget **[!UICONTROL Organisationsvorgänge]** wird nach diesem Szenario und Team gefiltert geöffnet und die Seite scrollt zum Widget.
   Wenn Sie das Widget von der Seite entfernt haben, wird stattdessen eine Warnung mit der Schaltfläche **[!UICONTROL Widget hinzufügen]** angezeigt.

## Anpassen des Insights-Dashboards

Sie können auswählen, welche Widgets in welcher Reihenfolge im Insights-Dashboard angezeigt werden.

### Widgets hinzufügen, entfernen oder neu anordnen

1. Klicken Sie in der linken Navigation auf das Symbol **Insights** ![Insights](assets/insights-icon.png).
1. Klicken Sie in der Insights-Kopfzeile auf **[!UICONTROL Anpassen]**.

   Ein Seitenbereich wird geöffnet. Sie listet jedes Widget als Karte auf, die eine Vorschau, den Widget-Namen und eine Beschreibung anzeigt.

1. Um ein Widget ein- oder auszublenden, klicken Sie auf seine Karte oder auf die Schaltfläche **[!UICONTROL Widget hinzufügen]** oder **[!UICONTROL Widget entfernen]** auf der Karte.

   Angezeigte Widgets sind mit einem Häkchen versehen.
1. Um Widgets neu anzuordnen, ziehen Sie eine Widget-Karte an eine neue Position im Bedienfeld.

   Ein gestrichelter Platzhalter und eine Ablageleiste zeigen an, wo die Karte landen wird.

Widgets, die in späteren Versionen hinzugefügt werden, werden automatisch im Bedienfeld angezeigt.

Wenn Sie alle Widgets entfernen, zeigt die Seite die Meldung „Keine Widgets auf dieser Seite“ an.

### Ändern des Hintergrunds

Oben im Insights-Dashboard, das „Willkommen bei Adobe Workfront Fusion“ gefolgt von Ihrem Namen anzeigt, kann einer von acht Verlaufshintergründen verwendet werden.

1. Klicken Sie in der linken Navigation auf das Symbol **Insights** ![Insights](assets/insights-icon.png).
1. Klicken Sie oben rechts im Bildschirm auf **[!UICONTROL Anpassen]**.
1. Wählen Sie im Abschnitt **[!UICONTROL Hintergrund]** die Kachel für den gewünschten Hintergrund aus.

   Der Hintergrund ändert sich sofort.

Ihr Hintergrund wird in Ihrem Profil gespeichert, sodass er Ihnen über Sitzungen und Geräte hinweg folgt. Jeder Benutzer legt seinen eigenen Hintergrund fest, und Ihre Auswahl ändert den Hintergrund, den andere Benutzer sehen, nicht.

## Aktualisieren des Insights-Dashboards

Um die Daten jedes Widgets neu zu laden, klicken Sie auf das Symbol **[!UICONTROL Aktualisieren]** ![Aktualisierungssymbol](assets/refresh-icon.png) neben **[!UICONTROL Anpassen]**.

* Jedes Widget behält seine Filter bei.
* Die Schaltfläche **[!UICONTROL Aktualisieren]** zeigt den Status „Ausstehend“ an, bis alle Widgets vollständig geladen sind.
* Diagramme behalten das vorherige Diagramm unter einem Ladeschleuderrad, und das Ausführungsprotokoll dimmt seine Tabelle unter einem Schleuderrad, während die Daten neu geladen werden.
* Wenn eine Aktualisierung fehlschlägt, behalten Widgets ihre letzten guten Daten bei.

## Take the Insights-Tour

Beim ersten Öffnen des Insights-Dashboards erhalten Sie über ein Begrüßungsdialogfeld die Möglichkeit, eine Tour zu starten oder zu überspringen. Da Insights jetzt die erste Seite ist, die in Workfront Fusion geöffnet wird, ist dies normalerweise die erste Seite, die Sie sehen.

Die Tour hebt jedes Widget in Ihrer gespeicherten Reihenfolge sowie die Schaltfläche und das Bedienfeld **[!UICONTROL Anpassen]** hervor, einschließlich der Hintergrundkacheln, der Schaltfläche **[!UICONTROL Aktualisieren]** und der Schaltfläche **[!UICONTROL Tour wiedergeben]** in der Titelleiste.

Um die Tour jederzeit neu zu starten, klicken Sie auf das Informationssymbol ![Tour-Informationen](assets/insights-tour-information.png) in der Titelleiste.

Die Tour beginnt nicht, wenn Sie das Insights-Dashboard über einen Link in einem Szenario öffnen. Weitere Informationen finden Sie unter [Öffnen des Insights-Dashboards von einem Szenario aus](#open-the-insights-dashboard-from-a-scenario) in diesem Artikel.

## Nach Szenarien und Teams anhand der ID suchen

In den Widgets **[!UICONTROL Organisationsvorgänge]** und **[!UICONTROL Top-Szenarien nach Vorgängen]** stimmen die Felder **[!UICONTROL Szenario]** und **[!UICONTROL Team]** in Bezug auf die ID und den Namen überein. Jede Option zeigt ihre ID unter dem Namen an, z. B. „ID 123“.

* In den Listen werden die ersten 500 Szenarien und die ersten 200 Teams geladen. Wenn Sie eine ID eingeben, die sich nicht in der geladenen Liste befindet, sucht Fusion diese nach kurzer Verzögerung automatisch.
* Wenn Sie ein Szenario löschen, wird auch das Team gelöscht, das automatisch für dieses Szenario ausgefüllt wurde.

>[!NOTE]
>
>Der Szenariofilter im Ausführungsprotokoll stimmt nicht mit der ID überein.

## Verwenden des dunklen Modus

Das Insights-Dashboard und seine Widgets folgen automatisch Ihrer Einstellung für den Dunkelmodus. Wenn Sie die Einstellung ändern, wird die Seite sofort aktualisiert, ohne dass sie neu geladen wird, und der aktuelle Status bleibt erhalten. Der Lichtmodus bleibt unverändert.

## Zugriff auf Leistungs-Widgets

Das Widget **[!UICONTROL Leistung]** wird nur Benutzern angezeigt, die über eine der folgenden Berechtigungen verfügen:

* Organisation in der aktiven Organisation bearbeiten
* Organisationsansicht auf der Admin-Seite

Das Widget ist auf der Seite und im Bedienfeld **[!UICONTROL Anpassen]** für andere Benutzer ausgeblendet. Wenn Benutzenden später Zugriff gewährt wird, kehrt das Widget an seiner gespeicherten Position zurück. Das direkte Öffnen der Insights-URL umgeht diese Prüfung nicht.

## Filtern und Speichern von Ausführungen im Ausführungsprotokoll

Verwenden Sie das Ausführungsprotokoll, um Szenario-Ausführungen zu finden, bei denen ein Fehler aufgetreten ist oder in Ihrer Organisation eine Warnung zurückgegeben wurde, und reaktivieren Sie alle Szenarien, die nach wiederholten Fehlern automatisch deaktiviert wurden.

1. Filtern Sie im Ausführungsprotokoll Ausführungen nach einem der folgenden Kriterien:

   * [!UICONTROL Team]
   * [!UICONTROL Szenario]
   * [!UICONTROL Ausführungstyp]
   * [!UICONTROL Datumsbereich]
   * [!UICONTROL Deaktivierungsstatus]
   * [!UICONTROL Fehlermeldung]

   Bei den meisten Filtern können Sie festlegen, dass nur die ausgewählten Werte oder alles außer ihnen übereinstimmen sollen.

1. Klicken Sie auf eine Ausführung, um weitere Details zu ihrem Fehler anzuzeigen.
1. Um eine Klartext-Erklärung eines Fehlers zu erhalten, bewegen Sie den Mauszeiger über die fehlgeschlagene Ausführung und klicken Sie auf **[!UICONTROL Erläutern]**. Weitere Informationen finden Sie unter [Szenariofehler mit KI erklären](/help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md).
1. Um ein oder mehrere Szenarien, die nach wiederholten Fehlern automatisch deaktiviert wurden, erneut zu aktivieren, wählen Sie die Ausführungen aus und klicken Sie dann auf **Aktivieren**.

   >[!NOTE]
   >
   >Untersuchen Sie vor der Reaktivierung eines Szenarios die Ursache der Fehler, z. B. abgelaufene Anmeldeinformationen oder ein Connector-Problem, damit das Szenario nicht sofort wieder fehlschlägt.
