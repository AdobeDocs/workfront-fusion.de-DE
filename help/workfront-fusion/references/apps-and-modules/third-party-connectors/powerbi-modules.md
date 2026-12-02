---
title: Power BI-Module
description: Adobe Workfront Fusion erfordert zusätzlich zu einer Adobe Workfront-Lizenz eine Adobe Workfront Fusion-Lizenz.
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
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
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 16%
---
# [!DNL Power BI] Module

[!DNL Power BI] ist ein Programm, mit dem Sie Daten visualisieren und Ihren Stakeholdern präsentieren können. Es kann Daten aus einer Vielzahl von Quellen aufnehmen.

>[!NOTE]
>
>Workfront Fusion ist keine Datenquelle. Workfront Fusion kann zwar Datenquellen erstellen und verwenden, speichert Ihre Daten jedoch nicht.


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

## Microsoft Power BI API-Informationen

Der Microsoft Power BI-Connector verwendet Folgendes:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Basis-URL</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API-Version</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">API-Tag</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## Verbinden von [!DNL Power BI] mit Workfront Fusion {#connect-power-bi-to-workfront-fusion}

* [Verbinden von Power BI mit Workfront Fusion über ein persönliches Konto](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [Verbinden von Power BI mit Workfront Fusion mithilfe eines Service-Prinzipals](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### Verbinden von Power BI mit Workfront Fusion über ein persönliches Konto

Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion mit einem persönlichen Konto finden Sie unter [Verbindung mit Adobe Workfront Fusion herstellen - Grundlegende Anweisungen](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md).

### Verbinden von Power BI mit Workfront Fusion mithilfe eines Service-Prinzipals

Sie können eine Verbindung erstellen, die einen Service-Prinzipal (eine Anwendungs-API-Verbindung) anstelle eines persönlichen Kontos verwendet. Dies ist nützlich, wenn die Verbindung als Anwendung oder Service-Identität und nicht als eine bestimmte Person ausgeführt werden soll. Dies kann nützlich sein, damit die Integration nicht unterbrochen wird, wenn diese Person beispielsweise das Unternehmen verlässt oder ihr Passwort ändert.

+++ Erweitern Sie , um Anweisungen zum Verbinden von Power BI mit Adobe Workfront Fusion mithilfe eines Service-Prinzipals anzuzeigen.

>[!IMPORTANT]
>
>Dieser Verbindungstyp ist für alle [!DNL Power BI] Module verfügbar, mit Ausnahme der Module in der Kategorie [Apps](#apps). Die Apps-Module unterstützen keine Authentifizierung von Service-Prinzipalen. Um sie zu verwenden, erstellen Sie eine Verbindung mit einem persönlichen Konto.

* [Voraussetzungen für das Verbinden von Power BI mit Workfront Fusion mithilfe eines Service-Prinzipals](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [Erstellen der App-Registrierung in der Microsoft Entra ID](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [Erstellen von Client-Geheimnissen](#create-a-client-secret-service-principal)
* [Erfassen von Verbindungsdetails](#collect-your-connection-details-service-principal)
* [Dem Service-Prinzipal Zugriff auf Power BI erteilen](#give-the-service-principal-access-to-power-bi)
* [Erstellen der Verbindung](#create-the-connection-service-principal)

#### Voraussetzungen für das Verbinden von Power BI mit Workfront Fusion mithilfe eines Service-Prinzipals

Um diese Verbindung zu erstellen, benötigen Sie Folgendes:

* **Globaler Administrator** oder **Anwendungsadministrator**-Zugriff in der Microsoft Entra ID, um die App zu registrieren. Wenn Sie nicht über diesen Zugriff verfügen, bitten Sie jemanden in Ihrem IT- oder Identitäts-Team, diesen Schritt für Sie auszuführen.
* Administratorzugriff auf Power BI, um dem Dienstprinzipal Zugriff auf Ihre Power BI-Inhalte zu gewähren. Häufig handelt es sich dabei um eine andere Person als die Person, die die Microsoft Entra ID verwaltet.

#### Erstellen der App-Registrierung in der Microsoft Entra ID (Service-Prinzipal) {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. Beim [!DNL Microsoft Entra] Admin Center anmelden.
1. Zu **[!UICONTROL App-Registrierungen]** > **[!UICONTROL Neue Registrierung]** wechseln.
1. Geben Sie der App einen klaren, erkennbaren Namen. Beispiel: `Workfront Fusion Power BI Integration`.
1. **[!UICONTROL Umleitungs-URI]** leer lassen. Für diese Verbindung muss sich niemand über einen Browser anmelden.
1. Select **[!UICONTROL Registrieren]**.
1. Fahren Sie mit dem [Erstellen eines Client-Geheimnisses](#create-a-client-secret-service-principal) fort.

#### Erstellen von Client-Geheimnissen {#create-a-client-secret-service-principal}

1. Navigieren Sie in Ihrer neuen App-Registrierung zu **[!UICONTROL Zertifikate und Geheimnisse]**.
1. Select **[!UICONTROL Neuer geheimer Client-Schlüssel]**, Beschreibung hinzufügen und Ablaufzeitraum auswählen.
1. Bestätigen Sie die Angaben mithilfe der Schaltfläche **[!UICONTROL Hinzufügen]**.
1. Kopieren Sie sofort den **[!UICONTROL Wert]** der geheimen Daten. Er wird nur einmal angezeigt. Wenn Sie die Seite verlassen möchten, bevor Sie sie kopieren, müssen Sie eine neue erstellen.
1. Fahren Sie fort, [Verbindungsdetails zu erfassen](#collect-your-connection-details-service-principal).

#### Erfassen der Verbindungsdetails (Service-Prinzipal) {#collect-your-connection-details-service-principal}

1. Beachten Sie auf der Seite **[!UICONTROL Übersicht]** zur App-Registrierung die folgenden Werte. Diese werden beim Erstellen der Verbindung im Modul eingegeben.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Mandanten-ID]</td>
      <td>Auf der Seite „Übersicht“ mit der Beschriftung <b>Verzeichnis (Mandant)-ID</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-ID]</td>
      <td>Auf der Seite „Überblick“ mit der Bezeichnung <b>Anwendungs-(Client-)ID</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td>
      <td>Der Wert, den Sie in <a href="#create-a-client-secret-service-principal" class="MCXref xref">Client-Geheimnis erstellen</a> kopiert haben.</td>
     </tr>
    </tbody>
   </table>

1. Fahren Sie fort, um dem Service-Prinzipal Zugriff auf Power BI zu gewähren[&#128279;](#give-the-service-principal-access-to-power-bi).

#### Dem Service-Prinzipal Zugriff auf Power BI erteilen

Durch die Registrierung der App in der Microsoft Entra ID wird nur deren Identität erstellt. Sie gewährt der App noch keinen Zugriff auf Ihre [!DNL Power BI]-Daten. Sie gewähren diesen Zugriff in [!DNL Power BI].

Anweisungen hierzu finden Sie in der Dokumentation zu Power BI.

#### Erstellen der Verbindung {#create-the-connection-service-principal}

1. Klicken Sie in einem [!DNL Power BI]-Modul neben dem Feld [!UICONTROL Verbindung] auf **[!UICONTROL Hinzufügen]**, um das Feld **[!UICONTROL Verbindung erstellen]** zu öffnen.
1. Wählen Sie im Feld [!UICONTROL Verbindungstyp] **[!UICONTROL Microsoft Power BI (Anwendungs-API)]**.
1. Füllen Sie die folgenden Felder aus:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Verbindungsname]</td>
      <td>Geben Sie einen Namen für die Verbindung ein, die Sie erstellen.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Mandanten-ID]</td>
      <td>Geben Sie die <b>Verzeichnis-(Mandanten-)ID</b> auf der Übersichtsseite der App-Registrierung ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-ID]</td>
      <td>Geben Sie die <b>Anwendungs-(Client-)ID</b> auf der Seite Übersicht der App-Registrierung ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td>
      <td>Geben Sie den Wert des Client-Geheimnisses ein, den Sie in <a href="#create-a-client-secret-service-principal" class="MCXref xref">Erstellen eines Client-Geheimnisses</a> kopiert haben.</td>
     </tr>
    </tbody>
   </table>

1. Klicken Sie auf **[!UICONTROL Continue]**, um die Verbindung zu speichern und zum Modul zurückzukehren.

   Wenn alles korrekt eingerichtet ist, wird die Verbindung erfolgreich validiert.

+++

## [!DNL Power BI]-Module und ihre Felder

Beim Konfigurieren der [!DNL Power BI] werden in Workfront Fusion die unten aufgeführten Felder angezeigt. Darüber hinaus können abhängig von Faktoren wie Ihrer Zugriffsebene in der Anwendung oder im Service weitere Felder angezeigt werden. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Informationen von einem Modul einem anderen in Adobe Workfront Fusion zuordnen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Dashboards](#dashboards)
* [Berichte](#reports)
* [Datensatz](#dataset)
* [Apps](#apps)
* [Sonstiges](#other)

### Dashboards

* [Dashboard erstellen](#create-a-dashboard)
* [Dashboard abrufen](#get-a-dashboard)
* [Dashboard-Kachel abrufen](#get-a-dashboard-tile)
* [Dashboard-Kacheln auflisten](#list-dashboard-tiles)
* [Auflisten von Dashboards](#list-dashboards)

#### [!UICONTROL Dashboard erstellen]

Dieses Aktionsmodul erstellt ein neues Dashboard.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>Geben Sie einen Namen für das Dashboard ein oder ordnen Sie ihn zu.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select erstellen oder die ID der Gruppe zuordnen, der das neue Dashboard gehören wird.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Dashboard abrufen]

Dieses Aktionsmodul ruft Metadaten eines angegebenen Dashboards ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Dashboard-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Die Option zur Auswahl des Dashboards, für das Sie Metadaten abrufen möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Geben Sie die ID des Dashboards ein, für das Sie Metadaten abrufen möchten, oder ordnen Sie sie zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select oder ordnen Sie die ID der Gruppe zu, der die Dashboards gehören, für die Sie Metadaten abrufen möchten.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Dashboard-Kachel abrufen]

Dieses Aktionsmodul ruft Metadaten einer angegebenen Dashboard-Kachel ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Dashboard-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Die Option zur Auswahl der Dashboard-Details, die Sie abrufen möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Geben Sie die ID des Dashboards ein, für das Sie Details abrufen möchten, oder ordnen Sie sie zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Kachel-ID]</td>
      <td>Geben Sie die ID der [!DNL Power BI]-Kachel ein, für die Sie Details abrufen möchten, oder ordnen Sie sie zu.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select oder ordnen Sie die ID der Gruppe zu, der die Kachel gehört, die Sie abrufen möchten.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Dashboard-Kacheln auflisten]

Dieses Suchmodul ruft eine Liste von Dashboard-Kacheln ab.

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL - Dashboard-ID eingeben]</td>
    <td>
      <p>Select oder Zuordnen : Wählen Sie die Option aus, um das Dashboard auszuwählen, dessen Kacheln Sie auflisten möchten.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Dashboard ID]</td>
    <td>
      <p>Geben Sie die ID des Dashboards ein, das die Kacheln enthält, die Sie auflisten möchten, oder ordnen Sie sie zu.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
    <td>Select oder ordnen Sie die ID der Gruppe zu, der die Dashboards gehören, die die Kacheln enthalten, die Sie auflisten möchten.</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Beschränkung]  </td>
    <td>
      <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL Dashboards auflisten]

Dieses Suchmodul ruft eine Liste von Dashboards ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>
        <p>Select erstellen oder die ID der Gruppe zuordnen, der die Dashboards gehören, die Sie auflisten möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]  </td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>

### Berichte

* [Kopieren eines Berichts](#copy-a-report)
* [Löschen eines Berichts](#delete-a-report)
* [Bericht abrufen](#get-a-report)
* [Berichte auflisten](#list-reports)

#### [!UICONTROL Bericht kopieren]

Dieses Aktionsmodul kopiert einen vorhandenen Bericht.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Berichts-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Wählen Sie diese Option aus, um den Bericht auszuwählen, den Sie kopieren möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>Geben Sie die ID des Berichts ein, den Sie kopieren möchten, oder mappen Sie sie.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select erstellen oder die ID der Gruppe zuordnen, der der Bericht gehört, den Sie kopieren möchten.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Neuer kopierter Berichtsname]</td>
      <td>Geben Sie einen Namen für den neuen Bericht ein oder mappen Sie ihn.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Bericht löschen]

Dieses Aktionsmodul löscht einen Bericht.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Berichts-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Wählen Sie diese Option aus, um den Bericht auszuwählen, den Sie löschen möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>Geben Sie die ID des Berichts ein, den Sie löschen möchten, oder mappen Sie sie.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select erstellen oder die ID der Gruppe zuordnen, der der Bericht gehört, den Sie löschen möchten.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Bericht abrufen]

Dieses Aktionsmodul ruft Metadaten eines angegebenen Berichts ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Berichts-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Die Option zur Auswahl des Berichts, für den Sie Metadaten abrufen möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>Geben Sie die ID des Berichts ein, für den Sie Metadaten abrufen möchten, oder ordnen Sie sie zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select oder ordnen Sie die ID der Gruppe zu, der der Bericht gehört, für den Sie Metadaten abrufen möchten.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Berichte auflisten]

Dieses Suchmodul ruft eine Liste von Berichten ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>
        <p>Select erstellen oder die ID der Gruppe zuordnen, der die Berichte gehören, die Sie auflisten möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]  </td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>


### Datensatz

* [Hinzufügen/Löschen von Zeilen in einer Datensatztabelle](#add-or-delete-rows-in-a-dataset-table)
* [Erstellen eines Datensatzes](#create-a-dataset)
* [Löschen eines Datensatzes](#delete-a-dataset)
* [Datensatz abrufen](#get-a-dataset)
* [Auflisten von Datensätzen](#list-datasets)
* [Aktualisieren eines Datensatzes](#refresh-a-dataset)

#### [!UICONTROL Zeilen in einer Datensatztabelle hinzufügen oder löschen]

Dieses Aktionsmodul fügt Zeilen einer angegebenen Push-Datensatztabelle hinzu oder löscht sie.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tabelle eingeben]</td>
      <td>Select oder Zuordnen : Wählen Sie die Option aus, um den Datensatz auszuwählen, der die Tabelle enthält, die Sie anpassen möchten.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Datensatz-ID]</td>
      <td>Geben Sie die ID des Datensatzes ein, der die Zeilen enthält, die Sie hinzufügen oder löschen möchten, oder ordnen Sie sie zu.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tabellenname]  </td>
      <td>
        <p>Geben Sie den Namen der Tabelle ein, die die Zeilen enthält, die Sie hinzufügen oder löschen möchten, oder ordnen Sie ihn zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Geben Sie die ID der Gruppe ein, der der Datensatz gehört, oder ordnen Sie sie zu.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select the Action]</td>
      <td>
        <p>Select erstellen oder die Aktion zuordnen, die Sie ausführen möchten.</p>
        <ul>
          <li>
            <p>[!UICONTROL Zeilen hinzufügen]</p>
          </li>
          <li>
            <p>[!UICONTROL Alle Zeilen löschen]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Zeilen]</td>
      <td>
        <p>Fügen Sie die Zeilenfelder hinzu.</p>
        <ul>
          <li>
            <p><b>[!UICONTROL -Schlüssel]</b>
            </p>
            <p>Geben Sie den Schlüsselnamen ein oder ordnen Sie ihn zu.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Feldtyp]</b>
            </p>
            <p>Select erstellen oder den Feldtyp zuordnen:</p>
            <ul>
              <li>
                <p>Boolesch</p>
              </li>
              <li>
                <p>Datum</p>
              </li>
              <li>
                <p>Text</p>
              </li>
              <li>
                <p>Zahl</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL Wert]</p>
            <p>Schlüsselwert eingeben oder zuordnen.</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Datensatz erstellen]

Dieses Aktionsmodul erstellt einen neuen Datensatz.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>Geben Sie einen Namen für den Datensatz ein oder mappen Sie ihn.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select erstellen oder die ID der Gruppe zuordnen, der der neue Datensatz gehören soll.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Standardmodus]</td>
      <td>
        <p>Select erstellen oder den Standardmodus für den Datensatz zuordnen:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>: Ein Datensatz mit einer Live-Verbindung zu [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As On Prem]</b>: Ein Datensatz mit einer Live-Verbindung zum [!DNL On-premise Analysis]-Service</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>: Ein Datensatz, der den programmgesteuerten Zugriff für das Pushen von Daten in ermöglicht [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>: Ein Datensatz, der Daten-Streaming unterstützt und programmgesteuerten Zugriff für das Pushen von Daten in ermöglicht [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>: Ein Datensatz, der Daten-Streaming unterstützt</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tabellen]</td>
      <td>Fügen Sie dem Datensatz Tabellen hinzu. Felder finden Sie unter <a href="#Table" class="MCXref_0">Tabellenfelder</a></td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>Hinzufügen der Datenquellen. Felder finden Sie unter <a href="#Data" class="MCXref_0">Datenquellenfelder</a>.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>Select oder ordnen Sie die beabsichtigte Richtlinie für den Datensatz zu:</p>
        <ul>
          <li>
            <p>[!UICONTROL none]</p>
          </li>
          <li>
            <p>[!UICONTROL Basic FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### Tabellenfelder

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>
        <p>  Geben Sie einen Namen für die Tabelle ein oder mappen Sie ihn.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Spalten]</td>
      <td>
        <p>Fügen Sie die Spalten hinzu:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Name]</b>
            </p>
            <p>Geben Sie einen Spaltennamen ein (zuordnen).</p>
          </li>
          <li>
            <p><b>[!UICONTROL Datentyp]</b>
            </p>
            <p>Select erstellen oder den Datentyp zuordnen:</p>
            <ul>
              <li>
                <p>[!UICONTROL String]</p>
              </li>
              <li>
                <p>[!UICONTROL Ganzzahl]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolesch]</p>
              </li>
              <li>
                <p>[!UICONTROL Datum/Uhrzeit]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL Formatzeichenfolge]</b>
            </p>
            <p>Geben Sie die Formatzeichenfolge ein (zuordnen).</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Zeilen]</td>
      <td>Zeilendetails eingeben oder zuordnen.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Measures]</td>
      <td>Fügen Sie die Kennzahl für die Tabellen hinzu.</td>
    </tr>
  </tbody>
