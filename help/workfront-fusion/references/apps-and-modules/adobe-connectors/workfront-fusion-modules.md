---
title: Workfront Fusion-Module
description: Mit dem Workfront Fusion-Connector können Sie Ihre eigene Fusion-Organisation innerhalb eines Szenarios verwalten, einschließlich Datensätzen, Hooks, Szenarien und Verbindungen.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 402f620bfda24f5fbda4d53a4e00e9d3cc3d2d70
workflow-type: tm+mt
source-wordcount: '1843'
ht-degree: 16%
---
# Workfront Fusion-Module

Mit dem Workfront Fusion-Connector können Sie Ihre eigene Fusion-Organisation innerhalb eines Szenarios verwalten. Im Gegensatz zu anderen Connectoren, die Fusion mit einer Anwendung oder einem Service eines Drittanbieters verbinden, ermöglicht dieser Connector es einem Szenario, die eigene API von Fusion aufzurufen, ähnlich wie der Adobe Workfront-Connector es einem Szenario ermöglicht, Workfront zu verwalten.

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
   <td role="rowheader">Produkt</td> 
   <td>
   <p>Wenn Ihre Organisation über ein Workfront Select- oder Prime-Paket ohne Workfront Automation and Integration verfügt, muss Ihre Organisation Adobe Workfront Fusion erwerben.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Verbinden von Workfront Fusion mit Workfront Fusion

1. Klicken Sie in einem beliebigen Workfront Fusion-Modul auf **[!UICONTROL Hinzufügen]** neben dem Feld Verbindung .
1. Füllen Sie die folgenden Felder aus:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Verbindungstyp]</td> 
      <td>Select : Der Verbindungstyp, den Sie erstellen möchten.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Verbindungsname]</td> 
      <td>Geben Sie einen Namen für die Verbindung ein.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Client-ID]</td> 
      <td>Geben Sie Ihre [!DNL Adobe]-[!UICONTROL Client-ID] ein. Dies finden Sie im Abschnitt mit den [!UICONTROL -Anmeldeinformationen] von [!DNL Adobe Developer Console].</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td> 
      <td>Geben Sie Ihr [!DNL Adobe]-[!UICONTROL Client-Geheimnis] ein. Dies finden Sie im Abschnitt mit den [!UICONTROL -Anmeldeinformationen] von [!DNL Adobe Developer Console].</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Organisations-ID]</td> 
      <td>Geben Sie Ihre [!DNL Adobe] IMS-Organisations-ID ein.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Region]</td> 
      <td>Select : Die Fusion-Region für diese Verbindung.</td> 
     </tr> 
    </tbody> 
   </table>

1. Klicken Sie auf **[!UICONTROL Continue]**, um die Verbindung zu speichern und zum Modul zurückzukehren.

## Workfront Fusion-Module und ihre Felder

