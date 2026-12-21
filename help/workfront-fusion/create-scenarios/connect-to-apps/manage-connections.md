---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: Verwalten von Verbindungen
description: Bei den meisten Anwendungen ist es erforderlich, eine Verbindung zu erstellen, über die Adobe Workfront Fusion mit dem angegebenen Drittanbieter-Service entsprechend den Einstellungen des jeweiligen Szenarios kommunizieren kann.
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 12%
---
# Verwalten von Verbindungen

Eine Verbindung stellt die Autorisierung und Berechtigungen dar, die Fusion für den Zugriff auf die Anwendung verwendet. Sie können für jede Anwendung eine oder mehrere Verbindungen erstellen und dieselbe Verbindung in mehreren Modulen oder Szenarien verwenden.

Sie können diese Verbindungen im Bereich Verbindungen verwalten.

Weitere Informationen zu Verbindungen finden Sie unter [Verbindungsübersicht](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md).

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
   <p>Connector-basiert (veraltet): Um eine Verbindung zu Anwendungen außerhalb der Workfront-Produktfamilie herzustellen, benötigen Sie Workfront Fusion for Work Automation and Integration </p>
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

## Anzeigen und Verwalten von Verbindungen

Sie können alle Verbindungen über den Bereich Verbindungen verwalten.

>[!NOTE]
>
>Verbindungen gehören Teams. Wenn Sie die gesuchte Verbindung nicht finden können, überprüfen Sie, ob Sie das richtige Team anzeigen.
>
>Um ein neues Team auszuwählen, klicken Sie im linken Navigationsbereich auf den Namen des Teams und wählen Sie ein neues Team aus.