</table>

##### Datenquellenfelder

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL -Datenbank]  </td>
      <td>
        <p>Geben Sie die Datenbank ein, die Sie verwenden möchten, oder ordnen Sie sie zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>Geben Sie den Namen des Servers ein, den Sie verwenden möchten, oder ordnen Sie ihn zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>Geben Sie die URL ein, die Sie verwenden möchten, oder ordnen Sie sie zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Datenquellen-ID]</td>
      <td>
        <p>  Geben Sie die ID der Datenquelle ein oder mappen Sie sie.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Datenquellentyp]  </td>
      <td>
        <p>Select erstellen oder den Datenquellentyp zuordnen. Beispiel: SQL.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gateway-ID]  </td>
      <td>Geben Sie die ID des Gateways ein, das Sie verwenden möchten, oder ordnen Sie sie zu.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Datensatz löschen]

Dieses Aktionsmodul löscht einen Datensatz.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Berichts-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Die Option zum Auswählen des Datensatzes, den Sie löschen möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>Geben Sie die ID des Datensatzes ein, den Sie löschen möchten, oder mappen Sie sie.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select erstellen oder die ID der Gruppe zuordnen, der der Datensatz gehört, den Sie löschen möchten.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Datensatz abrufen]

Dieses Aktionsmodul ruft Metadaten eines angegebenen Datensatzes ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL - Berichts-ID eingeben]</td>
      <td>
        <p>Select oder Zuordnen : Die Option zur Auswahl des Berichts, für den Sie Metadaten abrufen möchten.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>Geben Sie die ID des Datensatzes ein, für den Sie Metadaten abrufen möchten, oder ordnen Sie sie zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select oder ordnen Sie die ID der Gruppe zu, der der Datensatz gehört, für den Sie Metadaten abrufen möchten.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Datensätze auflisten]