Beim Konfigurieren von Workfront Fusion-Modulen zeigt Workfront Fusion die unten aufgeführten Felder an. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Zuordnen von Informationen zwischen Modulen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Auslöser](#triggers)
* [Aktionen](#actions)
* [Exportieren](#export)
* [Sonstiges](#misc)

### Auslöser

* [Einträge beobachten](#watch-records)

#### Einträge beobachten

Dieses Trigger-Modul startet ein Szenario, in dem Workfront Fusion-Datensätze erstellt, aktualisiert oder beides werden. Sie können Filter verwenden, um sich auf die Änderungen zu konzentrieren, die für Ihr Team wichtig sind, sodass Sie Workfront Fusion nicht manuell überprüfen müssen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Beobachten</td> 
   <td><p>Select : Die Art der Änderung, auf die das Modul achten soll:</p><ul><li>Nur <b>Neue Datensätze</b>: Startet das Szenario, wenn ein Datensatz erstellt wird.</li><li><b>Nur Datensätze aktualisiert</b>: Startet das Szenario, wenn ein vorhandener Datensatz aktualisiert wird.</li><li><b>Neue und aktualisierte Datensätze</b>: Startet das Szenario, wenn ein Datensatz erstellt oder aktualisiert wird.</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td>Select der Datensatztyp, den Sie beobachten möchten: <b>Szenario</b> oder <b>Ausführung</b>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Szenario-ID</td> 
   <td><p>Wenn Sie Ausführungen beobachten, wählen Sie das Szenario aus, für das Sie Ausführungen beobachten möchten, oder ordnen Sie es zu.</p><p>Dieses Feld ist optional. Wenn Sie es leer lassen, sucht das Modul in der gesamten Organisation nach Ausführungen.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Prüfläufe anzeigen</td> 
   <td><p>Wenn Sie die Ausführung überwachen, wählen Sie aus, ob die Ergebnisse Prüfungen enthalten:</p><ul><li><b>Ja</b>: Prüfläufe einschließen.</li><li><b>Nein</b>: Führen Sie keine Prüfungen durch.</li><li><b>Nicht definiert</b>: Ergebnisse nicht nach Prüfläufen filtern.</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Filterung</td> 
   <td>Klicken Sie unter <b>Eigenschaft</b> für jeden Eigenschaftsfilter, den Sie verwenden möchten, auf <b>Element hinzufügen</b>, wählen Sie das Feld und den Operator aus und geben Sie dann den Wert ein, nach dem Sie filtern möchten, oder ordnen Sie ihn zu. Ein Wertefeld wird nur für Benutzer angezeigt, die eines benötigen. Beispielsweise erfordert ein Operator wie <b>Vorhanden</b> keinen Wert. Die Eigenschaftsfilter sind für die Datensatztypen „Szenario“ und „Ausführung“ identisch.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Beschränkungen</td> 
   <td>Geben Sie die maximale Anzahl von Ergebnissen ein, mit denen Workfront Fusion während eines Ausführungszyklus arbeitet, oder mappen Sie sie. Der Standardwert lautet 200.</td> 
  </tr> 
 </tbody> 
</table>

### Aktionen

* [Klonen eines Datensatzes](#clone-a-record)
* [Eintrag erstellen](#create-a-record)
* [Eintrag löschen](#delete-a-record)
* [Einträge auflisten](#list-records)
* [Eintrag lesen](#read-a-record)
* [Eintrag aktualisieren](#update-a-record)

#### Klonen eines Datensatzes

Dieses Modul erstellt eine Kopie des angegebenen Datensatzes.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td> Select : Der Typ des Datensatzes, den Sie klonen möchten. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Szenario-ID/Hook-ID/Datenstruktur-ID</td> 
   <td> Geben Sie die ID des Elements ein, das Sie klonen möchten, oder ordnen Sie sie zu. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Name</td> 
   <td> Geben Sie einen Namen für das neue Szenario, den neuen Hook oder die neue Datenstruktur ein oder ordnen Sie ihn zu.</td> 
  </tr> 
 </tbody> 
</table>

#### Eintrag erstellen

Dieses Modul erstellt einen Datensatz mit den angegebenen Daten.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td> Wählen Sie den Typ des Eintrags aus, der erstellt werden soll. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Team-Kennung</td> 
   <td> Geben Sie die ID des Teams ein, dem dieser Datensatz gehören soll, oder mappen Sie sie. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Name</td> 
   <td> Geben Sie einen Namen für den neuen Datensatz ein oder mappen Sie ihn.</td> 
  </tr> 
 </tbody> 
</table>

#### Eintrag löschen

Dieses Modul löscht einen angegebenen Datensatz.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td> Select : Der Typ des Datensatzes, den Sie löschen möchten. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Andere Felder</td> 
   <td>Geben Sie Werte für alle anderen Felder ein. Die verfügbaren Felder hängen vom ausgewählten Datensatztyp ab. </td> 
  </tr> 
 </tbody> 
</table>

#### Einträge auflisten

Dieses Modul gibt mithilfe von Cursor-basierten Paging- und Eigenschaftsfiltern eine ausgelagerte Liste von Datensätzen zurück.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td>Select : Der Datensatztyp, für den Sie eine Liste zurückgeben möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Felder</td> 
   <td>Select : Alle Felder, die in die Ergebnisse aufgenommen werden sollen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eigenschaft</td> 
   <td>Klicken Sie für jeden Eigenschaftsfilter, für den Sie Ergebnisse zurückgeben möchten, auf <b>Element hinzufügen</b> und geben Sie das Feld, den Operator und den Wert ein, nach dem Sie filtern möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Starten</td> 
   <td>Geben Sie den Ort ein, an dem Sie die zurückgegebenen Ergebnisse starten möchten. Dies wird für die Paginierung verwendet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Ergebnissen</td> 
   <td>Geben Sie die maximale Anzahl von Datensätzen ein, die das Modul für jeden Ausführungszyklus zurückgeben soll, oder mappen Sie sie.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sortieren nach</td> 
   <td>Select : Das Feld, nach dem Ergebnisse sortiert werden sollen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Richtung</td> 
   <td>Select Gibt an, ob die Ergebnisse in auf- oder absteigender Reihenfolge angezeigt werden sollen.</td> 
  </tr> 
 </tbody> 
</table>

#### Eintrag lesen

Dieses Modul ruft den angegebenen Datensatz ab

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td> Select : Der Typ des Datensatzes, den Sie löschen möchten. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Andere Felder</td> 
   <td>Geben Sie Werte für alle anderen Felder ein. Die verfügbaren Felder hängen vom ausgewählten Datensatztyp ab. </td> 
  </tr> 
 </tbody> 
</table>

#### Eintrag aktualisieren

Aktualisiert einen angegebenen Datensatz.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td> Select : Der Typ des Datensatzes, den Sie aktualisieren möchten. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Name</td> 
   <td> Geben Sie einen neuen Namen für den Datensatz ein oder mappen Sie ihn.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID</td> 
   <td> Geben Sie die ID des Datensatzes ein, den Sie aktualisieren möchten, oder mappen Sie sie. </td> 
  </tr> 
 </tbody> 
</table>

### Exportieren

* [Aktivitätsprotokolle exportieren](#export-activity-logs)
* [Szenarien exportieren](#export-scenarios)

#### Aktivitätsprotokolle exportieren

Dieses Modul exportiert Aktivitätsprotokolle.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dateityp</td> 
   <td>Select : Das Dateiformat, in das Sie Protokolle exportieren möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eigenschaft</td> 
   <td>Klicken Sie für jeden Eigenschaftsfilter, für den Sie Ergebnisse zurückgeben möchten, auf <b>Element hinzufügen</b> und geben Sie das Feld, den Operator und den Wert ein, nach dem Sie filtern möchten. Sie können auch nach dem Vorhandensein des Felds filtern.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Starten</td> 
   <td>Geben Sie den Ort ein, an dem Sie die zurückgegebenen Ergebnisse starten möchten. Dies wird für die Paginierung verwendet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Ergebnissen</td> 
   <td>Geben Sie die maximale Anzahl von Datensätzen ein, die das Modul für jeden Ausführungszyklus zurückgeben soll, oder mappen Sie sie.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sortieren nach</td> 
   <td>Select : Das Feld, nach dem Ergebnisse sortiert werden sollen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Richtung</td> 
   <td>Select Gibt an, ob die Ergebnisse in auf- oder absteigender Reihenfolge angezeigt werden sollen.</td> 
  </tr> 
 </tbody> 
</table>

#### Szenarien exportieren

Dieses Modul exportiert Fusion-Blueprints für ein oder mehrere Szenarien.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  <tr> 
   <td role="rowheader">Szenariokennungen</td> 
   <td>Klicken Sie für jedes Szenario, das Sie exportieren möchten, auf <b>Element hinzufügen</b> und geben Sie die Szenario-ID ein.</td> 
  </tr> 
  </tr> 
 </tbody> 
</table>

### Sonstiges

* [Abrufen von Warteschlangenstatistiken für einen Hook](#get-queue-statistics-for-a-hook)
* [Datensatzabhängigkeiten abrufen](#get-record-dependencies)
* [Auflisten von Szenarien für eine Verbindung](#list-scenarios-for-a-connection)
* [Auflisten der Fusion-Regionen und -Organisationen](#list-the-fusion-regions-and-organizations)

#### Abrufen von Warteschlangenstatistiken für einen Hook

Dieses Modul gibt Warteschlangenstatistiken für den angegebenen Hook zurück: die Anzahl der aktuell in der Warteschlange befindlichen Ereignisse, das Warteschlangenlimit und ob der Hook aktiviert ist.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  <tr> 
   <td role="rowheader">Hook-ID</td> 
   <td> Geben Sie die ID des Hooks ein, für den Sie Details zurückgeben möchten, oder ordnen Sie sie zu.</td> 
  </tr> 
 </tbody> 
</table>

#### Datensatzabhängigkeiten abrufen

Dieses Modul ruft die Abhängigkeiten des Datensatzes ab.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td> Select : Der Datensatztyp, für den Sie Abhängigkeiten abrufen möchten. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Szenario-ID/Hook-ID</td> 
   <td> Geben Sie die ID des Datensatzes ein, für den Sie Abhängigkeiten abrufen möchten, oder ordnen Sie sie zu. </td> 
  </tr> 
  </tr> 
 </tbody> 
</table>

#### Datensatzabhängigkeiten abrufen

Dieses Modul identifiziert, was von einer bestimmten Ressource abhängt. Verwenden Sie dieses Modul, bevor Sie eine Ressource löschen, um zu überprüfen, ob etwas von dieser Ressource abhängt und von ihrem Löschen betroffen sein könnte.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eintragstyp</td> 
   <td>Select : Der Datensatztyp, den Sie auf abhängige Elemente überprüfen möchten.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Art</td> 
   <td>Select : Die Art von abhängigen Elementen, nach denen Sie suchen möchten..</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID</td> 
   <td>Geben Sie die ID des Datensatzes ein, für den Sie Angehörige zurückgeben möchten, oder ordnen Sie sie zu.</td> 
  </tr> 
 </tbody> 
</table>

#### Auflisten von Szenarien für eine Verbindung

Dieses Modul gibt eine paginierte Liste von Szenarien zurück, die auf die angegebene Verbindung verweisen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Verbindungs-ID</td> 
   <td>Geben Sie die ID der Verbindung ein, für die Sie Szenarien zurückgeben möchten, oder ordnen Sie sie zu.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Eigenschaft</td> 
   <td>Klicken Sie für jeden Eigenschaftsfilter, für den Sie Ergebnisse zurückgeben möchten, auf <b>Element hinzufügen</b> und geben Sie das Feld, den Operator und den Wert ein, nach dem Sie filtern möchten. Sie können auch nach dem Vorhandensein des Felds filtern.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Starten</td> 
   <td>Geben Sie den Ort ein, an dem Sie die zurückgegebenen Ergebnisse starten möchten. Dies wird für die Paginierung verwendet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Maximale Anzahl an zurückgegebenen Ergebnissen</td> 
   <td>Geben Sie die maximale Anzahl von Datensätzen ein, die das Modul für jeden Ausführungszyklus zurückgeben soll, oder mappen Sie sie.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sortieren nach</td> 
   <td>Select : Das Feld, nach dem Ergebnisse sortiert werden sollen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Richtung</td> 
   <td>Select Gibt an, ob die Ergebnisse in auf- oder absteigender Reihenfolge angezeigt werden sollen.</td> 
  </tr> 
 </tbody> 
</table>

#### Auflisten der Fusion-Regionen und -Organisationen

Dieses Modul gibt die Regions- und Organisations-ID für jede Fusion-Organisation zurück, auf die die Verbindung zugreifen kann, basierend auf den Anmeldeinformationen und dem Zugriff der in der Verbindung verwendeten Anmeldeinformationen im IMS-Benutzerprofil.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Verbindung]</td> 
   <td> <p>Anweisungen zum Verbinden von Workfront Fusion mit Workfront Fusion finden Sie unter <a href="#connect-workfront-fusion-to-workfront-fusion" class="MCXref xref">Verbinden von Workfront Fusion mit Workfront Fusion</a> in diesem Artikel.</p> </td> 
  </tr> 
 </tbody> 
</table>
