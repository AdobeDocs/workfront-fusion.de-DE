---
title: Adobe Customer Journey Analytics MCP-Module
description: Mit den Adobe Customer Journey Analytics MCP-Modulen können Sie Analysedaten mithilfe von Eingabeaufforderungen in natürlicher Sprache abfragen und die Ergebnisse in Ihren Adobe Workfront Fusion-Szenarien verwenden.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 11%
---
# Adobe Customer Journey Analytics MCP-Module

Verwenden Sie Adobe Customer Journey Analytics MCP in Adobe Workfront Fusion, um Customer Journey Analytics (CJA) mit Eingabeaufforderungen in natürlicher Sprache abzufragen und die Ergebnisse in Ihren Szenarien zu verwenden. Sie können verfügbare Datenansichten, Metriken, Dimensionen und andere Komponenten ermitteln, Berichte ausführen und optional unterstützte Komponenten mithilfe von Tools erstellen oder aktualisieren, die Sie explizit auswählen.

Die App stellt eine Verbindung zu CJA her, indem sie Adobe IMS OAuth Server-zu-Server-Anmeldeinformationen verwendet. Die verfügbaren Daten und Vorgänge hängen von den CJA-Berechtigungen des technischen Kontos und den Tools ab, die Sie im Modul auswählen.

Ein KI-Anbieter verarbeitet die Eingabeaufforderung und wählt unter den von Ihnen zulässigen Tools aus. Die CJA-Anmeldeinformationen und die Anmeldeinformationen des KI-Anbieters sind getrennt.

Anweisungen zum Erstellen eines Szenarios finden Sie in den Artikeln unter [Erstellen von Szenarios: Artikelindex](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Informationen zu Modulen finden Sie in den Artikeln unter [Module: Artikelindex](/help/workfront-fusion/references/modules/modules-toc.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>Ein beliebiges Adobe Workfront Workflow- und Adobe Workfront Automation and Integration-Paket</p><p>Workfront Ultimate</p><p>Workfront Prime- und Select-Pakete bei zusätzlichem Kauf von Workfront Fusion.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront-Lizenzen</td> 
   <td> <p>Standard</p><p>Work oder höher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront Fusion-Lizenz</td> 
   <td>
   <p>Betriebsbasiert: Verfügbar für Organisationen mit betriebsbasierten Lizenzen</p>
   <p>Connector-basiert (veraltet): Workfront Fusion for Work Automation and Integration </p>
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

Informationen zu Adobe Workfront Fusion-Lizenzen finden Sie unter [Adobe Workfront Fusion-Lizenzen](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Voraussetzungen

* Zugriff auf die Customer Journey Analytics-Organisation und die Datenansichten, die Sie verwenden möchten.
* Ein Adobe Developer Console-Projekt mit OAuth-Server-zu-Server-Anmeldedaten und der Customer Journey Analytics-API.
* Das technische Konto, das einem entsprechenden CJA-API-Produktprofil zugewiesen ist.
* **Nur-Lese-Zugriff für MCP** zum Ermitteln von Komponenten und zum Ausführen von Berichten oder **Vollzugriff für MCP** für unterstützte Erstellungs- und Aktualisierungsvorgänge. Das technische Konto benötigt außerdem die zugrunde liegenden CJA-Berechtigungen für jede Aktion, die Sie anfordern.
* Einen KI-Anbieter, der über den LLM-Schlüssel des Moduls oder über die Adobe Managed AI-Konfiguration Ihres Fusion-Administrators konfiguriert wird.

Informationen zum Konfigurieren von Produktprofilen finden Sie unter [MCP-Berechtigungen](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) in der Adobe Analytics MCP-Dokumentation.

## Adobe Customer Journey Analytics MCP mit Workfront Fusion verbinden {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

1. Klicken Sie im Modul **[!UICONTROL Benutzeraufforderung verarbeiten]** neben dem Feld **[!UICONTROL Verbindung]** auf **[!UICONTROL Hinzufügen]**.
1. Füllen Sie die folgenden Felder aus:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Verbindungsname]</td>
      <td>Geben Sie einen Namen für die neue Verbindung ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Umgebung]</td>
      <td>Select Gibt an, ob Sie eine Verbindung zu einer Produktions- oder Nicht-Produktionsumgebung herstellen.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Typ]</td>
      <td>Wählen Sie aus, ob eine Verbindung zu einem Service-Konto oder einem persönlichen Konto hergestellt werden soll.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-ID]</td>
      <td>Geben Sie die Client-ID aus den Adobe Developer Console Server-zu-Server-Anmeldedaten ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td>
      <td>Geben Sie das Client-Geheimnis aus den Adobe Developer Console Server-zu-Server-Anmeldedaten ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS-Organisations-ID]</td>
      <td>Geben Sie die IMS-Organisations-ID ein, die mit der Berechtigung und der CJA-Organisation verknüpft ist, die Sie verwenden möchten.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Bereiche]</td>
      <td><p>Geben Sie die genaue Liste der Bereiche ein, die für die Server-zu-Server-Anmeldedaten in der Adobe Developer Console angezeigt werden. Kopieren Sie die Bereiche aus der Berechtigung. Verwenden Sie keine Bereiche aus einer alten OAuth-Benutzerintegration.</p><p>Das technische Konto benötigt ein CJA-API-Produktprofil mit MCP-Lesezugriff oder MCP-Vollzugriff zum Erstellen und Aktualisieren sowie die zugrunde liegenden CJA-Berechtigungen.</p></td>
     </tr>
    </tbody>
   </table>