1. Um den Bereich Verbindungen zu öffnen, klicken Sie im linken Navigationsbereich auf **Verbindungen** ![Verbindungssymbol](assets/connections-icon.png).
1. Suchen Sie die Verbindung, die Sie verwalten möchten, und führen Sie dann einen oder mehrere der folgenden Schritte in der Zeile für diese Verbindung aus.
1. (Optional) Weisen Sie eine Umgebung und einen Verbindungstyp zu, indem Sie auf die Dropdown-Listen **Umgebung** und **Typ** klicken und eine Option auswählen.
1. (Optional) Um anzuzeigen, welche Berechtigungen Workfront Fusion für die Verbindung erteilt wurden, klicken Sie auf das Ansichtssymbol ![Verbindungsberechtigungen anzeigen](assets/view-connection-permissions.png) für diese Verbindung.
1. (Optional) Um eine Verbindung umzubenennen, markieren Sie den Verbindungsnamen und geben Sie den neuen Namen ein.
1. (Optional) Um die Einstellungen einer Verbindung zu ändern, z. B. ein Kennwort, ein Client-Geheimnis oder ein Vault-DNS, aktivieren Sie das Kontrollkästchen neben der Verbindung und klicken Sie dann unten im Bildschirm auf **Bearbeiten**. Weitere Informationen finden Sie unter [Bearbeiten einer Verbindung](#edit-a-connection).
1. (Optional) Um eine Verbindung erneut zu autorisieren, aktivieren Sie das Kontrollkästchen neben der Verbindung und klicken Sie dann unten im Bildschirm auf **Erneut genehmigen**.
1. (Optional) Um eine Verbindung zu löschen, aktivieren Sie das Kontrollkästchen neben der Verbindung und klicken unten im Bildschirm auf **Löschen** und anschließend auf **Wirklich?**.
1. (Optional) Um sicherzustellen, dass die Verbindung zum Service erfolgreich hergestellt wurde, aktivieren Sie das Kontrollkästchen neben der Verbindung und klicken Sie dann unten im Bildschirm auf **Überprüfen**.
1. (Optional) Um aktive Szenarien anzuzeigen, die diese Verbindung verwenden, aktivieren Sie das Kontrollkästchen neben der Verbindung und klicken dann auf **Aktive Szenarien abrufen**. Sie können dann in der Liste Aktive Szenarien auf ein Szenario klicken, um zu diesem Szenario zu wechseln.

## Bearbeiten einer Verbindung

* [Bearbeiten einer Verbindung](#edit-a-connection-1)
* [Bearbeiten, Erneut autorisieren oder überprüfen](#edit-reauthorize-or-verify)
* [Fehlerbehebung](#troubleshooting)

Mit der Aktion **Bearbeiten** können Sie die Einstellungen einer bestehenden Verbindung vom Typ Veeva Vault, Adobe Workfront oder Workfront Planning ändern, z. B. ein Passwort, ein Client-Geheimnis, ein Vault-DNS oder eine Workfront-Instanz, ohne eine neue Verbindung zu erstellen. Szenarien verwenden dieselbe Verbindung, sodass Sie nichts neu zuordnen müssen.

Ihre Änderungen werden erst gespeichert, nachdem Workfront Fusion bestätigt hat, dass sie funktionieren. Wenn die neuen Werte abgelehnt werden, wird nichts gespeichert und die Verbindung funktioniert weiterhin mit den vorherigen Einstellungen.

Die Bearbeitung ist derzeit nur für Verbindungen zu den folgenden Apps verfügbar. Verbindungen für andere Apps haben keine Bearbeitungsaktion. Die Felder, die Sie für jeden Verbindungstyp bearbeiten können, finden Sie unter:

* [Veeva Vault-Verbindung bearbeiten](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Bearbeiten einer Workfront-Verbindung](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Bearbeiten einer Workfront Planning-Verbindung](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### Bearbeiten einer Verbindung

>[!IMPORTANT]
>
>* Sie benötigen die Berechtigung zum Anzeigen und Bearbeiten von Verbindungen im Team. Wenn Sie nicht über diese Berechtigung verfügen, ist die Option Bearbeiten nicht sichtbar.
>* Es wird empfohlen, die neuen Feldwerte vorzubereiten, bevor Sie mit diesem Prozess beginnen. Felder vom Typ „Kennwort“ werden nie angezeigt. Sie sind im Formular immer leer und müssen erneut eingegeben werden, auch wenn Sie etwas Anderes ändern.
>* Lassen Sie für Verbindungstypen, die ein Anmeldefenster öffnen, Popups für Fusion in Ihrem Browser zu.

1. Öffnen Sie die Seite **Verbindungen** des Teams.
1. Select : Das Kontrollkästchen der Verbindung, die Sie ändern möchten.

   Unten im Bildschirm wird eine Aktionsleiste mit den Optionen **Bearbeiten**, **Überprüfen**, **Erneut autorisieren**, **Aktive Szenarien abrufen** und **Löschen** angezeigt.
1. Klicken Sie auf **Bearbeiten**.

   Ein Formular wird mit dem Namen der Verbindung als Titel und den Feldern, die Sie ändern können, geöffnet und mit den aktuellen Werten ausgefüllt. Die Felder „Kennwort“ und „Geheimnis“ sind leer.
1. (Optional) Um erweiterte Felder zu ändern, wählen Sie **Erweiterte Einstellungen anzeigen** aus.
1. Ändern Sie die Werte und geben Sie alle leeren erforderlichen geheimen Daten erneut ein.
1. Klicken Sie auf **Speichern**.

   Fusion testet die Verbindung mit den neuen Werten. Dies dauert einige Sekunden.
1. (Bedingt) Wenn ein Anmeldefenster angezeigt wird, melden Sie sich an und genehmigen Sie den Zugriff. Das Fenster wird geschlossen und Fusion testet die Verbindung.

   Wenn die Prüfung erfolgreich ist, wird das Formular geschlossen, neben **Bearbeiten** wird ein grünes Häkchen angezeigt und die Liste wird aktualisiert. Die neuen Einstellungen werden gespeichert und von allen Szenarien ab ihrer nächsten Ausführung verwendet.

   Wenn die Prüfung fehlschlägt, bleibt das Formular geöffnet und zeigt den Grund an, z. B. „Überprüfung der Konten fehlgeschlagen“ oder einen Fehler von Veeva oder Adobe. Es wurde nichts gespeichert. Korrigieren Sie die Werte und klicken Sie erneut auf **Speichern** oder auf **Schließen**, um die vorherigen Einstellungen beizubehalten.

>[!TIP]
>
>Bevor Sie eine Verbindung bearbeiten, klicken Sie auf **Aktive Szenarien abrufen**, um zu sehen, welche Szenarien sie verwenden. Die Bearbeitung ändert diese Szenarien nicht, sie verwenden jedoch die neuen Einstellungen aus ihrer nächsten Ausführung.

### Bearbeiten, Erneut autorisieren oder überprüfen

| Aktion | Verwenden Sie sie, wenn | Funktion |
| --- | --- | --- |
| Bearbeiten | Eine Einstellung wurde geändert: ein neues Kennwort oder Client-Geheimnis, ein anderes Vault-DNS oder -Profil, eine andere Workfront-Instanz oder -Spur oder andere Bereiche. | Hiermit können Sie die Einstellungen ändern, die neuen Werte überprüfen und nur speichern, wenn die Prüfung erfolgreich war. |
| Erneut genehmigen | Die Einstellungen sind weiterhin korrekt, aber die Autorisierung ist abgelaufen oder wurde widerrufen. | Meldet sich mit den aktuellen Einstellungen erneut an. Nichts kann geändert werden. |
| Überprüfen | Sie möchten nur wissen, ob die Verbindung funktioniert. | Testet die Verbindung mit den aktuellen Einstellungen. Nichts ändert sich. |

### Fehlerbehebung bei der Verbindungsbearbeitung

| Symptom | Ursache und Lösung |
| --- | --- |
| Die Option Bearbeiten ist nicht sichtbar | Die Verbindung ist nicht für Veeva Vault, Adobe Workfront oder Workfront Planning vorgesehen, oder Sie sind nicht berechtigt, Verbindungen in diesem Team zu bearbeiten. |
| Das Formular zeigt „In dieser Verbindung gibt es nichts zu konfigurieren.“ | Der Verbindungstyp enthält keine bearbeitbaren Felder. |
| Das Formular zeigt „Überprüfung von Konten fehlgeschlagen“ oder einen Fehler von Veeva oder Adobe an | Die neuen Werte wurden abgelehnt, z. B. ein falsches Passwort oder Geheimnis, Vault-DNS, Profil, Instanzname oder Spur. Nichts wurde gerettet. Korrigieren Sie die Werte und speichern Sie erneut. |
| Nach dem Klicken auf Speichern für eine Anmeldeverbindung passiert nichts | Der Browser hat das Anmeldefenster blockiert. Popup-Fenster für Fusion zulassen und erneut speichern. |
| Sie haben das Anmeldefenster geschlossen, ohne es zu beenden | Nichts wurde gespeichert und die Verbindung behält ihre vorherigen Einstellungen bei. Das Formular meldet möglicherweise weiterhin, dass die Verbindung überprüft wurde, da Fusion die unveränderte Verbindung testet. Öffnen Sie erneut Bearbeiten , um die Änderung anzuwenden. |
| Das Speichern dauert mehrere Sekunden | Dies ist zu erwarten. Fusion testet die Verbindung vor dem Speichern mit den neuen Werten. |

## Erneuern einer Verbindung

Workfront Fusion erhält in der Regel für unbegrenzte Zeit Zugriffsrechte für einen bestimmten Dienst. Bei einigen Anwendungen muss die Zugriffsberechtigung nach einer bestimmten Zeit erneuert werden. In diesen Fällen werden Sie von Workfront Fusion kurz vor Ablauf der Zugriffsrechte per E-Mail benachrichtigt.

So erneuern Sie eine Verbindung:

1. Um den Bereich Verbindungen zu öffnen, klicken Sie im linken Navigationsbereich auf **Verbindungen** ![Verbindungssymbol](assets/connections-icon.png).
1. Suchen Sie die Verbindung, die Sie erneuern möchten.
1. Aktivieren Sie in der Zeile für diese Verbindung das Kontrollkästchen neben der Verbindung und klicken Sie dann unten auf dem Bildschirm auf **Erneut genehmigen**.

## Ressourcen

* Weitere Informationen zu Verbindungsmetadaten, beispielsweise Umgebung und Typ, finden Sie unter [Verbindungsmetadaten](/help/workfront-fusion/references/connections/connection-metadata.md).
