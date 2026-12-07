---
content-type: reference
title: Konfigurieren von Szenario-Einstellungen
description: Sie können bestimmte Einstellungen für Szenarien im Bedienfeld Szenario-Einstellungen konfigurieren.
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2005'
ht-degree: 4%
---
# Konfigurieren von Szenario-Einstellungen

Sie können bestimmte Einstellungen für Szenarien im Bedienfeld Szenario-Einstellungen konfigurieren.

>[!NOTE]
>
>Workfront Fusion stellt den Szenario-Editor auf ein neues Erlebnis um. Während dieser Umstellung sind sowohl die klassischen als auch die neuen Erlebnisse verfügbar und Sie können jederzeit zwischen ihnen wechseln. Es wird empfohlen, die neue -Version zu verwenden. Weitere Informationen finden Sie unter [Neue und klassische Erlebnisse](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences) im Artikel Szenario-Editor.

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

## Szenarioeinstellungen öffnen

* [Szenarioeinstellungen in der neuen -Version öffnen (empfohlen)](#open-the-scenario-settings-in-the-new-experience-recommended)
* [Öffnen Sie die Szenario-Einstellungen in der klassischen -Version](#open-the-scenario-settings-in-the-classic-experience)

### Szenarioeinstellungen in der neuen -Version öffnen (empfohlen)

1. Klicken Sie im linken Bedienfeld auf **Szenarien**.
1. Suchen Sie das gewünschte Szenario und klicken Sie dann auf den Namen.
1. Klicken Sie auf eine beliebige Stelle im Szenario, um den Szenario-Editor aufzurufen.
1. Klicken Sie auf das Symbol **Szenarioeinstellungen** ![Symbol für Szenarioeinstellungen](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png) im Bereich Steuerelemente.

   Möglicherweise müssen Sie zunächst auf das Dreipunkt-Symbol im Bereich Steuerelemente klicken, um es anzuzeigen.

   Im angezeigten Bedienfeld [!UICONTROL Szenario-Einstellungen] können Sie verschiedene erweiterte Einstellungen für das Szenario konfigurieren.
1. Aktivieren oder deaktivieren Sie die Szenario-Einstellungen nach Bedarf. Siehe [Optionen für Szenario-Einstellungen](#scenario-settings-options) weiter unten.

### Öffnen Sie die Szenario-Einstellungen in der klassischen -Version

1. Klicken Sie im linken Bedienfeld auf **Szenarien**.
1. Suchen Sie das gewünschte Szenario und klicken Sie dann auf den Namen.
1. Klicken Sie auf eine beliebige Stelle im Szenario, um den Szenario-Editor aufzurufen.
1. Klicken Sie unten links auf der Seite auf das Zahnradsymbol.

   ![Szenario-Einstellungen](assets/scenario-settings-350x221.png)

   Im angezeigten Bedienfeld [!UICONTROL Szenario-Einstellungen] können Sie verschiedene erweiterte Einstellungen für das Szenario konfigurieren.
1. Aktivieren oder deaktivieren Sie die Szenario-Einstellungen nach Bedarf. Siehe [Optionen für Szenario-Einstellungen](#scenario-settings-options) weiter unten.

## Optionen für Szenarioeinstellungen

### Beschreibung

Hier können Sie eine Beschreibung für das Szenario eingeben, die in der Liste Szenarien angezeigt wird. Beschreibungen sind auf 240 Zeichen beschränkt.

Klicken Sie auf **[!UICONTROL Mit KI beschreiben]**, damit KI automatisch eine Beschreibung des Szenarios basierend auf den Modulen und der Konfiguration des Szenarios erstellt.

### [!UICONTROL Sequenzielle Verarbeitung]

Diese Option erzwingt, dass alle Ausführungen in der richtigen Reihenfolge erfolgen, und ist in erster Linie für Webhooks und für unvollständige Ausführungen relevant.

Wenn die sequenzielle Verarbeitung aktiviert ist, werden parallele Ausführungen des Szenarios deaktiviert.

**Sofortige Webhooks**: Wenn ein Webhook-Trigger als `instant` konfiguriert und die „sequenzielle Verarbeitung“ aktiviert ist, werden alle sofortigen Webhook-Payloads in der Reihenfolge ihrer Ankunft in die Warteschlange gestellt und verarbeitet. Dies kann nützlich sein, wenn Ereignisse von externen Systemen in einer exakten Reihenfolge verarbeitet werden.

>[!NOTE]
>
>Es kommt zu automatischen Verarbeitungsverzögerungen, da jede Payload verarbeitet wird, bevor die nächste gestartet wird.

Die sequenzielle Verarbeitung beschränkt ein Szenario auf jeweils einen Worker, was es verlangsamen kann. Weitere Informationen finden Sie unter [Sequenzielle Verarbeitung](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing) im Artikel Beschleunigen von Szenarien.

**Unvollständige Ausführungen**: Wenn auch „Unvollständige Ausführungen“ aktiviert ist und bei der Ausführung eines Szenarios ein Fehler auftritt, wird das Szenario angehalten. Eine der folgenden Situationen tritt dann auf:

* Wenn die Option für die sequenzielle Verarbeitung **aktiviert** ist, stoppt Workfront Fusion die Verarbeitung der bereits vorhandenen Sequenz, bis alle unvollständigen Ausführungen aufgelöst sind.
* Wenn die Option für die sequenzielle Verarbeitung **deaktiviert** ist, wird das Szenario weiterhin gemäß seinem Zeitplan ausgeführt, begleitet von wiederholten Versuchen, die unvollständigen Ausführungen erneut auszuführen.

  Weitere Informationen zu unvollständigen Ausführungen finden Sie unter [Anzeigen und Auflösen unvollständiger Ausführungen](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

  >[!NOTE]
  >
  >Die sequenzielle Verarbeitung kann die Ausführung eines Szenarios verzögern. Wenn sich noch unvollständige Ausführungen in der Warteschlange befinden, wenn die Ausführung eines Sofortszenarios oder eines geplanten Trigger festgelegt ist, wird dieses Szenario ausgeführt, nachdem alle Ausführungen abgeschlossen sind, bevor es in der Warteschlange abgeschlossen ist.
  >
  >Wenn der Anwendungsfall für Ihre Szenarien keine sequenzielle Verarbeitung erfordert, empfehlen wir, die Option für die sequenzielle Verarbeitung zu deaktivieren.

  Weitere Informationen zur Planung finden Sie unter [Szenario planen](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Daten sind vertraulich

Nachdem ein Szenario ausgeführt wurde, können Sie standardmäßig Informationen darüber anzeigen, welche Daten von Modulen im Szenario verarbeitet wurden. Wenn diese Informationen nicht gespeichert werden sollen, aktivieren Sie die Option [!UICONTROL Daten sind vertraulich].

>[!IMPORTANT]
>
>Wenn Sie diese Option aktivieren, kann es schwierig sein, Fehler zu beheben, die während der Ausführung eines Szenarios auftreten können.

### [!UICONTROL Speichern unvollständiger Ausführungen zulassen]

Diese Option bestimmt, wie Adobe Workfront Fusion bei einem Fehler während der Ausführung eines Szenarios weitergeht. Wenn diese Option aktiviert ist, wird das Szenario angehalten und in den Ordner „Unvollständige Ausführung“ verschoben. Dadurch haben Sie die Möglichkeit, das Problem zu beheben und die Ausführung von dort fortzusetzen, wo das Szenario gestoppt wurde. Wenn diese Option deaktiviert ist, wird die Ausführung des Szenarios gestoppt und eine Rollback-Phase gestartet.

Weitere Informationen zu unvollständigen Ausführungen finden Sie unter [Anzeigen und Auflösen unvollständiger Ausführungen](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

### Datenverlust aktivieren

Diese Option hat mit der Aktivierung von Datenverlust zu tun, wenn Workfront Fusion ein Bundle nicht in der Warteschlange der unvollständigen Ausführungen speichern kann (z. B. aufgrund von fehlendem Speicherplatz). Wenn diese Option aktiviert ist, gehen die Daten verloren, um Unterbrechungen bei der Ausführung des Gesamtszenarios zu verhindern. Dies ist nützlich für Szenarien, in denen die höchste Priorität die kontinuierliche Ausführung ist und die eingehenden fehlerhaften Daten nicht so wichtig sind.

Darüber hinaus kann es beim Ausführen eines Szenarios vorkommen, dass ein Modul auf eine Datei trifft, die größer ist als die maximal zulässige Größe. In diesem Fall wird Workfront Fusion gemäß der Einstellung der Option [!UICONTROL Datenverlust aktivieren] fortgesetzt und eine Warnmeldung wird angezeigt.

Weitere Informationen zu unvollständigen Ausführungen finden Sie unter [Anzeigen und Auflösen unvollständiger Ausführungen](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

Weitere Informationen zur maximalen Dateigröße finden Sie unter [Leitplanken für die Fusion-Leistung](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files).

Weitere Informationen zu Warnungen finden Sie unter [Fehlertypen](/help/workfront-fusion/references/errors/error-processing.md).

### [!UICONTROL Automatischer Commit]

Die Einstellung [!UICONTROL Automatischer Commit] gilt für Transaktionen und definiert, wie ein Szenario verarbeitet wird. Diese Einstellung ist für neue Szenarien standardmäßig aktiviert.

* **Ein:** Die Commit-Phase für jedes Modul beginnt unmittelbar nach Abschluss der Betriebsphase dieses Moduls. Die Daten werden sofort übergeben und können nicht wiederhergestellt werden, wenn ein Fehler auftritt.
* **Aus:** Es erfolgt kein Commit, bis die Vorgangsphase für alle Module im Szenario abgeschlossen ist.

Nicht jedes Modul unterstützt Transaktionen. Transaktionen werden nur von Modulen unterstützt, die mit dem Tag „ACID“ gekennzeichnet sind.

Deaktivieren Sie [!UICONTROL Automatisches Commit], wenn alle Module erfolgreich sein müssen, bevor Änderungen übernommen werden. Deaktivieren Sie sie beispielsweise, wenn bei einem Fehler in einem späteren Modul die von früheren Modulen vorgenommenen Änderungen rückgängig gemacht werden sollen.

Weitere Informationen darüber, wie sich die Commit-Einstellungen auf fehlgeschlagene Ausführungen auswirken, finden Sie unter [[!UICONTROL Letzten Commit-Trigger zulassen]](#commit-trigger-last) und [[!UICONTROL Speichern unvollständiger Ausführungen zulassen]](#allow-storing-of-incomplete-executions).

### [!UICONTROL Trigger zuletzt übertragen]

Die Einstellung [!UICONTROL Trigger für letzten Commit] steuert, wann das Trigger-Modul einen Commit durchführt. Diese Einstellung ist für neue Szenarien standardmäßig aktiviert.

* **Ein:** Der Trigger wird erst übertragen, nachdem der restliche Szenario-Durchgang erfolgreich war. Wenn ein Modul fehlschlägt, wird der Trigger nicht übertragen, sodass das fehlgeschlagene Element beim nächsten Durchlauf erneut aufgenommen wird.
* **Aus:** Der Trigger führt einen Commit zu einem früheren Zeitpunkt des Durchgangs aus. Ein Element, das später in der Ausführung fehlschlägt, kann ohne Vorankündigung übersprungen werden.

[!UICONTROL Trigger zuletzt übertragen], es sei denn, Sie haben einen bestimmten Grund, ihn zu deaktivieren. Deaktivieren Sie sie beispielsweise, wenn die erneute Verarbeitung eines fehlgeschlagenen Elements doppelte Nebenwirkungen verursachen würde.

### Maximale Zyklenanzahl

>[!NOTE]
>
>Sie müssen das Kontrollkästchen **Erweiterte Einstellungen anzeigen** aktivieren, um diese Option anzuzeigen.


Das Festlegen weiterer Zyklen kann nützlich sein, wenn Sie eine Verbindungsunterbrechung zu einem Drittanbieterdienst verhindern und sicherstellen möchten, dass alle Datensätze innerhalb einer Szenario-Ausführung verarbeitet werden.

* Wenn das Szenario mit einem Abrufintervall beginnt, definiert die Einstellung die maximale Anzahl von Triggern, die während der Ausführung des Szenarios zulässig ist.

  Weitere Informationen zum Abrufen von Triggern finden Sie unter [Abrufen von Triggern](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers) in der Übersicht über das Artikelmodul.

* Wenn das Szenario mit einem sofortigen Trigger beginnt, wird die Einstellung ignoriert und alle ausstehenden Ereignisse werden während einer einzigen Szenario-Ausführung verarbeitet, ein Ereignis pro Zyklus.

  Weitere Informationen zu Instant-Triggern finden Sie unter [Instant-Trigger](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers) in der Übersicht über das Artikelmodul.

* Wenn das Szenario nicht mit einem Trigger beginnt (Sofort-/Abrufintervall), wird immer die angegebene maximale Anzahl von Zyklen ausgeführt.

>[!BEGINSHADEBOX]

**Beispiele:** Workfront > [!UICONTROL Datensatz beobachten] überwacht neue Probleme, die auftreten, und Workfront >[!UICONTROL Objekt konvertieren] konvertiert die neue Anfrage in ein Projekt und weist ihr die entsprechende Vorlage zu.

![Szenario-Einstellungen](assets/new-scenario-settings-ex-1.png)

Eine Einstellung von [!UICONTROL weiteren Zyklen] wird nur angewendet, wenn Sie die Ausführung des Szenarios planen. Bei Verwendung der Schaltfläche [!UICONTROL Einmal ausführen] werden die Zykluseinstellungen berücksichtigt.

#### Die maximale Anzahl von Zyklen ist auf 1 festgelegt (Standard)

![Maximale Anzahl an Zyklen](assets/new-max-number-cycles.png)

Die maximale Anzahl von Zyklen im Modul Workfront > Datensätze überwachen ist auf `10` festgelegt.
Wenn 100 Anfragen an Workfront gesendet werden und das Feld Maximale Anzahl von Zyklen auf 10 festgelegt ist, werden 90 Dateien nach einer Szenario-Ausführung nicht verarbeitet. Die nächsten 10 Dateien werden im nächsten geplanten Szenario verarbeitet.

#### Die maximale Anzahl von Zyklen ist auf 10 festgelegt.

Die maximale Anzahl von Zyklen im Modul Workfront > Datensätze überwachen ist auf `10` festgelegt.

Wenn dem Dropbox-Ordner 100 Dateien hinzugefügt werden und die Option Maximale Anzahl an Zyklen auf 10 festgelegt ist, werden 10 Dateien während des ersten Zyklus verarbeitet, die nächsten 10 Dateien im zweiten Zyklus, die nächsten 10 Dateien im dritten Zyklus usw., bis alle Dateien verarbeitet sind.

Alle Dateien werden innerhalb eines Szenario-Durchgangs verarbeitet.

Die bereits ausgeführten Zyklen werden im Bereich Verlauf auf der Seite „Szenario-Details“ angezeigt.

Weitere Informationen zu dieser Seite finden Sie unter [Szenario-Details](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md).

>[!ENDSHADEBOX]

Informationen zur Verwendung der maximalen Anzahl von Zyklen mit sequenzieller Verarbeitung zur Steuerung der Ausführungsgeschwindigkeit eines Szenarios finden Sie unter [Sequenzieller Batch](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching) im Artikel Beschleunigungsszenarien.

### Anzahl aufeinander folgender Fehler

Definiert die maximale Anzahl aufeinander folgender Ausführungsversuche, bevor die Ausführung eines Szenarios deaktiviert wird (außer `DataError`, `DuplicateDataError`, `ModuleTimeoutError` und `ConnectionError`).

Weitere Informationen zu Fehlern finden Sie unter [Fehlertypen](/help/workfront-fusion/references/errors/error-processing.md).

>[!NOTE]
>
>Wenn ein Szenario mit einem sofortigen Trigger beginnt, wird die Einstellung ignoriert und das Szenario wird sofort deaktiviert, wenn der erste Fehler aufgetreten ist.

### Bei Warnung benachrichtigen / Bei Fehler benachrichtigen / Bei Deaktivierung des Szenarios benachrichtigen

Um eine Überschreibung auf Szenario-Ebene für einen Benachrichtigungstyp festzulegen, aktivieren oder deaktivieren Sie das Kontrollkästchen neben dem Benachrichtigungstyp.

Informationen zu Benachrichtigungseinstellungen, einschließlich Überschreibungen auf Szenario-Ebene, finden Sie unter [Benachrichtigungsoptionen festlegen](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md).

### Temporäre Debug-Protokolle

>[!NOTE]
>
>* Temporäre Debug-Protokolle sind nur im neuen Szenario-Designer verfügbar und nur, wenn die Funktion für Ihre Organisation aktiviert ist.
>* Das Ändern der Einstellung erfordert die Berechtigung zum Bearbeiten des Szenarios.

Anfrage- und Antwortdetails werden nicht für jede geplante oder ausgelöste Ausführung gespeichert, da sie viel Speicher benötigen. Einmal ausführen sorgt dafür, dass sie immer beibehalten werden.

Um Anfrage- und Antwortdetails für die regulären Ausführungen des Szenarios zu erfassen, wählen Sie aus, wie lange sie erfasst werden sollen:

* Für die nächste 1 Stunde
* Für den nächsten Tag
* Für die nächste Ausführung
* Für die nächsten 10 Durchgänge

Die Änderung gilt sofort. Sie müssen das Szenario nicht speichern.

Während temporäre Debug-Protokolle aktiviert sind, zeigt die Einstellung an, wann sie bis zum aktiviert bleiben, oder wie viele Durchläufe noch übrig sind. Um die Erfassung von Anfrage- und Antwortdetails zu beenden, klicken Sie auf **Deaktivieren**.

Debug-Protokolle werden automatisch deaktiviert, wenn die Zeit oder die Anzahl der Ausführungen verbraucht ist. Jeder Durchgang zählt, einschließlich geplanter Durchgänge, bei denen keine neuen Daten gefunden werden.

>[!NOTE]
>
>Temporäre Debug-Protokolle sind nur in der neuen -Version verfügbar und nur, wenn die Funktion für Ihre Organisation aktiviert ist. Um diese Einstellung zu ändern, benötigen Sie die Berechtigung zum Bearbeiten des Szenarios.

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### Arbeitspool

>[!NOTE]
>
>Diese Einstellung ist nur sichtbar, wenn die beiden folgenden Bedingungen erfüllt sind:
>
>* Sie sind ein Organisationsadministrator oder -besitzer
>* Mit Ihrer Organisation ist mehr als ein Worker-Pool verknüpft

Mit dieser Einstellung wird das Szenario einem bestimmten mit Ihrer Organisation verknüpften Worker-Pool zugewiesen, sodass Sie Ressourcen für Szenarien mit hoher Priorität reservieren können.

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