1. Klicken Sie auf **[!UICONTROL Fortfahren]**, um die Verbindung zu erstellen, und kehren Sie zum Modul zurück.

Diese Verbindung verwendet keine Browser-Anmeldung. Sie müssen keinen Umleitungs-URI konfigurieren oder ein Aktualisierungs-Token angeben. Workfront Fusion erhält mithilfe der Anmeldedaten ein Zugriffstoken von Adobe IMS und verlängert es bei Bedarf.

Das Erstellen einer Verbindung überprüft die Authentifizierung und initialisiert die Verbindung zum MCP-Server. Es führt keinen Analytics-Bericht aus und ruft keinen KI-Anbieter auf. Eine erfolgreiche Verbindung beweist nicht, dass ein bestimmtes Tool oder eine bestimmte Datenansicht für das technische Konto autorisiert ist.

Fügen Sie in Eingabeaufforderungen, Szenarioeingabetext oder Screenshots niemals Client-Geheimnisse, Zugriffstoken oder Schlüssel des KI-Anbieters ein.

## Adobe Customer Journey Analytics MCP-Modul und seine Felder

Wenn Sie das Adobe Customer Journey Analytics MCP-Modul konfigurieren, zeigt Workfront Fusion die unten aufgeführten Felder an. Darüber hinaus können abhängig von Faktoren wie Ihrer Zugriffsebene in der Anwendung oder im Service weitere Felder angezeigt werden. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Zuordnen von Informationen zwischen Modulen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Derzeit gibt es nur ein Modul im Adobe Customer Journey Analytics MCP-Connector. Reporting- und Komponentenvorgänge sind Tools, die dieses Modul verwendet. Es handelt sich nicht um separate Module.

### Benutzeraufforderung verarbeiten

Dieses Modul sendet eine Aufforderung in natürlicher Sprache an Customer Journey Analytics und gibt die Antwort zurück. Ein KI-Modell verwendet die von Ihnen ausgewählten Tools, um die Anfrage auszuführen.

