---
title: Adobe Journey Optimizer MCP-Module
description: Das Adobe Journey Optimizer MCP-Modul sendet eine Aufforderung in natürlicher Sprache an Adobe Journey Optimizer, wobei ein KI-Modell und die von Ihnen ausgewählten Tools verwendet werden.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 7%
---
# Adobe Journey Optimizer MCP-Module

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

In einem Adobe Workfront Fusion-Szenario können Sie das MCP-Modul von Adobe Journey Optimizer verwenden, um eine Aufforderung in natürlicher Sprache an Adobe Journey Optimizer zu senden. Ein KI-Modell führt die Anfrage nur mit den explizit ausgewählten Adobe Journey Optimizer-Tools aus. Sie können dann die Antwort und die Details der Ausführung späteren Schritten Ihres Szenarios zuordnen.

Der Connector stellt ein Modul bereit: **Benutzeraufforderung verarbeiten**. Es gibt kein separates Modul für jeden Adobe Journey Optimizer-Vorgang. Die verfügbaren Vorgänge hängen von den Tools ab, die der Connected Service bietet, den Tools, die Sie auswählen, und den Berechtigungen des technischen Kontos in Ihrer Verbindung.

Informationen zum Verbinden mit MCP-Servern für andere Anwendungen finden Sie unter [Hinzufügen einer KI-Eingabeaufforderung zu Ihrem Szenario](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md).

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

Um das Adobe Journey Optimizer MCP-Modul verwenden zu können, benötigen Sie Folgendes:

* Eine Adobe Journey Optimizer OAuth Server-zu-Server-Anmeldedaten von Adobe Developer Console. Ein Administrator, der die Client-ID, das Client-Geheimnis und die Bereiche der Berechtigung sicher bereitstellen kann, muss die Berechtigung genehmigen.
* Ein technisches Konto für diese Berechtigung mit dem Adobe Journey Optimizer-Produktprofil, der Rolle, der Sandbox und dem Zugriff auf Vorgänge, die die Tools, die Sie verwenden möchten, erfordern. <!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* Der genaue Name der Sandbox, in der ein von Ihnen ausgewähltes Tool einen erfordert.
* Eine separate Konfiguration für KI-Anbieter. Entweder konfiguriert Ihr Fusion-Administrator Adobe Managed AI oder Sie wählen einen LLM-Schlüssel für einen KI-Anbieter aus. Weitere Informationen finden Sie unter [KI-Anbieter](#ai-provider).
* Genehmigung Ihres Unternehmens, die Eingabeaufforderung, Tool-Informationen und Ergebnisse an den von Ihnen verwendeten KI-Provider zu senden und alle Vorgänge auszuführen, die die von Ihnen ausgewählten Tools ausführen.

Informationen zum Erstellen von Anmeldeinformationen finden Sie unter:

* [Erster Adobe Journey Optimizer-API-Aufruf](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Adobe Journey Optimizer-Authentifizierungsreferenz](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Adobe Journey Optimizer MCP mit Workfront Fusion verbinden {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

Sie können direkt aus dem Adobe Journey Optimizer MCP-Modul heraus eine Verbindung zu Adobe Journey Optimizer herstellen.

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
      <td>Geben Sie die Client-ID der Adobe Journey Optimizer OAuth Server-zu-Server-Anmeldedaten in der Adobe Developer Console ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td>
      <td>Geben Sie den geheimen Client-Schlüssel der Adobe Journey Optimizer OAuth Server-zu-Server-Anmeldedaten in der Adobe Developer Console ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Bereiche]</td>
      <td>Geben Sie die genauen Bereiche ein, die Adobe Developer Console für die Adobe Journey Optimizer OAuth Server-zu-Server-Anmeldedaten auflistet. Die Kommas oder Leerzeichen, die sie trennen, beibehalten. Geben Sie keine von Ihnen erstellten Bereiche, Bereiche aus einem anderen Produkt wie Customer Journey Analytics oder Benutzer-OAuth-Bereiche wie <code>openid</code> und <code>AdobeID</code> ein.</td>
     </tr>
    </tbody>
   </table>

1. Klicken Sie auf **[!UICONTROL Fortfahren]**, um die Verbindung zu erstellen, und kehren Sie zum Modul zurück.

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

Diese Verbindung verwendet keine Browser-Anmeldung. Sie geben in die Verbindung weder ein Zugriffs-Token noch ein Aktualisierungs-Token, einen Umleitungs-URI, eine Organisations-ID, eine benutzerdefinierte Server-Adresse oder eine Sandbox ein. Workfront Fusion verwendet die Berechtigung, um ein Zugriffstoken von Adobe IMS zu erhalten, und erneuert es, wenn es benötigt wird.

Wenn Sie die Verbindung erstellen, prüft Workfront Fusion, ob sie ein Token erhalten kann und ob sie eine Sitzung mit dem Adobe Journey Optimizer MCP-Service starten kann. Es führt kein Adobe Journey Optimizer-Tool aus und ruft keinen KI-Anbieter auf. Eine erfolgreiche Verbindung beweist nicht, dass das technische Konto berechtigt ist, ein bestimmtes Tool oder eine Sandbox zu verwenden.

>[!IMPORTANT]
>
>Fügen Sie in Eingabeaufforderungen, im Sandbox-Namensfeld, im Szenario-Eingabetext oder in Screenshots niemals Client-Geheimnisse, Zugriffs-Token oder Schlüssel des KI-Anbieters ein.

Nur die Server-zu-Server-Verbindung wird im Feld **[!UICONTROL Verbindung]** des Moduls angeboten. Benutzer-OAuth wird nicht angeboten.

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Adobe Journey Optimizer MCP-Modul und seine Felder

Wenn Sie das Adobe Journey Optimizer MCP-Modul konfigurieren, zeigt Workfront Fusion die unten aufgeführten Felder an. Darüber hinaus können abhängig von Faktoren wie Ihrer Zugriffsebene in der Anwendung oder im Service weitere Felder angezeigt werden. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Zuordnen von Informationen zwischen Modulen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Derzeit gibt es nur ein Modul im Adobe Journey Optimizer MCP-Connector. Die von Adobe Journey Optimizer bereitgestellten Vorgänge sind Tools, die von diesem Modul verwendet werden. Es handelt sich nicht um separate Module.

### Benutzeraufforderung verarbeiten

Dieses Modul sendet eine Aufforderung in natürlicher Sprache an Adobe Journey Optimizer und gibt die Antwort zurück. Ein KI-Modell verwendet die von Ihnen ausgewählten Tools, um die Anfrage auszuführen.

Dieses Modul ist nicht interaktiv. Es funktioniert nicht wie ein Chat, bei dem Sie aufgefordert werden, eine Aktion zu genehmigen, bevor sie ausgeführt wird. Wenn Ihr Geschäftsprozess eine Genehmigung erfordert, integrieren Sie die Genehmigung in Ihr Szenario, bevor das Modul Prozess an Benutzer gesendet wird.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td><p>Anweisungen zum Verbinden Ihres Adobe Journey Optimizer-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Verbinden von Adobe Journey Optimizer MCP mit Workfront Fusion</a> in diesem Artikel.</p><p>Wenn Sie eine Verbindung auswählen, lädt das Modul die Werkzeugfelder.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Sandbox-Name]</td>
   <td><p>Optional. Geben Sie den genauen Namen der Adobe Journey Optimizer-Sandbox ein, in der die Eingabeaufforderung verwendet werden soll, oder mappen Sie ihn. Dies ist ein Textfeld, keine Liste. Weitere Informationen finden Sie unter <a href="#sandbox-name" class="MCXref xref">Sandbox-Name</a> in diesem Artikel.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Schreibgeschützte Tools (Server-Hinweis)]</td>
   <td><p>Select kennzeichnet die Tools, die der Adobe Journey Optimizer MCP-Service als schreibgeschützt kennzeichnet und die die Eingabeaufforderung verwenden kann. Die Anzahl der verfügbaren Tools wird in der Feldbeschriftung angezeigt. Um alle auszuwählen, wählen Sie <b>[!UICONTROL Select all]</b> aus. Select bietet nur die Tools, die für die Eingabeaufforderung erforderlich sind. Die schreibgeschützte Beschriftung des Services ist ein Hinweis und keine Garantie dafür, dass ein Tool keine Daten ändern kann.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Schreib-Tools (Server-Hinweis)]</td>
   <td><p>Select : Die Tools, die die Eingabeaufforderung verwenden kann, um etwas zu ändern, z. B. um ein Element zu erstellen oder zu aktualisieren. Die Anzahl der verfügbaren Tools wird in der Feldbeschriftung angezeigt. Select verfügt nur dann über ein Schreib-Tool, wenn die gewünschte Aktion dies erfordert und Ihr Geschäftsprozess dies autorisiert.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools mit unbekannten Berechtigungen]</td>
   <td><p>Dieses Feld wird nur angezeigt, wenn der Adobe Journey Optimizer-MCP-Service Tools anbietet, die nicht als schreibgeschützt oder Schreib-Tools gekennzeichnet sind. Überprüfen Sie jedes Tool einzeln, bevor Sie es auswählen. Gehen Sie nicht davon aus, dass diese Tools schreibgeschützt sind.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Eingabeaufforderung eingeben]</td>
   <td><p>Geben Sie die Aufgabe ein, die die KI ausführen soll, oder mappen Sie sie. Die Eingabeaufforderung darf nicht leer sein. Es können bis zu 10.000 JavaScript-Zeichenfolgeneinheiten gezählt werden, bevor Leerzeichen am Anfang und Ende entfernt werden. Einige Charaktere, darunter einige Emojis, zählen als zwei Einheiten. Geben Sie die genaue Aufgabe, den Kontext, den die Aufgabe benötigt, und die gewünschte Aktion an.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM-Schlüssel] <i>(Optional, erweitert)</i></td>
   <td>
    <p>Select ist der Schlüssel für Ihren KI-Anbieter. Wenn Sie dieses Feld leer lassen, verwendet das Modul Adobe Managed AI , die Ihr Fusion-Administrator konfiguriert haben muss. Weitere Informationen finden Sie unter <a href="#ai-provider" class="MCXref xref">KI-Anbieter</a> in diesem Artikel.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### Tool-Auswahl {#tool-selection}

