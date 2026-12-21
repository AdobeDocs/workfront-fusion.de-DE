---
title: Veeva Vault-Module
description: In einem Adobe Workfront Fusion-Szenario können Sie Workflows automatisieren, die Veeva Vault verwenden, und sie mit mehreren Anwendungen und Services von Drittanbietern verbinden.
author: Becky
feature: Workfront Fusion
exl-id: 2ef967b6-0a69-4801-8574-5f17c9ce991d
TQID: 'https://experienceleague.adobe.com/pZThAMSHKt13YUQ3F3MABQiBmxH374XDZBRHElGj05s'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '4612'
ht-degree: 13%
---
# Veeva Vault-Module

In einem Adobe Workfront Fusion-Szenario können Sie Workflows automatisieren, die Veeva Vault verwenden, und sie mit mehreren Anwendungen und Services von Drittanbietern verbinden.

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
   <p>Wenn Ihre Organisation über ein Workfront Select- oder Prime-Paket ohne Workfront Automation and Integration verfügt, muss Ihre Organisation Adobe Workfront Fusion erwerben.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Informationen zu Adobe Workfront Fusion-Lizenzen finden Sie unter [Adobe Workfront Fusion-Lizenzen](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Voraussetzungen

Um Veeva Vault-Module verwenden zu können, benötigen Sie ein Veeva Vault-Konto.

## Erstellen und Verwalten von Veeva Vault-Verbindungen {#connect-veeva-vault-to-workfront-fusion}

Sie können direkt aus einem Veeva Vault-Modul heraus eine Verbindung zu Ihrem Veeva Vault-Konto herstellen. Sie können die Verbindung bearbeiten, nachdem Sie sie erstellt haben.

* [Verbinden von mit Veeva Vault mithilfe eines Benutzernamens und Kennworts](#connect-to-veeva-vault-using-a-username-and-password)
* [Verbinden mit Veeva Vault mithilfe der OAuth2-Authentifizierung](#connect-to-veeva-vault-using-oauth2-authentication)
* [Veeva Vault-Verbindung bearbeiten](#edit-a-veeva-vault-connection)

Beim Erstellen einer Verbindung können Sie auswählen, ob ein Kennwort oder eine OAuth2-Authentifizierung verwendet werden soll. Es gibt zwei OAuth2-Verbindungstypen. Eine verwendet den Grant-Typ „Client-Anmeldeinformationen“ und die andere den Grant-Typ „Autorisierungs-Code“.

### Verbinden von mit Veeva Vault mithilfe eines Benutzernamens und Kennworts

1. Klicken Sie in einem beliebigen Veeva-Vault-Modul auf **Hinzufügen** neben dem Feld Verbindung .
1. Wählen Sie im Feld **Verbindungstyp** `Veeva Username Password` aus.
1. Füllen Sie die folgenden Felder aus.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">Verbindungsname</td> 
       <td> <p>Geben Sie einen Namen für die Verbindung ein.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">Benutzername</td>
        <td>
          <p>Geben Sie den Benutzernamen für das Veeva Vault-Konto ein.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Kennwort</td>
        <td>
          <p>Geben Sie das Passwort für das Veeva Vault-Konto ein.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">Vault-DNS</td> 
       <td>Geben Sie Ihr Veeva Vault-DNS (Domain-Name) ein.</p><p>Um Ihr Veeva Vault-DNS zu finden, überprüfen Sie die URL, die Sie für den Zugriff auf Veeva Vault verwenden.</p>In der URL <code>https://my-dns.veevavault.com</code> lautet der DNS beispielsweise <code>my-dns</code>. Sie müssen nicht die gesamte URL eingeben.</td> 
      </tr> 
     </tbody> 
    </table>

1. Klicken Sie auf **[!UICONTROL Fortsetzen]**, um die Verbindung zu erstellen und zum Modul zurückzukehren.

### Verbinden mit Veeva Vault mithilfe der OAuth2-Authentifizierung

Es gibt zwei OAuth2-Verbindungstypen für Veeva Vault. Select : Der Verbindungstyp, der Ihren Authentifizierungsanforderungen entspricht:

* `Veeva Oauth 2`: Verwendet den Grant-Typ „Client-Anmeldeinformationen“.
* `Veeva Oauth 2 (authorization code)`: Verwendet den Gewährungstyp des Autorisierungs-Codes.

Die Felder sind für beide Verbindungstypen gleich.

1. Klicken Sie in einem beliebigen Veeva-Vault-Modul auf **Hinzufügen** neben dem Feld Verbindung .
1. Wählen Sie im Feld **Verbindungstyp** `Veeva Oauth 2` oder `Veeva Oauth 2 (authorization code)` aus.
1. Füllen Sie die folgenden Felder aus.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">Verbindungsname</td> 
       <td> <p>Geben Sie einen Namen für die Verbindung ein.</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Autorisierungsserveranbieter</td> 
       <td> <p>Select : Der Anbieter, den Sie für diese Authentifizierung verwenden möchten.</p> 
       <p><b>HINWEIS:</b> Der Veeva Vault verwendet Azure AD-Client-Anmeldeinformationen, wenn Azure als Autorisierungs-Server-Anbieter ausgewählt ist.</p>
       </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Ping-Host</td> 
       <td> <p>Wenn Sie PingFederate verwenden, geben Sie den Ping-Host ein.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">Umfang</td>
        <td>
          <p>Geben Sie den Bereich für diese Verbindung ein. Der Bereich muss als <code>{Application ID URI}/.default</code> formatiert sein. Der Anwendungs-ID-URI muss zu der Ressource oder dem Programm gehören, die bzw. das die Berechtigungen bereitstellt.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Mandantenkennung</td>
        <td>
          <p>Wenn Sie die Azure AD/Microsoft Entra ID für Ihren Autorisierungs-Server-Anbieter verwenden, geben Sie die Mandanten-ID für diese Verbindung ein.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Client-ID</td>
        <td>
          <p>Geben Sie die Client-ID für die Veeva Vault-Anwendung ein, die diese Verbindung verwenden wird.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Client-Geheimnis</td>
        <td>
          <p>Geben Sie das Client-Geheimnis für die Veeva Vault-Anwendung ein, die diese Verbindung verwenden wird.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Profil-ID</td>
        <td>
          <p>Geben Sie die ID Ihres OAuth2/Open ID Connect-Profils ein.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">Vault-DNS</td> 
       <td>Geben Sie Ihr Veeva Vault-DNS (Domain-Name) ein.</p><p>Um Ihr Veeva Vault-DNS zu finden, überprüfen Sie die URL, die Sie für den Zugriff auf Veeva Vault verwenden.</p>In der URL <code>https://my-dns.veevavault.com</code> lautet der DNS beispielsweise <code>my-dns.veevavault.com</code>. </td> 
      </tr> 
      <tr>
        <td role="rowheader">Ihre Sitzungsablaufzeit in Minuten</td>
        <td>
          <p>Geben Sie die Ablaufzeit Ihrer Sitzung in Minuten ein.</p>
        </td>
      </tr>
     </tbody> 
    </table>

1. Klicken Sie auf **[!UICONTROL Fortsetzen]**, um die Verbindung zu erstellen und zum Modul zurückzukehren.


### Veeva Vault-Verbindung bearbeiten

Sie können die Einstellungen einer vorhandenen Veeva Vault-Verbindung ändern, ohne eine neue Verbindung zu erstellen. Ihre Szenarien verwenden dieselbe Verbindung.

| Verbindungstyp | Felder, die Sie bearbeiten können | Wie die neuen Werte überprüft werden |
| --- | --- | --- |
| Veeva Benutzername und Kennwort | Benutzername, Kennwort, Vault-DNS | Melden Sie sich mit den neuen Werten bei Vault an. Es wird kein Anmeldefenster geöffnet. |
| Veeva OAuth 2 | Client-ID, Client-Geheimnis, Profil-ID, Vault-DNS. Erweitert: Sitzungsablaufzeit (Minuten) | Fordert eine neue Sitzung mit den neuen Werten an. Es wird kein Anmeldefenster geöffnet. |
| Veeva OAuth 2 (Autorisierungs-Code) | Client-ID, Client-Geheimnis, Profil-ID, Vault-DNS. Erweitert: Sitzungsablaufzeit (Minuten) | Öffnet ein Anmeldefenster, in dem Sie sich mit den neuen Einstellungen bei Ihrem Identitätsanbieter anmelden. |

>[!NOTE]
>
>Die Felder Veeva Password und Veeva Client Secret sind im Bearbeitungsformular immer leer. Sie müssen sie erneut eingeben, auch wenn Sie etwas Anderes ändern.

Die Schritte zum Bearbeiten einer Verbindung finden Sie unter [Bearbeiten einer Verbindung](/help/workfront-fusion/create-scenarios/connect-to-apps/manage-connections.md#edit-a-connection) im Artikel Verbindungen verwalten.

## Veeva Vault-Module und ihre Felder

Beim Konfigurieren von Veeva Vault-Modulen zeigt Workfront Fusion die unten aufgeführten Felder an. Darüber hinaus können abhängig von Faktoren wie Ihrer Zugriffsebene in der App oder dem Service zusätzliche Veeva-Vault-Felder angezeigt werden. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Zuordnen von Informationen zwischen Modulen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Dokument](#document)
* [Objekt](#object)
* [Multi-Datei-Extraktion](#multi-file-extract)
* [Laden mehrerer Dateien](#multi-file-load)
* [Datei-Staging](#file-staging)
* [Sonstiges](#other)

### Dokument

* [Ein einzelnes Dokument erstellen](#create-a-single-document)
* [Einzelne Dokumentbeziehung erstellen](#create-a-single-document-relationship)
* [Erstellen mehrerer Anmerkungen](#create-multiple-annotations)
* [Mehrere Dokumente erstellen](#create-multiple-documents)
* [Erstellen mehrerer Dokumentbeziehungen](#create-multiple-document-relationships)
* [Ein einzelnes Dokument löschen](#delete-a-single-document)
* [Löschen einer einzelnen Dokumentbeziehung](#delete-a-single-document-relationship)
* [Mehrere Anmerkungen löschen](#delete-multiple-annotations)
* [Löschen mehrerer Dokumentbeziehungen](#delete-multiple-document-relationships)
* [Datei herunterladen](#download-file)
* [Dokumente exportieren](#export-documents)
* [Ein einzelnes Dokument abrufen](#get-a-single-document)
* [Dokumentanmerkungen abrufen](#get-document-annotations)
* [Abrufen von Dokumentbeziehungen](#get-document-relationships)
* [Benutzeraktion initiieren](#initiate-user-action)
* [Dokumente auflisten](#list-documents)
* [Ergebnisse des Dokumentexports abrufen](#retrieve-document-export-results)
* [Einzelnes Dokument aktualisieren](#update-a-single-document)
* [Mehrere Anmerkungen aktualisieren](#update-multiple-annotations)
* [Mehrere Dokumente aktualisieren](#update-multiple-documents)

#### Ein einzelnes Dokument erstellen

Dieses Modul erstellt ein einzelnes Dokument, einen einzelnen Binder oder eine einzelne Vorlage.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob ein Dokument, ein Binder oder eine Vorlage erstellt werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Select-Felder</p> </td> 
   <td> <p>Select erstellt die Felder, für die Sie Daten eingeben möchten, und gibt diese Daten in die Felder ein.</td> 
  </tr> 
 </tbody> 
</table>

#### Einzelne Dokumentbeziehung erstellen

Dieses Aktionsmodul erstellt eine Beziehung zwischen zwei Dokumenten

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dokument-ID</p> </td> 
   <td> <p>Geben Sie die ID des Dokuments ein, von dem die Beziehung ausgehen soll, oder mappen Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Version</p> </td> 
   <td> <p>Select erstellen oder die ID der Version zuordnen, für die Sie eine Beziehung erstellen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Zieldokument-ID</p> </td> 
   <td> <p>Geben Sie die ID des Dokuments ein, auf das die Beziehung verweist.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Target-Hauptversion</p> </td> 
   <td> <p>Geben Sie die Hauptversion des Zieldokuments ein. Das ist die Zahl vor dem Punkt.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Nebenversion der Zielversion</p> </td> 
   <td> <p>Geben Sie die Hauptversion des Zieldokuments ein. Das ist die Zahl nach dem Punkt.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Beziehungstyp</p> </td> 
   <td> <p>Geben Sie den Typ der Beziehung ein, die Sie erstellen möchten, oder ordnen Sie ihn zu.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Erstellen mehrerer Anmerkungen

Mit diesem Aktionsmodul können Sie bis zu 500 Anmerkungen erstellen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Anmerkungen</p> </td> 
   <td> <p>Klicken Sie für jede Anmerkung, die Sie hinzufügen möchten, auf <b>Element hinzufügen</b> und füllen Sie die Daten aus, die in <a href="#annotation-fields" class="MCXref xref">Anmerkungsfeldern</a> in diesem Artikel beschrieben sind.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### Anmerkungsfelder

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Anmerkungstyp </td> 
   <td> <p>Select : Der Typ der Anmerkung, die Sie erstellen möchten.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Geben Sie den Typ der Ortsmarke ein, den Sie für diese Anmerkung verwenden möchten, oder ordnen Sie ihn zu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Seitennummer</p> </td> 
   <td> <p>Geben Sie die Seitenzahl der Seite ein, auf der diese Anmerkung angezeigt werden soll, oder mappen Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>X-Koordinate</p> </td> 
   <td> <p>Geben Sie die X-Koordinate der Ortsmarke ein oder mappen Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Y-Koordinate</p> </td> 
   <td> <p>Geben Sie die Y-Koordinate der Ortsmarke ein oder mappen Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Breite</p> </td> 
   <td> <p>Geben Sie die Breite der Ortsmarke ein oder mappen Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Höhe</p> </td> 
   <td> <p>Geben Sie die Höhe der Ortsmarke ein oder kartieren Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Stil</p> </td> 
   <td> <p>Geben Sie den Stil der Ortsmarke ein oder mappen Sie ihn.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Referenz</p> </td> 
   <td> <p>Mit einem Verweis kann die Anmerkung auf eine externe Quelle verweisen. Klicken Sie für jeden Verweis, den Sie der Anmerkung hinzufügen möchten, auf <b>Element hinzufügen</b> und geben Sie den Typ, die Dokumentversions-ID und eine Anmerkung des Verweises ein.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Select-Felder</p> </td> 
   <td> <p>Select erstellt die Felder, für die Sie Werte angeben möchten, und gibt dann die Werte in die einzelnen Felder ein. Die verfügbaren Felder hängen vom Anmerkungstyp ab.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Mehrere Dokumente erstellen

Dieses Modul erstellt mehrere Dokumente oder Vorlagen mithilfe einer CSV-Datei.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob Vorlagen oder Dokumente erstellt werden sollen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Dateidaten</p> </td> 
   <td> <p>Ordnen Sie die CSV-Datei zu, die zum Erstellen der Dokumente verwendet wird.</td> 
  </tr> 
 </tbody> 
</table>

#### Erstellen mehrerer Dokumentbeziehungen

Dieses Aktionsmodul konfiguriert mehrere Dokumentbeziehungen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Eingabetyp</p> </td> 
   <td> <p>Select : Die Art der Eingabe, die Sie zum Erstellen dieser Beziehungen bereitstellen.</p> <ul><li>CSV</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dateidaten</p> </td> 
   <td> <p>Wenn Sie eine CSV-Datei verwenden, geben Sie die CSV-Dateidaten ein oder ordnen Sie sie zu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Beziehungsdaten</p> </td> 
   <td> <p>Wenn Sie JSON verwenden, klicken Sie für jede Beziehung, die Sie hinzufügen möchten, auf <b>Element hinzufügen</b> und füllen Sie die Daten aus, die in <a href="#relationship-fields" class="MCXref xref">Beziehungsfeldern</a> in diesem Artikel beschrieben sind.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### Beziehungsfelder

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Source-Dokument-ID </td> 
   <td> <p>Geben Sie die ID des Dokuments ein, von dem die Beziehung ausgehen soll, oder mappen Sie sie.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Source-Hauptversion</p> </td> 
   <td> <p>Geben Sie die Hauptversion des Quelldokuments ein. Das ist die Zahl vor dem Punkt.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Source-Nebenversion</p> </td> 
   <td> <p>Geben Sie die Hauptversion des Quelldokuments ein. Das ist die Zahl nach dem Punkt.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Zieldokument-ID</p> </td> 
   <td> <p>Geben Sie die ID des Dokuments ein, auf das die Beziehung verweist.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Target-Hauptversion</p> </td> 
   <td> <p>Geben Sie die Hauptversion des Zieldokuments ein. Das ist die Zahl vor dem Punkt.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Nebenversion der Zielversion</p> </td> 
   <td> <p>Geben Sie die Hauptversion des Zieldokuments ein. Das ist die Zahl nach dem Punkt.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Beziehungstyp</p> </td> 
   <td> <p>Geben Sie den Typ der Beziehung ein, die Sie erstellen möchten, oder ordnen Sie ihn zu.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Ein einzelnes Dokument löschen

Dieses Modul löscht ein einzelnes Dokument, einen Binder oder eine Vorlage.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob ein Dokument, ein Binder oder eine Vorlage gelöscht werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokument-ID/Binder-ID/Vorlagenname</p> </td> 
   <td> <p>Select : Das Element, das Sie löschen möchten.</td> 
  </tr> 
 </tbody> 
</table>

#### Löschen einer einzelnen Dokumentbeziehung

Dieses Aktionsmodul löscht eine Beziehung aus einem Dokument

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dokument-ID</p> </td> 
   <td> <p>Geben Sie die ID des Quelldokuments für die Beziehung ein, die Sie löschen möchten, oder ordnen Sie sie zu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Version</p> </td> 
   <td> <p>Select erstellen oder die ID der Version zuordnen, für die Sie eine Beziehung löschen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Beziehungs-ID</p> </td> 
   <td> <p>Geben Sie die ID der Beziehung ein, die Sie löschen möchten, oder mappen Sie sie.</td> 
  </tr> 
 </tbody> 
</table>

#### Mehrere Anmerkungen löschen

Dieses Aktionsmodul löscht Anmerkungen. Der Benutzer muss über die Berechtigung zum Löschen von Anmerkungen in Veeva Vault verfügen. Sie können bis zu 500 Anmerkungen löschen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Anmerkungen</p> </td> 
   <td> <p>Klicken Sie für jede Anmerkung, die Sie löschen möchten, auf <b>Element hinzufügen</b> und geben Sie die folgenden Felder ein.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID</p> </td> 
   <td> <p>Geben Sie die ID der Anmerkung ein, die Sie löschen möchten, oder mappen Sie sie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokumentversions-ID</p> </td> 
   <td> <p>Geben Sie die Versionsnummer des Dokuments ein, das die Anmerkung enthält, die Sie löschen möchten, oder ordnen Sie sie zu.</td> 
  </tr> 
 </tbody> 
</table>

#### Löschen mehrerer Dokumentbeziehungen

Dieses Aktionsmodul löscht Beziehungen aus mehreren Dokumenten

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Eingabetyp</p> </td> 
   <td> <p>Select : Die Art der Eingabe, die Sie zum Löschen dieser Beziehungen bereitstellen.</p> <ul><li>CSV</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dateidaten</p> </td> 
   <td> <p>Wenn Sie eine CSV-Datei verwenden, geben Sie die CSV-Dateidaten ein oder ordnen Sie sie zu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Beziehungsdaten</p> </td> 
   <td> <p>Wenn Sie JSON verwenden, klicken Sie für jede Beziehung, die Sie hinzufügen möchten, auf <b>Element hinzufügen</b> und geben Sie die Beziehungs-ID ein.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Herunterladen der Datei

Dieses Modul lädt ein Dokument, eine Dokumentversion oder eine Vorlage aus Veeva Vault herunter.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Ob Sie ein Dokument oder eine Vorlage herunterladen möchten.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Download-Typ</p> </td> 
   <td> <p>Select Gibt an, ob Sie ein Dokument oder eine Dokumentversion herunterladen möchten.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokument-ID/Vorlagenname</p> </td> 
   <td> <p>Geben Sie die ID des Dokuments oder den Namen der Vorlage, die Sie herunterladen möchten, ein oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokument auschecken</p> </td> 
   <td> <p>Wenn Sie ein Dokument herunterladen, aktivieren Sie diese Option, um das Dokument vor dem Herunterladen auszuchecken.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Version</p> </td> 
   <td> <p>Wenn Sie eine Dokumentversion herunterladen, wählen Sie die herunterzuladende Version aus.</td> 
  </tr> 
 </tbody> 
</table>

#### Dokumente exportieren

Dieses Modul exportiert von Ihnen angegebene Dokumente, einschließlich Quellen, Ausgabedarstellungen und Text.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob ein Dokument, ein Binder oder eine Vorlage gelöscht werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Quelle</p> </td> 
   <td> <p>Aktivieren Sie diese Option, um Quelldateien in den Export einzuschließen.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Ausgabedarstellungen</p> </td> 
   <td> <p>Aktivieren Sie diese Option, um Ausgabedarstellungsdateien in den Export einzuschließen.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Alle Versionen</p> </td> 
   <td> <p>Aktivieren Sie diese Option, um alle Versionen der Dokumentdateien in den Export einzubeziehen.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Text</p> </td> 
   <td> <p>Aktivieren Sie diese Option, um Quelldokumenttext in den Export einzuschließen.</p></td> 
  </tr> 
 </tbody> 
</table>

#### Ein einzelnes Dokument abrufen

Dieses Modul ruft Metadaten für ein einzelnes Dokument, einen Binder oder eine Vorlage ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob Daten für ein Dokument, einen Binder oder eine Vorlage abgerufen werden sollen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokument-ID/Binder-ID/Vorlagenname</p> </td> 
   <td> <p>Select : Die Felder, für die Sie Daten abrufen möchten.</td> 
  </tr> 
 </tbody> 
</table>

#### Dokumentanmerkungen abrufen

Dieses Modul ruft Anmerkungen aus einer bestimmten Dokumentversion ab. Sie können alle Anmerkungen abrufen oder nur bestimmte Anmerkungstypen abrufen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dokument-ID</p> </td> 
   <td> <p>Select oder ordnen Sie das Dokument zu, für das Sie Anmerkungen abrufen möchten. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Version</p> </td> 
   <td> <p>Select erstellen oder die ID der Version zuordnen, für die Sie Anmerkungen abrufen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl der zurückgegebenen Anmerkungen</td> 
   <td>Geben Sie die maximale Anzahl von Anmerkungen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie sie zu.</td> 
  </tr> 
 </tbody> 
</table>

#### Abrufen von Dokumentbeziehungen

Dieses Modul ruft alle Beziehungen für ein Dokument ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dokument-ID</p> </td> 
   <td> <p>Select oder ordnen Sie das Dokument zu, für das Sie Beziehungen abrufen möchten. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Version</p> </td> 
   <td> <p>Select erstellen oder die ID der Version zuordnen, für die Sie Beziehungen abrufen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Beziehungen</td> 
   <td>Geben Sie die maximale Anzahl von Beziehungen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder mappen Sie sie.</td> 
  </tr> 
 </tbody> 
</table>

#### Benutzeraktion initiieren

Dieses Modul initiiert Aktionen für Dokumente und Binder, z. B. das Senden eines Dokuments zur Überprüfung oder das Ändern seines Status.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob eine Aktion für ein Dokument oder einen Binder ausgeführt werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokument/Binder</p> </td> 
   <td> <p>Select : Das Dokument oder der Binder, für das bzw. den Sie die Aktion ausführen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Dokumentversion/-binderversion</p> </td> 
   <td> <p>Select : Das Dokument oder der Binder, für das bzw. den Sie die Aktion ausführen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Aktion</p> </td> 
   <td> <p>Select : Die Aktion, die mit dem Dokument oder dem Binder ausgeführt werden soll.</td> 
  </tr> 
 </tbody> 
</table>

#### Dokumente auflisten

Dieses Modul listet alle Dokumente des ausgewählten Typs auf.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob Dokumente, Ordner oder Vorlagen aufgelistet werden sollen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Ergebnissen</td> 
   <td>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</td> 
  </tr> 
 </tbody> 
</table>

#### Ergebnisse des Dokumentexports abrufen

Dieses Modul gibt die Ergebnisse eines zuvor angeforderten Dokumentexports zurück.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Auftrags-ID</p> </td> 
   <td> <p>Geben Sie die ID des Auftrags ein, für den Sie Ergebnisse zurückgeben möchten, oder mappen Sie sie. </p> </td> 
  </tr> 
  </tbody> 
</table>

#### Mehrere Anmerkungen aktualisieren

Dieses Aktionsmodul aktualisiert bis zu 500 Anmerkungen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Anmerkungen</p> </td> 
   <td> <p>Klicken Sie für jede Anmerkung, die Sie aktualisieren möchten, auf <b>Element hinzufügen</b> und füllen Sie die Daten aus, die in <a href="#annotation-fields" class="MCXref xref">Anmerkungsfeldern</a> in diesem Artikel beschrieben sind.</p> </td> 
  </tr> 
  </tbody> 
</table>

#### Mehrere Dokumente aktualisieren

Dieses Modul aktualisiert mehrere Dokumente oder Vorlagen mithilfe einer CSV-Datei.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Ob Sie Vorlagen oder Dokumente erstellen möchten</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Dateidaten</p> </td> 
   <td> <p>Ordnen Sie die CSV-Datei zu, die zum Erstellen der Dokumente verwendet wird.</td> 
  </tr> 
 </tbody> 
</table>

#### Einzelnes Dokument aktualisieren

Dieses Modul aktualisiert ein einzelnes Dokument, einen Binder oder eine Vorlage.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Gibt an, ob ein Dokument, eine Dokumentversion, ein Binder oder eine Vorlage erstellt werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID/Name</p> </td> 
   <td> <p>Wenn Sie eine Vorlage aktualisieren, geben Sie einen neuen Namen für die Vorlage ein.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Name der neuen Vorlage</p> </td> 
   <td> <p>Geben Sie die ID oder den Namen des Objekts ein, das Sie aktualisieren möchten, oder ordnen Sie sie zu.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader">  <p>Select-Felder</p> </td> 
   <td> <p>Select erstellt die Felder, für die Sie Daten eingeben möchten, und gibt diese Daten in die Felder ein.</td> 
  </tr> 
 </tbody> 
</table>

### Objekt

* [Erstellen eines einzelnen Objektdatensatzes](#create-a-single-object-record)
* [Löschen eines einzelnen Objektdatensatzes](#delete-a-single-object-record)
* [Abrufen eines einzelnen Objekts](#get-a-single-object)
* [Auflisten von Objekten und Datensätzen](#list-objects-records)
* [Aktualisieren eines einzelnen Objektdatensatzes](#update-a-single-object-record)

#### Erstellen eines einzelnen Objektdatensatzes

Dieses Modul erstellt, kopiert oder tief kopiert einen einzelnen Objektdatensatz.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select : Gibt an, ob ein Datensatz erstellt oder kopiert oder ob ein Datensatz tief kopiert werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Migrationsmodus</td> 
   <td>Wenn Sie einen Datensatz erstellen oder kopieren, aktivieren Sie diese Option, um Objektdatensätze nicht im Anfangszustand und mit minimaler Validierung zu erstellen oder zu aktualisieren, inaktive Datensätze zu erstellen und standardmäßige und systemverwaltete Felder wie <code>createdby_v</code> festzulegen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Keine Trigger</td> 
   <td>Wenn auf „true“ gesetzt und der Migrationsmodus aktiviert ist, umgeht das Modul alle System-, Standard-, benutzerdefinierten SDK-Trigger und Aktions-Trigger.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektname</td> 
   <td>Geben Sie den Wert des Feldes __v) des Objektnamens ein oder ordnen Sie ihn zu, z. B. <code>product__v</code>, <code>country__v</code> oder <code>custom_object__c</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintrags-ID</td> 
   <td>Wenn Sie einen Datensatz tief kopieren, wählen Sie den zu kopierenden Datensatz aus.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Datensatzfelder</td> 
   <td>Wenn Sie einen Datensatz tief kopieren, wählen Sie die Felder aus, für die Sie Werte angeben möchten, und geben Sie diese Werte an.</td> 
  </tr> 
 </tbody> 
</table>

#### Löschen eines einzelnen Objektdatensatzes

Dieses Modul löscht oder kaskadiert einen einzelnen Objektdatensatz. Durch das kaskadierende Löschen eines Datensatzes werden der Datensatz und alle untergeordneten Objekte gelöscht.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select - Gibt an, ob ein Datensatz gelöscht oder kaskadierend gelöscht werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektname</td> 
   <td>Select : Das Objekt, das Sie löschen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintrags-ID</td> 
   <td>Select : Die ID des Datensatzes, den Sie löschen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Externe ID</td> 
   <td>Anstelle der Datensatz-ID können Sie diese benutzerdefinierte externe Dokument-ID verwenden.</td> 
  </tr> 
 </tbody> 
</table>

#### Abrufen eines einzelnen Objekts

Dieses Modul ruft Metadaten ab, die für einen bestimmten Objektdatensatz in Ihrem Tresor konfiguriert sind.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektname</td> 
   <td>Select : Das Objekt, für das Sie Metadaten abrufen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintrags-ID</td> 
   <td>Select : Die ID des Datensatzes, für den Sie Metadaten abrufen möchten.</td> 
  </tr> 
 </tbody> 
</table>

#### Auflisten von Objekten und Datensätzen

Dieses Modul ruft alle Vault-Objekte im authentifizierten Vault ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Lokalisierte Kennzeichnungen abrufen</p> </td> 
   <td> <p>Select Ja, um lokalisierte (übersetzte) Zeichenfolgen für die Objektfelder label und label_plural abzurufen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Ergebnissen</td> 
   <td>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</td> 
  </tr> 
 </tbody> 
</table>

<!--#### Update a single object record-->

Dieses Modul aktualisiert Felder in einem vorhandenen Objektdatensatz.

Dieses Modul erstellt, kopiert oder tief kopiert einen einzelnen Objektdatensatz.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select : Gibt an, ob ein Datensatz erstellt oder kopiert oder ob ein Datensatz tief kopiert werden soll.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Migrationsmodus</td> 
   <td>Aktivieren Sie diese Option, um Objektdatensätze in einem nicht anfänglichen Status und mit minimaler Validierung zu erstellen oder zu aktualisieren, inaktive Datensätze zu erstellen und standardmäßige und systemverwaltete Felder wie <code>createdby_v</code> festzulegen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Keine Trigger</td> 
   <td>Wenn der Migrationsmodus aktiviert ist, können Sie diese Option aktivieren, um alle System-, Standard-, benutzerdefinierten SDK-Trigger und Aktions-Trigger zu umgehen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektname</td> 
   <td>Geben Sie den Wert des Feldes __v) des Objektnamens ein oder ordnen Sie ihn zu, z. B. <code>product__v</code>, <code>country__v</code> oder <code>custom_object__c</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintrags-ID</td> 
   <td>Select : Die ID des zu aktualisierenden Datensatzes.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Land</td> 
   <td>Lebenszyklusstatus des Datensatzes angeben, wenn <code>X-VaultAPI-MigrationMode</code> auf „true“ gesetzt ist.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Statuslabel</td> 
   <td>Geben Sie den Lebenszyklusstatustyp des Datensatzes an, wenn <code>X-VaultAPI-MigrationMode</code> auf „true“ gesetzt ist. Verwenden Sie das Format <code>base:object_lifecycle:</code>, gefolgt vom Objektstatustyp.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Datensatzfelder</td> 
   <td>Wenn Sie einen Datensatz tief kopieren, wählen Sie die Felder aus, für die Sie Werte angeben möchten, und geben Sie diese Werte an.</td> 
  </tr> 
 </tbody> 
</table>

### Multi-Datei-Extraktion

* [Mehrere Dateien extrahieren](#extract-multiple-files)
* [Abrufen von Extraktergebnissen](#retrieve-extract-results)

#### Mehrere Dateien extrahieren

Dieses Aktionsmodul erstellt einen Ladevorgang zum Extrahieren einer oder mehrerer Datendateien.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Datendateien</td> 
   <td>Klicken Sie für jede Datei, die Sie extrahieren möchten, auf <b>Element hinzufügen</b> und geben Sie Folgendes ein:
   <ul>
   <li>Objekttyp</li>
   <li>VQL-Kriterien (Optional): Um den Datensatz so zu filtern, dass er nur Dateien enthält, die bestimmte Kriterien erfüllen, geben Sie die Kriterien in Vault Query Language (VQL) ein.</li>
   </ul>
    </td> 
  </tr> 
 </tbody> 
</table>

#### Abrufen von Extraktergebnissen

Dieses Aktionsmodul ruft Ergebnisse einer angegebenen Extraktionsanfrage ab.



<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Auftrags-ID</p> </td> 
   <td> <p>Geben Sie den Auftrag ein, für den Sie Ergebnisse abrufen möchten, oder ordnen Sie ihn zu. Sie können dies über das Modul Datendateien extrahieren zuordnen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Aufgaben ID</td> 
   <td> <p>Geben Sie die Aufgabe ein, für die Sie Ergebnisse abrufen möchten, oder ordnen Sie sie zu. Sie können dies über das Modul Datendateien extrahieren zuordnen.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Laden mehrerer Dateien

* [Mehrere Dateien laden](#load-multiple-files)
* [Abrufen von Protokollergebnissen](#retrieve-log-results)

#### Mehrere Dateien laden

Dieses Modul erstellt einen Ladevorgang und lädt einen Satz von Datendateien.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Datei</td> 
   <td>Geben Sie den Dateipfad der CSV-Datei ein, die für diesen Auftrag verwendet werden soll, oder ordnen Sie ihn zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Bestellung</td> 
   <td>Geben Sie die Reihenfolge für die Dateiliste ein oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Keine Trigger</td> 
   <td>Select Ja, um Datensatz- oder Dokument-Trigger zu umgehen.</td> 
  </tr> 
 </tbody> 
</table>

#### Abrufen von Protokollergebnissen

Dieses Aktionsmodul ruft ein Protokoll der Ergebnisse des Ladevorgangs ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Auftrags-ID</p> </td> 
   <td> <p>Geben Sie den Auftrag ein, für den Sie Ergebnisse abrufen möchten, oder ordnen Sie ihn zu. Sie können dies über das Modul Datendateien laden zuordnen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Aufgaben ID</td> 
   <td> <p>Geben Sie die Aufgabe ein, für die Sie Ergebnisse abrufen möchten, oder ordnen Sie sie zu. Sie können dies über das Modul Datendateien laden zuordnen.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Typ</td> 
   <td> <p>Select Ob Sie erfolgreiche oder fehlgeschlagene Aufträge abrufen möchten.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Datei-Staging

#### Elemente unter dem Pfad auflisten

Dieses Modul gibt eine Liste von Dateien und Ordnern für den angegebenen Pfad zurück.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Persönlichen Ordner auswählen</td> 
   <td>Select : Der Basisordner, in dem Elemente aufgelistet werden sollen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Bestellung</td> 
   <td>Geben Sie die Reihenfolge für die Dateiliste ein oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Keine Trigger</td> 
   <td>Select Ja, um Datensatz- oder Dokument-Trigger zu umgehen.</td> 
  </tr> 
 </tbody> 
</table>

### Sonstiges

* [Erstellen eines benutzerdefinierten API-Aufrufs](#make-a-custom-api-call)
* [Erstellen eines benutzerdefinierten API-Aufrufs (veraltet)](#make-a-custom-api-call-legacy)
* [Erstellen einer VQL-Abfrage](#make-a-vql-query)
* [Protokolle lesen](#read-logs)

#### Erstellen eines benutzerdefinierten API-Aufrufs

Dieses Aktionsmodul führt einen benutzerdefinierten Aufruf an die Veeva Vault-API durch. Es unterstützt mehrere Anfragetexttypen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung</td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Geben Sie einen Pfad relativ zu <code>baseurl/api/v</code> ein.  Beispiel: <code>/objects/documents</code>. <code>baseurl/api/v/</code> nicht einschließen, da sie bereits eingeschlossen ist.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Methode</td> 
   <td> <p>Wählen Sie die HTTP-Anfragemethode aus, die Sie zum Konfigurieren des API-Aufrufs benötigen. Weitere Informationen finden Sie unter <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP-Anfragemethoden</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Header</td> 
   <td> <p>Fügen Sie die Header der Anfrage in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Beispiel: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion fügt die Autorisierungskopfzeilen für Sie hinzu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Abfragezeichenfolge</td> 
   <td> <p>Fügen Sie die Abfrage für den API-Aufruf in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Beispiel: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Texttyp</td> 
   <td> <p>Select : Der Texttyp, den Sie mit der Anfrage senden möchten:</p>
     <ul>
       <li><code>urlencoded</code></li>
       <li><code>multipart_form_data</code></li>
       <li><code>raw</code></li>
       <li><code>binary</code></li>
     </ul>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Inhalt anfordern</td> 
   <td> <p>Wenn Sie einen rohen oder binären Texttyp verwenden, geben Sie den Textinhalt für den API-Aufruf ein oder ordnen Sie ihn zu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Felder</td> 
   <td> <p>Wenn Sie einen urlencodierten oder mehrteiligen Formulardatentext oder einen binären Nachrichtentext für jedes Feld verwenden, für das Sie Daten hinzufügen möchten, klicken Sie auf <b>Element hinzufügen</b> und geben Sie den Schlüssel und den Wert des Felds ein.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Erstellen eines benutzerdefinierten API-Aufrufs (veraltet)

Dieses Aktionsmodul führt einen benutzerdefinierten Aufruf an die Veeva Vault-API durch. Dieses Modul unterstützt nur den Typ `raw` Hauptteil. Um andere Textkörpertypen zu verwenden, verwenden Sie das Modul [Benutzerdefinierten API-Aufruf durchführen](#make-a-custom-api-call).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung</td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Geben Sie einen Pfad relativ zu <code>baseurl/api/v</code> ein.  Beispiel: <code>/objects/documents</code>. <code>baseurl/api/v/</code> nicht einschließen, da sie bereits eingeschlossen ist.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Methode</td> 
   <td> <p>Wählen Sie die HTTP-Anfragemethode aus, die Sie zum Konfigurieren des API-Aufrufs benötigen. Weitere Informationen finden Sie unter <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP-Anfragemethoden</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Header</td> 
   <td> <p>Fügen Sie die Header der Anfrage in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Beispiel: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion fügt die Autorisierungskopfzeilen für Sie hinzu.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Abfragezeichenfolge</td> 
   <td> <p>Fügen Sie die Abfrage für den API-Aufruf in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Beispiel: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Textkörper</td> 
   <td> <p>Fügen Sie den Textinhalt für den API-Aufruf in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Hinweis:  <p>Wenn Sie bedingte Anweisungen wie <code>if</code> in Ihrem JSON-Objekt verwenden, setzen Sie die Anführungszeichen außerhalb der bedingten Anweisung.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

#### Erstellen einer VQL-Abfrage

Dieses Modul führt eine Abfrage mit Vault Query Language (VQL) durch.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Typ</p> </td> 
   <td> <p>Select Ob Sie Vorlagen oder Dokumente erstellen möchten</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Dateidaten</p> </td> 
   <td> <p>Ordnen Sie die CSV-Datei zu, die zum Erstellen der Dokumente verwendet wird.</td> 
  </tr> 
 </tbody> 
</table>

#### Protokolle lesen

Dieses Modul gibt Daten aus Audit-Protokollen zurück

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Verbindung </td> 
   <td> <p>Anweisungen zum Verbinden Ihres Veeva Vault-Kontos mit Workfront Fusion finden Sie unter <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Verbinden von Veeva Vault mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Prüfungstyp</p> </td> 
   <td> <p>Select : Der Audittyp, für den Sie Daten abrufen möchten.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Startdatum</p> </td> 
   <td> <p>Geben Sie das Startdatum für die Audits ein, die Sie abrufen möchten, oder ordnen Sie es zu.</p><p>Eine Liste der unterstützten Datums- und Uhrzeitformate finden Sie unter <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Erzwungene Typumwandlung</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Enddatum</p> </td> 
   <td> <p>Geben Sie das Enddatum für die Audits ein, die Sie abrufen möchten, oder ordnen Sie es zu.</p><p>Eine Liste der unterstützten Datums- und Uhrzeitformate finden Sie unter <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Erzwungene Typumwandlung</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Ergebnis-URL </p> </td> 
   <td> <p>Select CSV, wenn Sie eine URL zum Herunterladen einer CSV-Datei des Ergebnisses abrufen möchten.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Ergebnissen</td> 
   <td>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</td> 
  </tr> 
 </tbody> 
</table>