Dieses Modul ist nicht interaktiv. Es funktioniert nicht wie eine Chat-Sitzung, bei der Sie aufgefordert werden, einen Schreibvorgang zu genehmigen, bevor er ausgeführt wird. Wenn für Ihren Geschäftsprozess eine Genehmigung erforderlich ist, integrieren Sie die Genehmigung in Ihr Szenario, bevor Sie einen Schritt ausführen, in dem Sie Ihre Daten schreiben oder ändern können.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL LLM-Schlüssel] <i>(Optional, erweitert)</i></td>
   <td>
    <p>Select ist der Schlüssel für Ihren KI-Anbieter. Lassen Sie dieses Feld nur leer, wenn der Fusion-Administrator Adobe Managed AI konfiguriert hat.</p>
    <ul>
     <li><p><b>OpenAI oder Anthropic</b>: Ein Select-Schlüssel, der den Anbieter und den API-Schlüssel enthält. Die Modell- und Token-Einstellungen hängen von der Konfiguration des Schlüssels ab.</p></li>
     <li><p><b>Amazon Bedrock</b>: Select ist ein Schlüssel, der die Region, die Zugriffsschlüssel-ID und den geheimen Zugriffsschlüssel enthält.</p></li>
    </ul>
    <p>CJA-Anmeldeinformationen authentifizieren sich nicht beim KI-Anbieter. Wenn kein Anbieter konfiguriert ist, gibt das Modul einen Fehler zurück. Bei der Verarbeitung einer Eingabeaufforderung können Gebühren von Ihrem KI-Anbieter anfallen.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td><p>Anweisungen zum Verbinden Ihres Customer Journey Analytics-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Verbinden von Adobe Customer Journey Analytics MCP mit Workfront Fusion</a> in diesem Artikel.</p><p>Wenn Sie eine Verbindung auswählen, lädt das Modul die Werkzeugfelder.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Schreibgeschützte Tools (Server-Hinweis)]</td>
   <td><p>Select : Die schreibgeschützten Tools, die von der Eingabeaufforderung verwendet werden können. Die Anzahl der verfügbaren Tools wird in der Feldbeschriftung angezeigt. Um alle auszuwählen, wählen Sie **[!UICONTROL Select all]** aus.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Schreib-Tools (Server-Hinweis)]</td>
   <td><p>Select : Die Tools, mit denen die Eingabeaufforderung Änderungen vornehmen kann, z. B. eine Komponente erstellen oder aktualisieren. Select stellt nur die erforderlichen Tools bereit. Die Anzahl der verfügbaren Tools wird in der Feldbeschriftung angezeigt. Um alle auszuwählen, wählen Sie **[!UICONTROL Select all]** aus.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools mit unbekannten Berechtigungen]</td>
   <td><p>Dieses Feld wird nur angezeigt, wenn einige Tools keine erkannte schreibgeschützte Anmerkung haben. Überprüfen Sie diese Tools, bevor Sie sie aktivieren.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Eingabeaufforderung eingeben]</td>
   <td><p>Geben Sie die Frage oder den Vorgang ein, den die KI ausführen soll, oder mappen Sie sie. Die Eingabeaufforderung kann bis zu 10.000 JavaScript-Zeichenfolgeneinheiten enthalten. Einige Charaktere, darunter einige Emojis, zählen als zwei.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Datenansichts-ID]</td>
   <td><p>Optional. Geben Sie die ID einer Datenansicht ein oder mappen Sie sie. Das Modul weist das KI-Modell an, diese ID in den Tools zu verwenden, die sie benötigen. Dadurch wird nicht eingeschränkt, auf welche Daten die Verbindung zugreifen kann. Der Zugriff wird von CJA gesteuert.</p></td>
  </tr>
 </tbody>
</table>

#### Tool-Auswahl

* Das KI-Modell kann nur die von Ihnen ausgewählten Tools verwenden. Wenn Sie keine Werkzeuge auswählen, verfügt das Modell über keine Werkzeuge. Das bedeutet nicht, dass alle Werkzeuge zulässig sind.
* Wenn Sie ein Tool in der Eingabeaufforderung erwähnen, wird es nicht aktiviert.
* Die Werkzeugliste wird vom verbundenen Server geliefert. Wenn ein von Ihnen ausgewähltes Tool nicht mehr verfügbar ist oder Gruppen ändert, öffnen Sie das Modul erneut und aktualisieren Sie die Auswahl.
* Die Gruppen spiegeln Anmerkungen vom Server wider. Sie garantieren nicht, dass ein Tool harmlos oder autorisiert ist. Beispielsweise kann ein Tool wie `setDefaultSessionDataViewId` den persistenten Serverstatus ändern, auch wenn der Server ihn als schreibgeschützt klassifiziert. Wählen Sie sie nicht für das normale Reporting aus, es sei denn, Sie möchten diese Änderung.
* Um zu schreiben, fragen Sie in der Eingabeaufforderung explizit nach dem Vorgang und wählen Sie nur die erforderlichen Tools aus. CJA-Berechtigungen gelten weiterhin. Die Liste der von Ihnen ausgewählten Tools wird erzwungen. Anweisungen in der Eingabeaufforderung stellen keine gleichwertige Sicherheitsgrenze dar.