* Das KI-Modell kann nur die von Ihnen ausgewählten Tools verwenden. Wenn Sie keine Werkzeuge auswählen, verfügt das Modell über keine Werkzeuge. Das bedeutet nicht, dass alle Werkzeuge zulässig sind.
* Wenn Sie ein Tool in der Eingabeaufforderung erwähnen, wird es nicht aktiviert.
* Das Modul liest die Liste der Tools aus dem verbundenen Service, wenn Sie die Verbindung auswählen. Die angezeigten Tools können sich ändern. Wenn ein ausgewähltes Tool nicht mehr verfügbar ist oder in eine andere Gruppe verschoben wird, öffnen Sie das Modul erneut und wählen Sie die Tools erneut aus.
* Die schreibgeschützten, schreibgeschützten und unbekannten Gruppen spiegeln Beschriftungen aus dem Service wider. Sie stellen keine Autorisierungsentscheidung dar. Ein Tool in der schreibgeschützten Gruppe ist nicht als harmlos erwiesen.
* Die Eingabeaufforderung kann eine Aktion, z. B. zum Erstellen, Aktualisieren, Veröffentlichen, Aktivieren, Ausführen oder Löschen, nur anfordern, wenn Sie ein Tool ausgewählt haben, das dies tun kann. Das Modul fordert vor der Aktion nicht zur Bestätigung auf. Ein zulässiges Tool kann während des Szenarios ohne weiteren Genehmigungsschritt ausgeführt werden.
* Wählen Sie nicht jedes Werkzeug aus. Select ist der kleinste Satz, den die Eingabeaufforderung benötigt.
* Auch wenn Sie keine Tools auswählen, validiert das Modul die Verbindung und ruft den KI-Anbieter auf. Es handelt sich nicht um einen kostenlosen Test Ihrer Verbindung, und ein KI-Anbieter kann dafür Gebühren berechnen.