Dieses Suchmodul ruft eine Liste von Datensätzen ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Select oder ordnen Sie die ID der Gruppe zu, der der Bericht gehört, für den Sie Metadaten abrufen möchten.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]</td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Datensatz aktualisieren]

Dieses Aktionsmodul aktualisiert einen angegebenen Datensatz.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Datensatz eingeben]</td>
      <td>Select oder Zuordnen : Wählen Sie die Option aus, um den Datensatz auszuwählen, den Sie aktualisieren möchten.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Datensatz-ID]</td>
      <td>Geben Sie die ID des Datensatzes ein, den Sie aktualisieren möchten, oder mappen Sie sie.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tabellenname]  </td>
      <td>
        <p>Geben Sie den Namen der Tabelle ein, die die Zeilen enthält, die Sie hinzufügen oder löschen möchten, oder ordnen Sie ihn zu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gruppen-ID]  </td>
      <td>Geben Sie die ID der Gruppe ein, der der Datensatz gehört, oder ordnen Sie sie zu.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Option Benachrichtigen]  </td>
      <td>
        <p>Select oder Zuordnen der Benachrichtigungsoption:</p>
        <ul>
          <li>
            <p>[!UICONTROL E-Mail nach Abschluss]</p>
          </li>
          <li>
            <p>[!UICONTROL Mail bei Fehler]</p>
          </li>
          <li>
            <p>[!UICONTROL Keine Benachrichtigung]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Apps

