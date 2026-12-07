---
title: Aggregator-Modul
description: Ein Aggregator-Modul ist ein Modultyp, der dazu dient, mehrere Datenpakete zu einem einzigen Paket zusammenzuführen.
author: Becky
feature: Workfront Fusion
exl-id: 93cde0d0-4013-463a-b19c-d58180632739
TQID: 'https://experienceleague.adobe.com/O99Y6rWAQUUaO20Ts2T87ZaDUayi6I5ZWsyKKqOyONw'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 10%
---
# [!UICONTROL Aggregator]-Modul

Ein Aggregator-Modul ist ein Modul, das mehrere Datenpakete in einem Paket zusammenführt.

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

## Übersicht über das [!UICONTROL Aggregator]-Modul

Wenn ein [!UICONTROL Aggregator]-Modul ausgeführt wird, bewirkt es Folgendes:

* Sammelt alle Bundles aus dem Vorgang eines einzelnen Quellmoduls.
* Gibt ein einzelnes Bundle mit einem Array aus, das ein Element pro akkumuliertem Bundle enthält. Der Inhalt der Array-Elemente hängt vom jeweiligen [!UICONTROL Aggregator]-Modul und seiner Einrichtung ab.

Die folgende Abbildung zeigt eine typische Einrichtung des [!UICONTROL Aggregator]-Moduls :

![Array-Aggregator](assets/array-aggregator.png)

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td> <p>[!UICONTROL Source-Modul]</p> </td> 
   <td> <p>Das Modul, in dem die Bundle-Aggregation beginnt. Das Quellmodul ist in der Regel ein Iterator oder ein Suchmodul, das eine Reihe von Bundles ausgibt.</p><p>Wenn Sie das Quellmodul des Aggregators einrichten (und das Aggregator-Setup schließen), wird die Route zwischen dem Quellmodul und dem Aggregator-Modul in einen grauen Bereich eingeschlossen, sodass Sie den Beginn und das Ende der Aggregation deutlich sehen können. 
   </p> <p>Weitere Informationen zu Iteratoren finden Sie unter <a href="/help/workfront-fusion/references/modules/iterator-module.md" class="MCXref xref">[!UICONTROL Iterator]-Modul</a>.</p> 
   <p>Weitere Informationen zu Suchmodulen finden Sie unter <a href="/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#search-modules" class="MCXref xref">Suchmodule</a> in der Modulübersicht.</p> </td> 
  </tr> 
  <tr> 
   <td> <p>[!UICONTROL Zielstrukturtyp]</p><p>(Gilt nur für das Modul [!UICONTROL Array Aggregator].)</p> </td> 
   <td> <p> Die Zielstruktur, in der die Daten aggregiert werden. Mit der Standardoption [!UICONTROL Custom] können Sie Elemente auswählen, die in das <code>Array </code>-Element des Ausgabepakets des [!UICONTROL Array Aggregators] aggregiert werden sollen:</p> <p> <img src="assets/output-bundle-array-item.png"> </p> <p>Nachdem Sie nach dem Modul [!UICONTROL Array Aggregator] weitere Module verbunden und zum Setup des Aggregator-Moduls zurückgekehrt sind, enthält das Dropdown-Menü [!UICONTROL Target]-Strukturtyp alle folgenden Module und deren Felder, die vom Typ „Array von Sammlungen“ sind. <p>In diesem Beispiel wird das Feld [!UICONTROL Attachments] des Moduls [!DNL Slack] &gt;[!UICONTROL Nachricht erstellen] im Feld Array-Aggregator &gt; Target-Strukturtyp angezeigt. </p> <p> <img src="assets/array-aggregator-slack.png"> </p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Aggregierte Felder]</td> 
   <td>Die Felder, die Sie in die Ausgabe des Aggregator-Moduls einbeziehen möchten.</td> 
  </tr> 
  <tr> 
   <td> <p>[!UICONTROL Gruppieren nach]</p> </td> 
   <td> <p>Mit dem Feld Gruppieren nach können Sie einen Ausdruck definieren, der ein oder mehrere zugeordnete Elemente enthält. Die aggregierten Daten werden dann durch den Wert des Ausdrucks in Gruppen aufgeteilt. Jede Gruppe gibt als separates Bundle aus, das einen Schlüssel und ein Array von Daten enthält. Durch Gruppieren der Ergebnisse können Sie den Schlüssel als Filter in nachfolgenden Modulen verwenden.</p>
   <p>Jedes Bundle enthält zwei Elemente:</p> 
    <ul> 
     <li><code>Key</code>: Der Wert, nach dem Sie gruppieren.</li> 
     <li><code>Array</code>: Die aggregierten Daten aus den Bundles, für die die Formel in den Wert <code>Key</code> ausgewertet wurde.</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td> <p>Verarbeitung nach einer leeren Aggregation anhalten</p> </td> 
   <td> <p>Standardmäßig gibt das [!UICONTROL Aggregator]-Modul das Ergebnis der Aggregation selbst dann aus, wenn keine Pakete das [!UICONTROL Aggregator]-Modul erreicht haben (z. B. weil sie alle aus dem Pfad herausgefiltert wurden, der den Aggregator enthält). Wenn die Option [!UICONTROL Verarbeitung stoppen nach einer leeren Aggregation] aktiviert ist, erzeugt das [!UICONTROL Aggregator]-Modul kein Ausgabebundle, wenn keine Eingabebundles vorhanden sind. Stattdessen stoppt der Fluss.</p> </td> 
  </tr> 
 </tbody> 
