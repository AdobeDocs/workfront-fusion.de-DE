---
title: Datenstrukturen
description: Eine Datenstruktur ist ein Dokument, in dem das Format der an Adobe Workfront Fusion zu übertragenden Daten detailliert beschrieben wird. Basierend auf diesem Dokument kann der Szenario-Editor herausfinden, welches Modul welche Art von Daten zurückgibt oder erhält. Die Datenstrukturdokumente werden am häufigsten zum Serialisieren/Analysieren von Datenformaten wie JSON, XML, CSV und anderen verwendet.
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 13%
---
# Datenstrukturen

Eine Datenstruktur ist ein Dokument oder Muster, das das Format der in Adobe Workfront Fusion verarbeiteten Daten detailliert beschreibt. Basierend auf diesem Dokument kann der Szenario-Editor herausfinden, welches Modul welche Art von Daten zurückgibt oder erhält. Die Datenstrukturdokumente werden am häufigsten zum Serialisieren/Analysieren von Datenformaten wie JSON, XML, CSV und anderen verwendet.

Sie können eine Datenstruktur auf der Seite „Datenstrukturen“ oder in den Einstellungen des Moduls erstellen, für das eine Datenstrukturspezifikation erforderlich ist.

Die unterstützten Datentypen werden im Artikel [Datentypen](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md) beschrieben.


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
   <p>Wenn Ihre Organisation über ein Workfront Select- oder Prime-Paket ohne Workfront Automation and Integration verfügt, muss Ihre Organisation Adobe Workfront Fusion erwerben.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Datenstrukturen anzeigen und verwalten

Auf der Seite Datenstrukturen werden die Datenstrukturen aufgelistet, die Ihrem Team gehören. Für jede Struktur werden in der Liste der Name der Struktur, ihre ID und die Aktivierung des strikten Modus angezeigt.

So zeigen Sie Datenstrukturen an und verwalten diese:

1. Klicken Sie im linken Bedienfeld auf **[!UICONTROL Datenstrukturen]**.
1. (Optional) Um eine Datenstruktur zu erstellen, klicken Sie auf **Datenstruktur erstellen**.

   Anweisungen zum Erstellen einer Datenstruktur finden Sie unter [Einrichten der Datenstruktur](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) im Artikel Erstellen und Verwalten von Datenspeichern.
1. (Optional) Um eine Datenstruktur in der Liste zu finden, geben Sie ihren Namen oder ihre ID im Feld **[!UICONTROL Suche]** ein.
1. (Optional) Um nur die Strukturen anzuzeigen, für die der strikte Modus aktiviert oder deaktiviert ist, filtern Sie die Liste, indem Sie auf das Dropdown-Menü in der Kopfzeile der Spalte **strikt** klicken und dann den strikten Status auswählen, nach dem Sie filtern möchten.
1. (Optional) Um die Felder und verschachtelten Inhalte einer Struktur anzuzeigen, klicken Sie auf **[!UICONTROL Struktur anzeigen]** für diese Struktur.
1. (Optional) Um anzuzeigen, wo eine Struktur verwendet wird, klicken Sie auf **[!UICONTROL Abhängige Elemente anzeigen]** für diese Struktur.

   Die Datenspeicher und Szenarien, die auf die Struktur verweisen, werden aufgelistet. Klicken Sie auf einen Datenspeicher oder ein Szenario, um ihn bzw. es zu öffnen.

1. (Optional) Um die Felder oder die strikte Einstellung einer Struktur zu ändern, klicken Sie auf das Häkchen neben dieser Datenstruktur und dann auf **Bearbeiten** in der Leiste unten auf dem Bildschirm.

   Wenn vorhandene Datenspeicher oder Szenarien von der Änderung betroffen sein könnten, wird vor dem Speichern eine Warnung angezeigt.

1. (Optional) Um eine Struktur zu löschen, klicken Sie auf das Häkchen neben dieser Datenstruktur und dann auf **Löschen** in der Leiste am unteren Bildschirmrand.

   * Eine Struktur, die ein Datenspeicher verwendet, kann nicht gelöscht werden.
   * Wenn Szenarien die -Struktur verwenden, wird eine Warnung angezeigt. Um fortzufahren, wählen Sie **[!UICONTROL Trotzdem löschen]**.
   * Wenn Fusion nicht prüfen kann, ob die Struktur verwendet wird, wird sie nicht gelöscht.

1. (Optional) Um mehrere Strukturen gleichzeitig zu löschen, klicken Sie auf das Häkchen neben den Datenstrukturen, die Sie löschen möchten, und klicken Sie dann auf **Löschen** in der Leiste am unteren Bildschirmrand.

   Fusion überspringt die Strukturen, die nicht gelöscht werden können. Wenn sie abgeschlossen ist, listet eine Zusammenfassung auf, was gelöscht, übersprungen und fehlgeschlagen wurde.

## Datenstrukturgenerator

Nicht immer müssen Datenstrukturen erstellt werden. Workfront Fusion kann Datenstrukturen aus vorhandenen Daten generieren. Sie stellen ein Datenbeispiel bereit, und dann erstellt der Generator automatisch eine Datenstruktur basierend auf diesem Datenbeispiel. Sie können dann bei Bedarf die erstellte Datenstruktur manuell ändern.

Informationen zum Generieren einer Datenstruktur finden Sie unter [Einrichten der Datenstruktur](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) im Artikel Datenspeicher.

![Datenstruktur-Generator](assets/data-structure-generator-350x341.jpg)