### Sandbox-Name {#sandbox-name}

Das Feld **[!UICONTROL Sandbox-Name]** gibt der Eingabeaufforderung eine einzelne Sandbox, in der sie arbeiten soll.

| Situation | Funktionsweise des Moduls |
| --- | --- |
| Sie geben einen Sandbox-Namen ein | Workfront Fusion sendet den Sandbox-Namen mit jeder Anfrage an den Adobe Journey Optimizer MCP-Service und weist das KI-Modell an, diesen Namen für die Sandbox-Argumente von Tools zu verwenden, die einen benötigen. |
| Lassen Sie das Feld leer | Workfront Fusion sendet keinen Sandbox-Namen. Das KI-Modell verwendet die genauen Sandbox-Namen, die Ihre Eingabeaufforderung angibt, wenn ein Tool einen erfordert. |
| Ein Tool erfordert eine Sandbox, und es wird keine bereitgestellt, oder der Name ist unklar | Das KI-Modell ruft dieses Tool nicht auf und in der Antwort wird nach dem genauen Sandbox-Namen gefragt. Das Modul wartet nicht auf eine Antwort. Fügen Sie den Sandbox-Namen dem Feld oder der Eingabeaufforderung hinzu und führen Sie das Szenario dann erneut aus. |
| Das Feld und die Eingabeaufforderung benennen verschiedene Sandboxes | Das KI-Modell wird angewiesen, den Sandbox-Namen aus dem Feld zu behalten. Vermeiden Sie Konflikte wie diese. |

Beachten Sie Folgendes:

* Geben Sie den genauen Sandbox-Namen ein, nicht dessen Titel oder ID. Der Name kann bis zu 256 Zeichen lang sein, bevor Leerzeichen am Anfang und Ende entfernt werden. Sie darf nur druckbare ASCII-Zeichen enthalten. Registerkarten, Zeilenumbrüche und andere Steuerzeichen sind nicht zulässig.
* Geben Sie nicht mehr als einen Sandbox-Namen in das Feld ein. Wenn Sie mit mehr als einer Sandbox arbeiten möchten, lassen Sie das Feld leer und benennen Sie in der Eingabeaufforderung jede Sandbox, sofern das ausgewählte Tool sie unterstützt.
* Nachdem Sie den Sandbox-Namen geändert haben, überprüfen Sie Ihre Toolauswahl.
* Durch die Eingabe eines Sandbox-Namens erhält das technische Konto nicht die Berechtigung, diese Sandbox zu verwenden. Außerdem wird nicht garantiert, dass das KI-Modell den Namen bei jedem Tool-Aufruf korrekt verwendet. Überprüfen Sie die Argumente, die das Tool in den Antwortdetails aufruft.
* Sandbox-Namen, die Sie in älteren Versionen der Verbindung oder des Moduls eingegeben haben, werden ignoriert.

### KI-Anbieter {#ai-provider}

Der KI-Anbieter, den das Modul verwendet, ist getrennt von Ihren Adobe Journey Optimizer-Anmeldeinformationen. Ihre Client-ID, Ihr Client-Geheimnis und Ihre Bereiche werden nicht beim KI-Anbieter authentifiziert, und ein LLM-Schlüssel erteilt dem technischen Konto keine Berechtigungen. Wenn der KI-Anbieter nicht konfiguriert ist, gibt das Modul einen Fehler zurück. Bei der Verarbeitung einer Eingabeaufforderung können Gebühren von Ihrem KI-Anbieter anfallen.