#### Datenansichten

Das Feld **[!UICONTROL Datenansichts-ID]** leitet das KI-Modell. Es schränkt nicht ein, welche Tools auf welche Datenansicht zugreifen können.

* Um mit einer Datenansicht zu arbeiten, geben Sie ihre ID in das Feld ein und identifizieren Sie die Datenansicht in der Eingabeaufforderung. Überprüfen Sie das Audit-Protokoll, um die tatsächlich verwendete ID zu überprüfen.
* Um mit mehreren Datenansichten zu arbeiten, identifizieren Sie sie in der Eingabeaufforderung und geben an, ob jede, nur die ersten oder eine bestimmte verarbeitet werden soll. Lassen Sie das Feld **[!UICONTROL Datenansichts-ID]** leer. Eine Liste von IDs allein sagt dem Modell nicht zuverlässig, dass es alle durchlaufen soll.
* Fügen Sie keine Gesamtwerte aus verschiedenen Datenansichten hinzu, es sei denn, Sie haben bestätigt, dass sie vergleichbar sind und sich nicht überschneiden.

#### Ausgabe

Das Modul gibt seine Ergebnisse in der **[!UICONTROL Datenerfassung]** zurück:

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>Die endgültige Antwort des KI-Modells in natürlicher Sprache. Es ist kein garantiertes Berichtsschema.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Details zur Ausführung, einschließlich Eingabeaufforderung, Sitzungskennung, Zeitpunkt und Tool-Aufrufe, wenn die Laufzeit sie meldet.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>Die aufgerufenen Tools geben mit ihren Argumenten, ihrer erfolgreichen Ausführung, ihrer Sequenz und ihrem Timing aus. Tool-Namen im Audit-Protokoll können ein Server-Präfix enthalten. Beispiel: <code>cja__runReport</code> entspricht <code>runReport</code> im Feld „Tool“.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>Zusammenfassungszahlen, Status und Verarbeitungszeit.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Optional. Die Anzahl der KI-Anfragen und Token, die die Laufzeit meldet. Dies ist keine CJA-Geschäftsmetrik oder Abrechnung. Die Zählungen können fehlen oder unvollständig sein.</td>
  </tr>
 </tbody>
</table>

Um die Ergebnisse eines Berichts zu überprüfen, schauen Sie sich die Tool-Aufrufe und ihre Ausgabe im Audit-Protokoll an, nicht nur die endgültige Antwort. Eine Antwort kann ohne Aufruf eines CJA-Tools erfolgreich sein.

Eine Null, die die Reporting-API zurückgibt, ist ein gültiges Ergebnis für diese Datenansicht, Metrik, Filter und diesen Zeitraum. Das bedeutet nicht, dass Ihr Unternehmen über keine Analysedaten verfügt. Fehlende Zeilen, nicht verfügbare Daten und Tool-Fehler sind keine Nullen.

Behandeln Sie Analytics-Ergebnisse und Audit-Trails als vertrauliche Daten und wenden Sie Ihre normalen Zugriffs-, Aufbewahrungs- und Freigabekontrollen an.

## Beispiele

Dies sind Beispielaufforderungen. Die Ergebnisse hängen von Ihren Berechtigungen und Daten ab. Ersetzen Sie die Platzhalter durch Werte, die Sie verwenden dürfen. Select verwendet die Tools, die für jedes Beispiel in den Toolfeldern aufgelistet sind, und lässt die Schreibwerkzeuge und die Tools mit unbekannter Berechtigung deaktiviert.

### Beispiel: Entdecken barrierefreier Datenansichten

Select das Tool `findDataViews` und verwenden Sie die folgende Eingabeaufforderung:

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### Beispiel: Metriken und Dimensionen entdecken

