---
title: Webhooks bearbeiten
description: Sie können bestehende Webhooks für die Workfront- und Workfront Planning-Connectoren bearbeiten.
author: Becky
feature: Workfront Fusion
exl-id: 86849d21-5a74-43f7-9ccf-dff4421cc981
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '379'
ht-degree: 3%
---
# Webhooks bearbeiten

Sie können vorhandene Webhooks bearbeiten. Szenarien, die diese Webhooks verwenden, werden künftig die neue Konfiguration verwenden, sodass kein neuer Webhook mehr erstellt werden muss und dieser nicht manuell allen betroffenen Szenarien zugewiesen werden muss.

Webhooks können nur für die folgenden Connectoren bearbeitet werden:

* Workfront
* Workfront-Planung

>[!IMPORTANT]
>
>Beachten Sie beim Aktualisieren eines Webhooks Folgendes:
>
>* Der bearbeitete Webhook wird von Workfront-Ereignisabonnements als neues Abonnement behandelt. Der Verlauf der Ereignisabonnements wird für die vorherige Webhook-Konfiguration nicht beibehalten, da dies als separates Ereignisabonnement betrachtet wird.
>* Der Wechsel vom alten zum neuen Ereignisabonnement ist möglicherweise nicht perfekt synchronisiert. Es ist daher möglich, ein Ereignis zweimal zu erhalten (wenn das neue Abonnement vor dem alten abläuft) oder ein Ereignis zu verpassen (wenn das alte Abonnement vor dem Start des neuen abläuft).

## Webhook bearbeiten

Sie können Webhooks über ein Szenario oder die Webhooks-Liste bearbeiten.

### Webhook in einem Szenario bearbeiten

>[!NOTE]
>
>Diese Funktion ist nur für Szenarien mit einem Workfront- oder Workfront Planning Instant Trigger-Modul verfügbar.

1. Wechseln Sie zu dem Szenario, das den Webhook enthält, den Sie bearbeiten möchten.
1. Klicken Sie im Trigger-Modul des Szenarios auf das Dropdown-Menü neben dem Feld Webhook und wählen Sie **Element bearbeiten**.

   Das Konfigurationsfenster des Webhooks wird geöffnet und mit der vorhandenen Konfiguration gefüllt.

1. Nehmen Sie die gewünschten Änderungen am Webhook vor.
1. Klicken Sie auf **Speichern**, um den Webhook zu speichern und zu dem Modul zurückzukehren.

### Bearbeiten eines Webhooks über die Liste Webhooks

1. Wählen Sie in der linken Navigation **Webhooks** ![Webhooks-Symbol](assets/webhooks-icon.png) aus.
1. Aktivieren Sie das Kontrollkästchen neben dem Webhook, den Sie bearbeiten möchten.
1. Klicken Sie im blauen Banner unten auf dem Bildschirm auf **Bearbeiten**.
1. Nehmen Sie die gewünschten Änderungen am Webhook vor.
1. Klicken Sie auf **Speichern**, um den Webhook zu speichern und zur Webhooks-Liste zurückzukehren.

## Webhook-Priorität festlegen

Alle Szenarien in einem Worker-Pool nutzen eine Warteschlange gemeinsam. Wenn viele Szenarien um Worker konkurrieren, werden Nachrichten von einem Webhook mit höherer Priorität zuerst verarbeitet. Ein bereits laufender Durchlauf wird nicht unterbrochen.

Die Priorität eines Webhooks wurde in der Spalte **Priorität** auf der Seite **Webhooks** festgelegt. Teamadministratoren, Organisationsadministratoren und Organisationsverantwortliche können die Priorität eines Webhooks ändern.

Weitere Informationen finden Sie unter [Webhook-Priorität](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#webhook-priority) im Artikel Beschleunigen von Szenarien.