* **Adobe Managed AI:** Das Modul verwendet diesen Anbieter, wenn Sie das Feld **[!UICONTROL LLM-Schlüssel]** leer lassen. Ihr Fusion-Administrator konfiguriert es. Wenn der Administrator Adobe Managed AI nicht konfiguriert hat, funktioniert ein leerer LLM-Schlüssel nicht.
* **OpenAI oder Anthropic:** Select hat einen LLM-Schlüssel, der den Anbieter und seinen API-Schlüssel enthält.
* **Amazon Bedrock:** Select hat einen LLM-Schlüssel, der die Region, die Zugriffsschlüssel-ID und den geheimen Zugriffsschlüssel enthält.

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### Modulausgabe

Das Modul gibt seine Ergebnisse in der **[!UICONTROL Datenerfassung]** zurück:

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>Der Text der Antwort des KI-Modells. Eine Textantwort beweist nicht, dass der beschriebene Vorgang erfolgreich war.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Der Datensatz des Durchgangs: Sitzungs-ID, ursprüngliche Eingabeaufforderung, Startzeit, Endzeit, Gesamtdauer, Status, endgültige Antwort, die Tool-Aufrufe und die Anzahl der insgesamt erfolgreichen und fehlgeschlagenen Tool-Aufrufe.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>Ein Eintrag für jeden Tool-Aufruf: ID, Tool-Name, Client-Name, Argumente, Startzeit, Endzeit, Dauer, ob er erfolgreich war, seine Reihenfolge in der Sequenz und seine Ausgabe. Verwenden Sie diese Einträge, um zu überprüfen, welches Tool ausgeführt wurde und welche Argumente es verwendet hat.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>Die Ausführung verkürzt sich auf die Gesamtzahl der Tool-Aufrufe, erfolgreichen Aufrufe, fehlgeschlagenen Aufrufe, Verarbeitungszeit und Status.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Optional. Die von Workfront Fusion beobachtete KI-Modellnutzung: Status, Anzahl der Modellanfragen, Anfragen mit Nutzungsinformationen, Eingabe-Token, Ausgabe-Token, Gesamtzahl-Token und Cache-Lese- und Schreib-Eingabe-Token. Dies ist keine Rechnung und beinhaltet nicht die Nutzung durch Adobe Journey Optimizer. Fehlende Werte bedeuten, dass die Nutzung nicht gemeldet wurde. Ein Wert von null ist ein gemeldeter Wert.</td>
  </tr>
 </tbody>
</table>

Wenn die Ausführung fehlschlägt, kann das Modul einen Fehler anstelle der obigen Ausgabe zurückgeben. Überprüfen Sie die einzelnen Toolausgaben, Fehlermeldungen und den Status, bevor Sie sich auf die Antwort verlassen.

Eingabeaufforderungen, zugeordnete Werte, Tool-Argumente und Ergebnisse können vertrauliche Informationen enthalten. Geben Sie in Eingabeaufforderungen oder Beispielen keine echten Kundendatensätze oder Anmeldeinformationen an.

## Beispiele

Die folgenden Eingabeaufforderungen sind nur Beispiele. Ersetzen Sie jeden Platzhalter durch einen realen Wert, zu dessen Verwendung Sie berechtigt sind. Bevor Sie ein Beispiel verwenden, öffnen Sie das Modul und überprüfen Sie den tatsächlichen Namen und die Argumente jedes Tools, das Sie auswählen. Verlassen Sie sich nicht auf das Beispiel, um ein Tool auszuwählen.

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### Eine begrenzte Anzahl von Elementen abrufen

