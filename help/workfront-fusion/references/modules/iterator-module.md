---
title: Iterator-Modul
description: Ein Iterator-Modul ist ein spezieller Modultyp, der ein Array in eine Reihe von Bundles konvertiert. Jedes Array-Element wird als separates Bundle ausgegeben.
author: Becky
feature: Workfront Fusion
exl-id: 43d39955-3dd7-453d-8eb0-3253a768e114
TQID: 'https://experienceleague.adobe.com/FYIH3-R283fCXOmTCvpoGaQb5V05dWU-EHIjYf3IhyM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '636'
ht-degree: 15%
---
# [!UICONTROL Iterator]-Modul

Ein [!UICONTROL Iterator] ist ein Modultyp, der ein Array in eine Reihe von Bundles konvertiert. Jedes Array-Element wird als separates Bundle ausgegeben.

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

## [!UICONTROL Iterator]-Modulkonfiguration

Das allgemeine Iteratormodul hat ein einzelnes Feld, das [!UICONTROL Array]-Feld. Dieses Feld enthält das Array, das konvertiert oder in separate Bundles aufgeteilt werden soll.

![Iterator einrichten](assets/set-up-iterator.jpg)

Informationen dazu, wie Iteratoren und Aggregatoren die Szenario-Geschwindigkeit beeinflussen, finden Sie unter [Iterator und Aggregator](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#iterator-and-aggregator) im Artikel Beschleunigen von Szenarien.

Andere Connectoren können für diesen Iterator spezifische Iteratormodule enthalten. Diese enthalten ein Source-Modulfeld , mit dem Sie das Modul auswählen können, das das Array ausgibt, das Sie iterieren möchten.

![Spezialisierte Iteratoren](assets/specialized-iterators.jpg)

Weitere Informationen finden Sie unter [Modul konfigurieren](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

>[!BEGINSHADEBOX]

**Beispiele:**

* Das folgende Szenario zeigt, wie Sie E-Mails mit Anhängen abrufen und die Anhänge als einzelne Dateien in einem ausgewählten [!DNL Dropbox]-Ordner speichern.

  E-Mails können ein Array von Anhängen enthalten. Das [!UICONTROL Iterator]-Modul nach dem ersten Modul ermöglicht dem Szenario die separate Verarbeitung jeder Anlage. Das Modul [!UICONTROL Iterator] teilt das Array von Anlagen in einzelne Pakete auf. Jedes Bundle mit einer Anlage wird dann einzeln in einem ausgewählten [!DNL Dropbox]-Ordner gespeichert. Das Feld [!UICONTROL Array] im Iteratormodul sollte das Array `Attachments` enthalten.

  ![Anlagen-Array](assets/attachments-array.jpg)

>[!ENDSHADEBOX]


## Fehlerbehebung

### Problem: Im Zuordnungsbereich werden keine zuordnbaren Elemente unter dem Modul [!UICONTROL Iterator] angezeigt

Wenn ein [!UICONTROL Iterator]-Modul keine Informationen über die Struktur der Elemente des Arrays hat, zeigt das Zuordnungsbedienfeld in den Modulen nach dem [!UICONTROL Iterator]-Modul nur zwei Elemente unter dem [!UICONTROL Iterator]-Modul an: `Total number of bundles` und `Bundle order position`.

![Zuordnungsbereich wird nicht angezeigt](assets/mapping-panel-doesnt-display.png)

Dies liegt daran, dass jedes Modul für die Bereitstellung von Informationen über von ihm ausgegebene Elemente verantwortlich ist, sodass diese Elemente im Zuordnungsbereich in den nachfolgenden Modulen ordnungsgemäß angezeigt werden können. In einigen Fällen können jedoch mehrere Module diese Informationen nicht bereitstellen. Beispielsweise liefern [!UICONTROL JSON] > [!UICONTROL JSON-Analyse]- oder [!UICONTROL Webhooks] > [!UICONTROL benutzerdefinierte Webhook]-Module mit fehlender Datenstruktur keine Informationen.

#### Lösung

Die Lösung besteht darin, das Szenario manuell auszuführen. Dadurch wird das Modul gezwungen, eine Ausgabe zu erstellen. Fusion kann das Format dieser Ausgabe dann auf spätere Module im Szenario anwenden.

Beispielsweise enthält ein Szenario ein [!UICONTROL JSON] > [!UICONTROL JSON]-Modul ohne Datenstruktur analysieren.

![JSON analysieren](assets/json-parse-json.png)

Ein [!UICONTROL Iterator]-Modul, das mit diesem JSON-Modul verbunden ist, kann die Ausgabe des Moduls nicht dem Array-Feld im Setup-Bereich des [!UICONTROL Iterator]-Moduls zuordnen.

![Iteratormodul verbinden](assets/connect-iterator-module.png)

So beheben Sie das Problem:

Starten Sie das Szenario manuell im Szenario-Editor.

>[!NOTE]
>
>Um zu verhindern, dass das gesamte Szenario ausgeführt wird, haben Sie folgende Möglichkeiten:
>
>* Aufheben der Verknüpfung der Module nach dem [!UICONTROL JSON]- > [!UICONTROL JSON-Analyse]-Modul, um zu verhindern, dass der Fluss weiter fortgesetzt wird.
>   ODER
>* Klicken Sie mit der rechten Maustaste auf das Modul [!UICONTROL JSON] > [!UICONTROL JSON analysieren] und wählen Sie **[!UICONTROL Nur dieses Modul ausführen]** aus dem Kontextmenü, um nur das Modul [!UICONTROL JSON] > [!UICONTROL JSON analysieren] auszuführen.

Nachdem [!UICONTROL JSON] > [!UICONTROL JSON analysieren] ausgeführt wurde, kann es dann Informationen über seine Ausgaben an alle nachfolgenden Module weitergeben, einschließlich des Iterator-Moduls. Das Zuordnungsbedienfeld bei der Einrichtung des Iterators zeigt dann die folgenden Elemente an:

![Das Zuordnungsbedienfeld zeigt Elemente an](assets/mapping-panel-displays-items.png)

Darüber hinaus zeigt das Zuordnungsbedienfeld in den Modulen, die nach dem [!UICONTROL Iterator]-Modul verbunden sind, die im Array enthaltenen Elemente an:

![In Array enthaltene Elemente](assets/items-contained-in-array.png)