Select die Tools `findMetrics` und `findDimensions` und folgende Eingabeaufforderung verwenden:

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### Beispiel: Täglichen Bericht ausführen

Select die Tools `describeCja`, `findMetrics`, `findDimensions` und `runReport` und verwendet die folgende Eingabeaufforderung:

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

Verwenden Sie explizite Datumsangaben und einen Zeitraum, von dem Sie wissen, dass er Daten enthält.

## Fehlerbehebung

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Die Verbindung kann kein Adobe IMS-Token abrufen</td>
   <td>Überprüfen Sie die Client-ID, das Client-Geheimnis, die Bereiche und die Organisation. Kopieren Sie die Bereiche aus den Anmeldedaten in der Adobe Developer Console. Fügen Sie keine Anmeldeinformationen in Support-Threads ein.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein Autorisierungs- oder Berechtigungsfehler tritt auf</td>
   <td>Überprüfen Sie das Produktprofil des technischen Kontos, seinen MCP-Zugriff und die zugrunde liegende CJA-Berechtigung für die Aktion, die Sie angefordert haben. Nachdem Sie die Berechtigungen geändert haben, stellen Sie erneut eine Verbindung her, wie im Handbuch zu MCP-Berechtigungen für Adobe beschrieben.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Werkzeugfelder werden nicht geladen, oder ein ausgewähltes Werkzeug ist nicht mehr verfügbar</td>
   <td>Überprüfen Sie die Verbindung, öffnen Sie das Modul erneut und aktualisieren Sie Ihre Tool-Auswahl.</td>
  </tr>
  <tr>
   <td role="rowheader">Das -Modul gibt einen Fehler zurück, wonach Adobe Managed AI eine Gateway-URL und einen API-Schlüssel benötigt</td>
   <td>Bitten Sie Ihren Fusion-Administrator, Adobe Managed AI zu konfigurieren, oder wählen Sie einen unterstützten LLM-Schlüssel im Modul aus. Dies sind keine CJA-Anmeldeinformationen.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Antwort ist freundlich, hat aber keine CJA-Ergebnisse</td>
   <td>Überprüfen Sie das Audit-Protokoll. Select bietet nur die Tools, die für Ihre Anfrage erforderlich sind. Eine Begrüßung benötigt CJA nicht.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein Bericht ist erfolgreich, zeigt jedoch Nullen an.</td>
   <td>Vergleichen Sie dieselben Datenansichten, Metriken, Filter und Daten in CJA Workspace. Gehen Sie nicht davon aus, dass alle Ihre Daten leer sind.</td>
  </tr>
  <tr>
   <td role="rowheader">Es wird nur eine Datenansicht abgefragt, obwohl mehrere aufgelistet sind</td>
   <td>Weisen Sie die Eingabeaufforderung an, jede Datenansicht durchzugehen, und beschränken Sie den Umfang. Überprüfen Sie <code>dataViewId</code> jedes Tool-Aufrufs im Audit-Protokoll.</td>
  </tr>
  <tr>
   <td role="rowheader">Das Token läuft während der Eingabeaufforderung ab</td>
   <td>Überprüfen Sie das Audit-Protokoll und validieren Sie die Verbindung, bevor Sie es erneut versuchen. Das Modul gibt die Eingabeaufforderung nach einem 401-Fehler nicht automatisch wieder, und frühere Aufrufe haben möglicherweise bereits Daten geschrieben.</td>
  </tr>
 </tbody>
</table>

## Einschränkungen

* Das Modul liest eine Seite der Werkzeugliste vom Server. Wenn der Katalog des Servers mehr als eine Seite umfasst, werden Tools auf späteren Seiten möglicherweise nicht angezeigt.
* Die Tool-Ausführung hängt vom KI-Anbieter und -Modell, den Tool-Schemata, Ihren Berechtigungen und Ihren Daten ab. Die Anzahl der Tool-Aufrufe, die Zeit und die Token-Kosten variieren.
* Schreibworkflows werden automatisch ausgeführt. Workfront Fusion bietet keinen allgemeinen Genehmigungsschritt oder Rollback.