1. Select : Der Sandbox-Name im Feld **[!UICONTROL Sandbox-Name]**. Geben Sie beispielsweise `<EXACT_SANDBOX_NAME>` ein.
1. Select Only One Tool, ein bewährtes Adobe Journey Optimizer-Tool, in dem Journey aufgelistet sind.
1. Geben Sie in das Feld **[!UICONTROL Eingabeaufforderung eingeben]**:

   > Verwenden Sie nur das Tool für die ausgewählte Auflistung, um maximal fünf Journey-Einträge abzurufen und die tatsächlich zurückgegebenen Kennungen und Felder zusammenzufassen. Erstellen, aktualisieren, veröffentlichen, aktivieren, ausführen oder löschen Sie nichts. Wenn das Tool dies nicht tun kann oder die erforderliche Eingabe fehlt, rufen Sie es nicht auf und erklären Sie die Einschränkung. Zugriffsfehler melden, anstatt Datensätze neu zu erfinden.

Die Beschränkung von fünf Datensätzen und die Anweisung, nichts zu ändern, sind Anweisungen an das KI-Modell. Sie werden von Workfront Fusion nicht durchgesetzt. Was das Tool tun kann, hängt vom Tool und den Berechtigungen des technischen Kontos ab.

### Bereitstellen der Sandbox in der Eingabeaufforderung

Lassen Sie das Feld **[!UICONTROL Sandbox-Name]** leer, und geben Sie in der Eingabeaufforderung den Sandbox-Namen ein:

> Verwenden Sie in der Sandbox `<EXACT_SANDBOX_NAME>` nur das Tool für die ausgewählte Auflistung, um maximal fünf Journey-Datensätze abzurufen und die tatsächlich zurückgegebenen Kennungen und Felder zusammenzufassen. Ändern Sie nichts.

Ohne einen Sandbox-Namen im Feld sendet Workfront Fusion keinen Sandbox-Namen. Einige Tools erfordern möglicherweise mehr Anfragekontext, sodass dieser Ansatz nicht für jedes Tool funktioniert.

### Text ohne Verwendung von Adobe Journey Optimizer-Daten erklären

Select ohne Tools und geben Sie Folgendes ein:

> Erläutern Sie diesen Journey-Planungshinweis in drei Aufzählungspunkten: `<NON-SENSITIVE_TEXT>`. Verwenden Sie nur den hier bereitgestellten Text. Rufen Sie keine Adobe Journey Optimizer-Daten ab und ändern Sie sie nicht.

Das Modul verwendet weiterhin Ihren KI-Provider, was Kosten verursachen kann. In diesem Beispiel wird kein Zugriff auf Adobe Journey Optimizer angezeigt.