>[!NOTE]
>
>Die Apps-Module unterstützen nicht den Verbindungstyp des Service-Prinzipals. Weitere Informationen finden Sie unter [Verbinden von Power BI mit Workfront Fusion mithilfe eines Service-Prinzipals](#connect-power-bi-to-workfront-fusion-using-a-service-principal).

* [Abrufen einer App](#get-an-app)
* [Abrufen des Dashboards einer App](#get-an-apps-dashboard)
* [Abrufen eines App-Berichts](#get-an-apps-report)
* [Auflisten der Dashboards der App](#list-apps-dashboards)
* [Auflisten der Berichte der App](#list-apps-reports)
* [Apps auflisten](#list-apps)
* [Apps ansehen](#watch-apps)

#### [!UICONTROL App abrufen]

Dieses Aktionsmodul ruft Metadaten einer angegebenen App ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App-ID]  </td>
      <td>
        <p>Select oder ordnen Sie die ID der App zu, die Sie abrufen möchten.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Das Dashboard einer App abrufen]

Dieses Aktionsmodul ruft Metadaten des Dashboards einer angegebenen App ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App-ID]  </td>
      <td>
        <p>Select oder ordnen Sie die ID der App zu, die das abzurufende Dashboard enthält.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>  Select oder ordnen Sie die ID des Dashboards zu, das Sie abrufen möchten.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Bericht einer App abrufen]

Dieses Aktionsmodul ruft Metadaten des Berichts einer bestimmten App ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App-ID]  </td>
      <td>
        <p>Select oder ordnen Sie die ID der App zu, die den abzurufenden Bericht enthält.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Berichts-ID]</td>
      <td>
        <p>  Select oder mappen Sie die ID des Berichts, den Sie abrufen möchten.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Apps auflisten]

Dieses Suchmodul ruft eine Liste aller installierten Apps ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]  </td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Die Dashboards der App auflisten]

