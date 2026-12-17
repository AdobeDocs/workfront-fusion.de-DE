---
title: Analyzer in Acrobat-Modulen
description: In einem Adobe Workfront Fusion-Szenario können Sie Dokumente in Analyzer in Acrobat hochladen, nach verarbeiteten Dokumenten suchen und die daraus extrahierten strukturierten Einblicke abrufen.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 30%
---
# [!DNL Analyzer in Acrobat]-Module

In einem Adobe Workfront Fusion-Szenario können Sie Dokumente in [!DNL Analyzer in Acrobat] hochladen, nach verarbeiteten Dokumenten suchen und die daraus extrahierten strukturierten Einblicke abrufen.

[!DNL Analyzer in Acrobat] verarbeitet Dokumente (PDF, DOC und DOCX) und extrahiert daraus strukturierte, überprüfbare Erkenntnisse. Sie können die extrahierten Werte verwenden, um Workflows zu automatisieren. Sie können beispielsweise ein Formular aus einem Vertrag ausfüllen, der an eine Anfrage angehängt ist.

Anweisungen zum Erstellen eines Szenarios finden Sie in den Artikeln unter [Erstellen von Szenarios: Artikelindex](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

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

Um [!DNL Analyzer in Acrobat]-Module verwenden zu können, müssen Sie über ein technisches Konto in der Adobe Developer Console verfügen. Ein technisches Konto verwendet die OAuth-Server-zu-Server-Authentifizierung, sodass die Verbindung nicht von der Anmeldung eines einzelnen Benutzers abhängig ist.

Um ein technisches Konto zu erstellen, benötigen Sie Entwicklerzugriff oder Sie müssen Systemadministrator für Ihr Unternehmen sein.

Anweisungen zum Erstellen eines technischen Kontos finden Sie unter [Übersicht über die Adobe Acrobat Analyzer-REST-API](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer) in der Adobe Acrobat Sign-Entwicklerdokumentation.

Zum Hochladen von Dokumenten muss die Verbindung im Namen eines Benutzers agieren. Dieser Benutzer muss sich im selben Konto wie das technische Konto befinden und für dieses Konto auf die Zulassungsliste gesetzt werden. Informationen zur Zulassungsauflistung von Benutzenden finden Sie unter „Aktivieren des X-In-Behalf-of-Zugriffs“ in der [Übersicht über die Adobe Acrobat Analyzer REST-API](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer).

## Verbinden von [!DNL Analyzer in Acrobat] mit Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

Um eine Verbindung zu [!DNL Analyzer in Acrobat] herzustellen, benötigen Sie die Client-ID, das Client-Geheimnis und Bereiche aus den OAuth-Server-zu-Server-Anmeldedaten in Ihrem Adobe Developer Console-Projekt. Weitere Informationen finden Sie unter [Voraussetzungen](#prerequisites).

1. Klicken Sie in einem beliebigen [!DNL Analyzer in Acrobat]-Modul auf **[!UICONTROL Hinzufügen]** neben dem Feld **[!UICONTROL Verbindung]**.
1. Füllen Sie die folgenden Felder aus:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Verbindungsname]</td>
      <td>Geben Sie einen Namen für die Verbindung ein.</td>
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
      <td role="rowheader">[!UICONTROL Adobe IMS-Umgebung] (Erweitert)</td>
      <td>Select verwendet die Adobe IMS-Umgebung, die das Zugriffstoken für Ihre Anmeldeinformationen ausgibt. Der Standardwert ist <b>[!UICONTROL Production]</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL im Auftrag des Benutzers]</td>
      <td>
       <p>Geben Sie in der Form <code>email:{email}</code> oder <code>userid:{userGuid}</code> den Benutzer ein, für den diese Verbindung tätig ist.</p>
       <p>Dieses Feld ist erforderlich, um Dokumente hochzuladen. Sie ist für andere Vorgänge optional. Der Benutzer muss sich im selben Konto wie Ihr technisches Konto befinden und muss auf die Zulassungsliste gesetzt sein. Wenn Sie dieses Feld leer lassen, wird der Aufrufer aus dem Zugriffstoken übernommen.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-ID]</td>
      <td>Geben Sie die Client-ID aus Ihren Adobe Developer Console-Anmeldedaten ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td>
      <td>Geben Sie das Client-Geheimnis aus Ihren Adobe Developer Console-Anmeldedaten ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Bereiche]</td>
      <td>Geben Sie die kommagetrennten Bereiche aus Ihren Adobe Developer Console-Anmeldeinformationen ein. Die Standardeinstellung lautet <code>openid,AdobeID,additional_info.projectedProductContext</code>.</td>
     </tr>
    </tbody>
   </table>