## Fehlerbehebung

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Das Modul oder die Server-zu-Server-Verbindung ist nicht verfügbar</td>
   <td>Der Connector ist in Ihrer Umgebung möglicherweise noch nicht verfügbar. Wenden Sie sich an Ihren Fusion-Administrator. Öffnen Sie das Modul erneut und wählen Sie die Verbindung erneut aus, um die Felder neu zu laden.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Verbindung kann nicht erstellt werden, da die Token-Anfrage fehlschlägt</td>
   <td>Bitten Sie Ihren Administrator, die Client-ID, das Client-Geheimnis und die genauen Bereiche zu überprüfen, die in der Adobe Developer Console-Liste für die Adobe Journey Optimizer-Anmeldeinformationen aufgeführt sind.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Token-Anfrage funktioniert, aber die Verbindungsprüfung schlägt fehl</td>
   <td>Ein Token allein reicht nicht aus. Überprüfen Sie mit Ihrem Administrator Ihren Netzwerkzugriff auf den Adobe Journey Optimizer MCP-Service und die Adobe Journey Optimizer-Berechtigungen des technischen Kontos.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Toolfelder werden nicht geladen</td>
   <td>Die Toolfelder werden erst geladen, nachdem die Verbindung validiert wurde und das Modul die verfügbaren Tools gefunden hat. Überprüfen Sie die Verbindung und die angezeigte Fehlermeldung.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein Fehler besagt, dass der Sandbox-Name ungültig ist</td>
   <td>Geben Sie den genauen Sandbox-Namen ein, nicht dessen Titel oder ID. Verwenden Sie nur druckbare ASCII-Zeichen ohne Registerkarten oder Zeilenumbrüche sowie maximal 256 Zeichen. Geben Sie nur einen Namen ein und ordnen Sie einen Wert zu, der Text ist.</td>
  </tr>
  <tr>
   <td role="rowheader">In der Antwort wird nach einer Sandbox oder einer anderen fehlenden Eingabe gefragt</td>
   <td>Fügen Sie den genauen Sandbox-Namen oder eine andere fehlende Eingabe in das Feld oder die Eingabeaufforderung ein und führen Sie das Szenario dann erneut aus. Das Modul kann während eines Durchgangs nicht auf eine Antwort warten.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein Fehler besagt, dass ein ausgewähltes Tool nicht mehr verfügbar ist</td>
   <td>Öffnen Sie das Modul erneut, überprüfen Sie die aktuelle Liste der Tools und wählen Sie das gewünschte Tool erneut aus. Das Modul wählt kein anderes Tool aus.</td>
  </tr>
  <tr>
   <td role="rowheader">Der Service gibt HTTP 401 oder 403 zurück</td>
   <td>Überprüfen Sie die Autorisierung des technischen Kontos und den Anfragekontext mit Ihrem Adobe Journey Optimizer-Administrator. Diese Fehler allein zeigen nicht an, welche Rolle fehlt, ob die Sandbox vorhanden ist oder ob ein anderer Bereich oder ein anderer Sandbox-Name das Problem beheben würde.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein Fehler besagt, dass die KI-Konfiguration fehlt</td>
   <td>Konfigurieren Sie einen LLM-Schlüssel für Ihren KI-Anbieter oder bitten Sie Ihren Fusion-Administrator, Adobe Managed AI zu konfigurieren. Ihre Adobe Journey Optimizer-Anmeldedaten sind keine Anmeldedaten für KI-Anbieter.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Ausgabe enthält keine Tool-Aufrufe</td>
   <td>Vergewissern Sie sich, dass Sie Werkzeuge ausgewählt haben. Wenn Sie Keine ausgewählt haben, verfügt das Modell über keine Werkzeuge. Das Modell hätte auch beschlossen, ein Tool nicht aufzurufen, z. B. weil der erforderliche Kontext fehlte. Eine Antwort ohne Tool-Aufrufe enthält keine Live Adobe Journey Optimizer-Daten.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Ausführung meldet einen Verarbeitungsfehler</td>
   <td>Überprüfen Sie den Status und die Tool-Ausgaben, bevor Sie das Szenario erneut ausführen. Das Modul versucht es nicht von alleine erneut, und möglicherweise wurde bereits vor dem Fehler ein Vorgang ausgeführt. Führen Sie ein Szenario nicht erneut aus, ohne zu prüfen, ob die ausgewählten Tools Daten ändern können.</td>
  </tr>
 </tbody>
</table>

## Einschränkungen

* Das Modul liest nur eine Seite der Werkzeugliste aus dem verbundenen Dienst. Wenn der Service seine Toolliste auf mehrere Seiten aufteilt, werden einige Tools möglicherweise nicht angezeigt.
* Die Ergebnisse werden durch ein KI-Modell generiert. Das -Modul garantiert nicht, dass das Modell Tools oder Argumente korrekt verwendet oder dass es innerhalb der Grenzen bleibt, die Sie in einer Eingabeaufforderung beschreiben.
* Das Modul garantiert kein schreibgeschütztes Verhalten, erzwingt die Sandbox-Argumente jedes Tool-Aufrufs oder umgeht Berechtigungen.