</table>

>[!NOTE]
>
>Pakete, die von Modulen zwischen dem Quellmodul und dem [!UICONTROL Aggregator]-Modul generiert werden, werden nicht vom [!UICONTROL Aggregator]-Modul ausgegeben. Auf diese Bundles können die Module im Fluss nach dem [!UICONTROL Aggregator] nicht zugreifen. Wenn Sie Daten aus einem Bundle benötigen, das von einem Modul zwischen dem Quellmodul und dem [!UICONTROL Aggregator]-Modul ausgegeben wird, stellen Sie sicher, dass Sie das angegebene Element bei der Einrichtung des [!UICONTROL Aggregator]-Moduls einbeziehen (z. B. im Feld [!UICONTROL Aggregierte Felder] bei der Einrichtung des [!UICONTROL Array-Aggregator]-Moduls).


Informationen dazu, wie Aggregatoren die Anzahl der Aufrufe reduzieren können, die ein Szenario ausführt, finden Sie unter [Iterator und Aggregator](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#iterator-and-aggregator) im Artikel Beschleunigen von Szenarien.

## Beispielszenario der Funktionsweise von Aggregatoren

Dieses Beispielszenario zeigt, wie Sie alle E-Mail-Anhänge komprimieren und die ZIP-Datei in [!DNL Dropbox] hochladen.

![Dropbox-Archivbeispiel](assets/dropbox-archive.png)

Das folgende Szenario zeigt, wie man:

* Das erste Modul überwacht ein Postfach auf eingehende E-Mails. Der Trigger [!UICONTROL E-Mail] >[!UICONTROL E-Mails ansehen] gibt ein Bundle mit Element `Attachments[]` aus, wobei es sich um ein Array handelt, das alle Anhänge der E-Mail enthält.

* Das zweite Modell iteriert die Anhänge der E-Mail: [!UICONTROL E-Mail] >[!UICONTROL Anhänge iterieren] Der Iterator nimmt die Elemente aus dem `Attachments[]`-Array einzeln und sendet sie als separate Bundles weiter.

* Das dritte Modul ist der Aggregator. Es aggregiert die vom Modul [!UICONTROL E-Mail] >[!UICONTROL Anhänge iterieren] ausgegebenen Bundles. [!UICONTROL Archiv] >[!UICONTROL Erstellen eines Archiv-Aggregators] sammelt alle Pakete, die er empfängt, und gibt ein einzelnes Bundle aus, das die ZIP-Datei enthält.

* Das letzte Modul lädt die resultierende ZIP-Datei in [!DNL Dropbox] hoch. [!DNL Dropbox] > [!UICONTROL Datei hochladen] bezieht die ZIP-Datei aus dem [!UICONTROL Archiv] > [!UICONTROL Modul zum Erstellen eines Archivs] und lädt sie in [!DNL Dropbox] hoch.



Im Folgenden finden Sie eine Beispieleinrichtung des Aggregators [!UICONTROL Archiv] > [!UICONTROL Archiv erstellen]:

![Archiv erstellen](assets/archive-create-an-archive.png)