Dieses Suchmodul ruft eine Liste von Dashboards aus einer angegebenen App ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App-ID]</td>
      <td>Select oder ordnen Sie die ID der App zu, aus der Sie Dashboards auflisten möchten.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]  </td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Berichte der App auflisten]

Dieses Suchmodul ruft eine Liste aller Berichte aus der angegebenen App ab.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App-ID]</td>
      <td>Select oder ordnen Sie die ID der App zu, aus der Sie Berichte auflisten möchten.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]  </td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Apps ansehen]

Dieses Trigger-Modul startet ein Szenario, wenn eine App aktualisiert wird.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Beschränkung]  </td>
      <td>
        <p>Geben Sie die maximale Anzahl von Einträgen ein, die das Modul während jedes Szenario-Ausführungszyklus zurückgeben soll, oder ordnen Sie diese zu.</p>
      </td>
    </tr>
  </tbody>
</table>

### Sonstiges

#### [!UICONTROL API-Aufruf durchführen]

Dieses Aktionsmodul führt einen API-Aufruf an die API [!DNL Power BI] aus.

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td> <p>Anweisungen zum Verbinden Ihres [!DNL Power BI]-Kontos mit Workfront Fusion finden Sie unter <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Verbindung mit Adobe Workfront Fusion herstellen - Grundanweisungen</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Pfad]</p>
      </td>
      <td>
        <p>Geben Sie einen Pfad relativ zu <code>https://api.powerbi.com</code> ein. Beispiel: <code>/v1.0/myorg/datasets</code>.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Methode]</p>
      </td>
      <td>
        <p>Select verwendet die [!UICONTROL HTTP]-Anfragemethode, die Sie zum Konfigurieren des API-Aufrufs benötigen. Weitere Informationen finden Sie unter [!UICONTROL HTTP]-Anfragemethoden.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Header]</td>
      <td>
        <p>Fügen Sie die Header der Anfrage in Form eines standardmäßigen JSON-Objekts hinzu.</p>
        <p>Beispiel: <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion fügt automatisch Autorisierungs- und X-API-Schlüssel-Header hinzu.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Abfragezeichenfolge]  </td>
      <td>
        <p>Geben Sie die Abfragezeichenfolge der Anfrage ein.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Text]</td>
   <td> <p>Fügen Sie den Textinhalt für den API-Aufruf in Form eines standardmäßigen JSON-Objekts hinzu.</p> <p>Hinweis:  <p>Wenn Sie bedingte Anweisungen wie <code>if</code> in Ihrem JSON-Objekt verwenden, setzen Sie die Anführungszeichen außerhalb der bedingten Anweisung.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
