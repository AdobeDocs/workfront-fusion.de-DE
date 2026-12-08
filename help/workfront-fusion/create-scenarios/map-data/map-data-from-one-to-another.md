---
title: Zuordnen von Informationen zwischen Modulen
description: Beim Zuordnen werden die Ausgaben eines Moduls (in Elemente strukturiert) den Eingabefeldern eines anderen Moduls zugewiesen.
author: Becky
feature: Workfront Fusion
exl-id: 1e3f7729-f48e-451e-a90b-d680c9e3bcbc
TQID: 'https://experienceleague.adobe.com/wKSHupk1Gx2g7ydAOilpbfRnqu-TMY5W8zKEyKd8Slk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: cc160f0e8c2465b4f102b6d1755088335b2a9fe5
workflow-type: tm+mt
source-wordcount: '777'
ht-degree: 17%
---
# Zuordnen von Informationen zwischen Modulen

Beim Zuordnen werden die Ausgaben eines Moduls den Eingabefeldern eines anderen Moduls zugewiesen.

Das Zuordnungsbedienfeld wird angezeigt, wenn Sie auf ein Feld klicken, in das Sie einen Wert einfügen können, der von einem vorherigen Modul in einem Szenario ausgegeben wurde.

Sie können auch eine Formel erstellen, indem Sie eine beliebige Kombination von Funktionen und zugeordneten Elementen aus dem Zuordnungsbereich mit von Ihnen eingegebenem statischem Text verwenden. Diese Elemente können ineinander geschachtelt werden.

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

## Zuordnen eines Elements

Nachdem Sie eine Sequenz von Modulen erstellt haben, indem Sie zwei oder mehr von ihnen verknüpft haben, kann jedes Modul Werte von Elementen verarbeiten, die von den Modulen ausgegeben werden, die ihm vorausgehen.

So weisen Sie den Eingabefeldern eines Moduls Ausgabeelemente zu:

1. Klicken Sie im linken Bedienfeld auf die Registerkarte **[!UICONTROL Szenarien]**.
1. Select : Das Szenario, in dem Sie Daten zuordnen möchten.
1. Klicken Sie auf eine beliebige Stelle im Szenario, um den Szenario-Editor aufzurufen.
1. Klicken Sie auf das Modul, das die Ausgabe des oder der vorhergehenden Module verarbeiten soll(en).
1. Klicken Sie im angezeigten Bedienfeld Moduleinstellungen auf ein Feld, in dem Sie den Wert eines Elements verwenden möchten, das von einem vorherigen Modul ausgegeben wurde.

   Das Zuordnungsbedienfeld wird geöffnet.

1. (Optional) Um nach einem bestimmten Feld im Zuordnungsbereich zu suchen, klicken Sie auf die Suchleiste des Zuordnungsbereichs und geben Sie den Begriff ein, nach dem Sie suchen möchten. Klicken Sie auf das Feld, wenn es in der Liste angezeigt wird.

   Suchergebnisse enthalten den Suchbegriff und unterscheiden nicht zwischen Groß- und Kleinschreibung.
1. Um einen Wert auszuwählen, der ein Element einer Sammlung ist, klicken Sie auf den Pfeil neben dieser Sammlung und wählen Sie das Element aus, wenn es angezeigt wird.

   ![Sammlungselement](/help/workfront-fusion/get-started-with-fusion/understand-fusion/assets/new-collection-dropdown.png)

1. Klicken Sie auf ein Element im Zuordnungsbereich, um es in das Feld einzufügen.

Weitere Informationen finden Sie unter [Modul konfigurieren](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).


## Fehlerbehebung

### Problem: Fehlende Elemente im Zuordnungsbereich

Im Zuordnungsbereich werden Ausgabeelemente aus vorherigen Modulen angezeigt. Gelegentlich fehlen einige Elemente in diesem Bedienfeld. Sie können das Modul ausführen, dem die Ausgabe im Szenario-Editor fehlt, und das Zuordnungsbedienfeld kann diese Elemente dann in späteren Modulen einbeziehen. Die genaue Vorgehensweise unterscheidet sich je nach Modultyp.

* [Sofortiger Trigger](#instant-trigger)
* [Trigger wird abgerufen](#polling-trigger)
* [Andere Module](#other-modules)

#### Sofortiger Trigger

1. Klicken Sie mit der rechten Maustaste auf das Modul und klicken Sie dann im angezeigten Menü auf **[!UICONTROL Nur dieses Modul ausführen]**.

   Da es sich um einen sofortigen Trigger handelt, beginnt es, nach Ereignissen zu suchen.

1. Erstellen Sie das Ereignis, das vom Modul beobachtet wird.

   Wenn das Modul beispielsweise ein Modul Workfront > Ereignisse beobachten ist, das auf Aufgabenzuweisungen überwacht, melden Sie sich bei Workfront an (als Benutzer, der nicht derjenige ist, den die Fusion-Verbindung verwendet) und weisen Sie eine Aufgabe zu.

1. Wenn das Modul fertig ausgeführt wird, klicken Sie auf die Blase über dem Modul, um die vollständige Ausgabe zu überprüfen.

   Das Zuordnungsfeld für spätere Module enthält jetzt alle Elemente in der Modulausgabe.

#### Trigger wird abgerufen

1. Klicken Sie mit der rechten Maustaste auf das Modul und klicken Sie dann im angezeigten Menü auf **[!UICONTROL Nur dieses Modul ausführen]**.
1. Wenn keine Ausgabe vorhanden ist, klicken Sie auf **[!UICONTROL Startpunkt auswählen]** und passen Sie die Einstellungen an.
1. (Bedingt) Wenn kein zu verarbeitendes Ereignis vorhanden ist, erstellen Sie das Ereignis, das vom Modul überwacht wird, und wiederholen Sie Schritt 2.

   Wenn das Modul beispielsweise ein Modul Workfront > Datensätze beobachten ist, das auf Aufgabenzuweisungen überwacht, melden Sie sich bei Workfront an (als Benutzer, der nicht derjenige ist, den die Fusion-Verbindung verwendet) und weisen Sie eine Aufgabe zu, und führen Sie das Modul dann erneut aus.

1. Wenn das Modul fertig ausgeführt wird, klicken Sie auf die Blase über dem Modul, um die vollständige Ausgabe zu überprüfen.

   Das Zuordnungsfeld für spätere Module enthält jetzt alle Elemente in der Modulausgabe.

#### Andere Module

Sie können Folgendes ausführen:

* Das gesamte Szenario (oder nur der Teil, der das Modul enthält)
* Das einzelne Modul

So führen Sie das einzelne Modul aus:

1. Klicken Sie mit der rechten Maustaste auf das Modul und klicken Sie dann im angezeigten Menü auf **[!UICONTROL Nur dieses Modul ausführen]**.
1. Geben Sie Beispielwerte für die Eingabeelemente an und klicken Sie dann auf **[!UICONTROL OK]**.
1. Wenn das Modul fertig ausgeführt wird, klicken Sie auf die Blase über dem Modul, um die vollständige Ausgabe zu überprüfen.

   Das Zuordnungsfeld für spätere Module enthält jetzt alle Elemente in der Modulausgabe.