1. Klicken Sie auf **[!UICONTROL Fortfahren]**, um die Verbindung zu erstellen, und kehren Sie zum Modul zurück.

## [!DNL Analyzer in Acrobat]-Module und ihre Felder

Beim Konfigurieren von [!DNL Analyzer in Acrobat]-Modulen werden in Workfront Fusion die unten aufgeführten Felder angezeigt. Darüber hinaus können abhängig von Faktoren wie Ihrer Zugriffsebene in der Anwendung oder im Service weitere [!DNL Analyzer in Acrobat]-Felder angezeigt werden. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Zuordnen von Informationen zwischen Modulen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Dokumente](#documents)
* [Attribute](#attributes)
* [Sonstiges](#other)

### Dokumente

* [Dokumente suchen](#find-documents)
* [Abrufen extrahierter Werte](#get-extracted-values)
* [Hochladen eines Dokuments](#upload-a-document)

#### [!UICONTROL Dokumente suchen]

Dieses Modul sucht Dokumente oder ruft deren Verarbeitungsstatus ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Analyzer in Acrobat]-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Analyzer in Acrobat mit Workfront Fusion verbinden</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Filterausdruck]</td>
   <td>Geben Sie einen Filterausdruck als [!DNL Analyzer in Acrobat] <code>FilterExpression</code>-Objekt ein oder ordnen Sie ihn zu. Das -Objekt unterstützt verschachtelte <code>andExpressions</code> oder <code>filter</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Beschränkung]</td>
   <td>Geben Sie die maximale Anzahl von Dokumenten ein, die das Modul bei jedem Ausführungszyklus des Szenarios zurückgeben soll, oder mappen Sie sie. Die Standardeinstellung lautet <code>10</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Dokument-IDs]</td>
   <td>Klicken Sie für jedes Dokument, das Sie suchen möchten, auf <b>Element hinzufügen</b> und geben Sie die Dokument-ID ein oder mappen Sie sie.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL -Sammlungs-ID]</td>
   <td>Geben Sie die ID der Sammlung ein, die die zu suchenden Dokumente enthält, oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connector-ID]</td>
   <td>Geben Sie die ID des Connectors ein, von dem die Dokumente stammen, oder mappen Sie sie.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Attribut-IDs]</td>
   <td>Klicken Sie für jedes Attribut, nach dem Sie die Dokumente filtern möchten, auf <b>Element hinzufügen</b> und geben Sie die ID des Attributs ein oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Status]</td>
   <td>Klicken Sie für jeden Verarbeitungsstatus, nach dem Sie die Dokumente filtern möchten, auf <b>Element hinzufügen</b> und wählen Sie den Status aus.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Extrahierte Werte abrufen]

Dieses Modul ruft Dokumentdetails und extrahierte Attributwerte ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Analyzer in Acrobat]-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Analyzer in Acrobat mit Workfront Fusion verbinden</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Dokument-ID]</td>
   <td>Geben Sie die ID des Dokuments ein, für das Sie die Details und extrahierten Werte abrufen möchten, oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL -Sammlungs-ID]</td>
   <td>Geben Sie die ID der Sammlung ein, die das Dokument enthält, oder ordnen Sie sie zu.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Dokument hochladen]

Dieses Modul lädt ein Dokument zur Verarbeitung in [!DNL Analyzer in Acrobat] hoch.

>[!NOTE]
>
>Zum Hochladen von Dokumenten ist das Feld **[!UICONTROL Benutzer im Auftrag]** in Ihrer Verbindung erforderlich.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Analyzer in Acrobat]-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Analyzer in Acrobat mit Workfront Fusion verbinden</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Quelldatei]</td>
   <td>Wählen Sie eine Quelldatei aus einem vorherigen Modul aus oder ordnen Sie den Namen und die Daten der Quelldatei zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL -Sammlungs-IDs]</td>
   <td>Klicken Sie für jede Sammlung, der Sie das Dokument hinzufügen möchten, auf <b>Element hinzufügen</b> und geben Sie die ID der Sammlung ein oder mappen Sie sie.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Attribute

* [Relevante Attribute suchen](#find-relevant-attributes)

#### [!UICONTROL Relevante Attribute suchen]

Dieses Modul ruft die für die Suche verfügbaren Attributgruppen ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Analyzer in Acrobat]-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Analyzer in Acrobat mit Workfront Fusion verbinden</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Includes]</td>
   <td>Klicken Sie für jede Attributquelle, die Sie in die Antwort aufnehmen möchten, auf <b>Element hinzufügen</b> und geben Sie die Quelle ein oder ordnen Sie sie zu. Wenn Sie keine hinzufügen, wird für das Modul standardmäßig <code>user</code> verwendet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>Klicken Sie für jedes zusätzliche Feld, das Sie in die Antwort aufnehmen möchten, auf <b>Element hinzufügen</b> und geben Sie das Feld ein oder ordnen Sie es zu. Wenn Sie keine hinzufügen, wird die Antwort nicht erweitert.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ausschließen]</td>
   <td>Klicken Sie für jeden Attributstatus, den Sie aus der Antwort ausschließen möchten, auf <b>Element hinzufügen</b> und geben Sie den Status ein oder ordnen Sie ihn zu. Wenn Sie keine hinzufügen, werden keine Attribute ausgeschlossen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL -Sammlungs-ID]</td>
   <td>Geben Sie die ID (UUID) einer Sammlung ein oder ordnen Sie sie zu, um die Attribute nach folgenden Kriterien zu filtern.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Sonstiges

* [Benutzerdefinierten API-Aufruf erstellen](#make-a-custom-api-call)

#### [!UICONTROL Benutzerdefinierten API-Aufruf durchführen]

Dieses Modul führt einen benutzerdefinierten API-Aufruf an die [!DNL Analyzer in Acrobat]-API Ihres Unternehmens durch.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Analyzer in Acrobat]-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Analyzer in Acrobat mit Workfront Fusion verbinden</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>Geben Sie einen Pfad relativ zu Ihrer [!DNL Analyzer in Acrobat]-Basis-URL ein.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Methode]</p> </td> 
   <td> <p>Wählen Sie die HTTP-Anfragemethode aus, die Sie zum Konfigurieren des API-Aufrufs benötigen. Weitere Informationen finden Sie unter <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP-Anfragemethoden</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Header]</td> 
   <td> <p>Fügen Sie die Header der Anfrage in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Beispiel: <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion fügt automatisch Autorisierungs-Header hinzu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Abfragezeichenfolge]</td> 
   <td> <p>Geben Sie die Abfragezeichenfolge der Anfrage ein. Klicken Sie für jedes Schlüssel/Wert-Paar auf <b>Element hinzufügen</b> und geben Sie den Schlüssel und den Wert ein.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Text]</td> 
   <td> <p>Fügen Sie den Textinhalt für den API-Aufruf in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Hinweis:  <p>Wenn Sie bedingte Anweisungen wie <code>if</code> in Ihrem JSON-Objekt verwenden, setzen Sie die Anführungszeichen außerhalb der bedingten Anweisung.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

