---
title: Der Szenario-Editor
description: Mit dem Szenario-Editor können Sie Szenarien in einer visuellen Benutzeroberfläche erstellen und bearbeiten.
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '3658'
ht-degree: 4%
---
# Der Szenario-Editor

Mit dem Szenario-Editor können Sie Szenarien in einer visuellen Benutzeroberfläche erstellen und bearbeiten.

Das neue Szenario-Editor-Erlebnis:

![Neuer Szenario-Editor](assets/scenario-editor-new.png)

Das klassische Szenario-Editor-Erlebnis

![Szenario-Editor](assets/scenario-editor.jpg)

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

## Neue und klassische Erlebnisse

Workfront Fusion stellt den Szenario-Editor auf ein neues Erlebnis um. Während dieser Umstellung sind sowohl die klassischen als auch die neuen Erlebnisse verfügbar und Sie können jederzeit zwischen ihnen wechseln. Es wird empfohlen, die neue -Version zu verwenden.

Das neue Erlebnis umfasst:

* Eine neu gestaltete Arbeitsfläche mit Kartenmodulen, einer Minikarte und Zoom-Steuerelementen.
* Neue Szenario-Editor-Steuerelemente, einschließlich Suchen und Ersetzen, Ausschnitte und Rückgängig/Wiederholen.
* Eine Ask AI-Schaltfläche.
* Eine aktualisierte Connector-Auswahl mit Kategoriennavigation und der Möglichkeit, Favoriten inline zu markieren.
* Ein Dunkelmodus, der Ihrer Erscheinungsbildeinstellung folgt.
* Designer-Einstellungen, mit denen Sie den Hintergrund der Arbeitsfläche, den Link-Stil, die Textgröße und mehr anpassen können.
* Ihr eigenes Layout eines Szenarios, das Sie anordnen können, ohne das Szenario für andere Benutzer zu ändern.
* Favoriten, die Sie im Modul-Browser starten können.
* Anmerkungen, die Sie an einer beliebigen Stelle auf der Arbeitsfläche hinzufügen können.
* Die Möglichkeit, einen Router zu falten, um seine Routen auszublenden.
* [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md), ein Bedienfeld, das die Ausführung eines Szenarios direkt anzeigt.
* Verschiedene Entwickler-Tools, die jetzt im Szenario-Editor integriert sind.
* Temporäre Debug-Protokolle, die Sie in den Szenario-Einstellungen aktivieren können.
* Eine Suche, die nach Modulnamen, zugeordneten Werten, Moduleinstellungen und Filterbedingungen sowie Tastaturbefehlen für gängige Bereichsaktionen sucht.

So wechseln Sie zwischen den klassischen und neuen Erlebnissen:

1. Suchen Sie im Szenario-Editor den Umschalter **[!UICONTROL Neues Design ausprobieren]** in der oberen rechten Ecke.
1. Klicken Sie auf den Umschalter, um zur neuen Version zu wechseln.
1. Um zum klassischen Erlebnis zurückzukehren, klicken Sie erneut auf den Umschalter.

Das Szenario wird beim Umschalten neu geladen. Ihre Auswahl wird für Ihre Benutzerin bzw. Ihren Benutzer gespeichert, sodass das Erlebnis, das Ihre Teammitglieder sehen, dadurch nicht verändert wird. Ein Wechsel ändert nichts am Szenario selbst.

Wenn der Umschalter nicht angezeigt wird, ist das neue Erlebnis für Ihre Organisation möglicherweise noch nicht verfügbar. Wenden Sie sich an Ihren Workfront Fusion-Administrator.

## Szenario-Editor in der neuen -Version verwenden (empfohlen)

* [Öffnen Sie den Szenario-Editor und fügen Sie ein Modul hinzu:](#open-the-scenario-editor-and-add-a-module)
* [Verfügbare Szenario-Editor-Aktionen](#available-scenario-editor-actions)

### Öffnen Sie den Szenario-Editor und fügen Sie ein Modul hinzu:

1. Klicken Sie auf **[!UICONTROL Szenarien]** ![Szenarios-Symbol](assets/scenarios-icon.png) im linken Bedienfeld.
1. Klicken Sie auf das Platzhaltermodul, um die Liste der Apps und Services zu öffnen.
1. Select : Die App oder der Service, mit der bzw. dem Sie beginnen möchten:

   * Mithilfe des Bedienfelds auf der linken Seite nach Kategorie suchen ([!UICONTROL Favoriten], [!UICONTROL Alle Apps], [!UICONTROL Adobe Workfront], [!UICONTROL Adobe Firefly Services], [!UICONTROL Adobe Creative &amp; Content], [!UICONTROL Adobe Cloud Services], [!UICONTROL Generative KI] oder [!UICONTROL Integriert]).
   * Geben Sie einen Begriff in das Suchfeld ein, um die Liste zu filtern.
   * Um einen Connector zu Ihren Favoriten hinzuzufügen, bewegen Sie den Mauszeiger über den Connector und klicken Sie dann auf das Sternsymbol neben dem Connector.

   Detaillierte Informationen zum Konfigurieren eines Moduls finden Sie unter [Modul konfigurieren](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Verfügbare Szenario-Editor-Aktionen

* [Bearbeiten von Aktionen](#editing-actions)
* [Planung](#scheduling)
* [Steuerelemente](#controls)
* [Tools](#tools)
* [Favoriten](#favorites)
* [Ask AI](#ask-ai)
* [Navigation auf der Arbeitsfläche](#canvas-navigation)
* [Canvas-Anzeige](#canvas-display)
* [Designer-Einstellungen](#designer-settings)
* [Ihr eigenes Layout eines Szenarios](#your-own-layout-of-a-scenario)
* [Tastaturbefehle](#keyboard-shortcuts)

#### Bearbeiten von Aktionen

Diese Aktionen sind am oberen Bildschirmrand und nicht in der unteren Symbolleiste verfügbar.

![Bildschirmanfang](assets/top-bar-new.png)

| Aktion | Details |
| ---------- | ---------- |
| Szenarioname | Der Name des Szenarios wird oben links im Bildschirm angezeigt. Um das Szenario umzubenennen, klicken Sie auf den Namen und geben Sie einen neuen ein. |
| Kompakte Ansicht | Schalten Sie eine Ansicht um, in der Module auf der Arbeitsfläche auf kleine Kacheln verkleinert, das Raster gestrafft und lange Modulnamen umgebrochen werden, anstatt abgeschnitten zu werden. Beim Wechseln der Ansicht wird das Szenario nicht neu geladen. Die Auswahl der kompakten Ansicht wird nur für Sie gespeichert. Weitere Informationen finden Sie unter [Ihr eigenes Layout eines Szenarios](#your-own-layout-of-a-scenario). |
| Designer-Einstellungen | Öffnen Sie das Bedienfeld Designer-Einstellungen , um das Aussehen der Arbeitsfläche und das Layout von Szenarien anzupassen. Weitere Informationen finden Sie unter [Designer-Einstellungen](#designer-settings). Das Zahnradsymbol befindet sich neben dem Umschalter **[!UICONTROL Kompakte Ansicht]**. |
| Feedback | Feedback zum neuen Erlebnis senden. Diese Schaltfläche befindet sich in der rechten oberen Ecke des Szenario-Editors neben dem Umschalter Ansicht komprimieren . |
| Symbol „Rückgängig“ </br>![Symbol „Rückgängig“](assets/undo-icon.png) | Macht die letzten Aktionen rückgängig, die letzten zuerst. Sie können Aktionen nur in der aktuellen Sitzung rückgängig machen. |
| Symbol &quot;</br>![Wiederholen“](assets/redo-icon.png) | Wiederholen Sie die letzten Aktionen. Sie können Aktionen nur in der aktuellen Sitzung wiederholen. |
| Verlauf </br>![Symbol „Verlauf bearbeiten“](assets/edit-history-icon.png) | Protokoll der in dieser Sitzung vorgenommenen Änderungen anzeigen. Sie können auch alle Sitzungsänderungen rückgängig machen. |

#### Planung

![Bedienfeld „Planung“](assets/new-scheduling-area.png)

| Aktion | Details |
| ---------- | ---------- |
| Einmal ausführen | „Einmal ausführen“ ist im neuen Design nur als Symbol verfügbar. Bewegen Sie den Mauszeiger über das Symbol, um die QuickInfo **[!UICONTROL Einmal ausführen]** anzuzeigen. Hier können Sie das Szenario testen und überprüfen, ob es wie erwartet ausgeführt wird, bevor Sie es aktivieren |
| Aktivierungsschalter | Aktivieren oder Deaktivieren des Szenarios. Nach der Aktivierung wird das Szenario gemäß seinem Zeitplan ausgeführt. |
| Szenario planen | Standardmäßig wird alle 15 Minuten ein Szenario mit einem Trigger „Abfrage“ ausgeführt. Sie können dies ändern, indem Sie festlegen, wann und wie oft ein aktiviertes Szenario ausgeführt wird. Abgerufene Fusionsszenarien können so geplant werden, dass sie alle 5 Minuten ausgeführt werden. Weitere Informationen finden Sie unter [Szenario planen](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Steuerelemente

Möglicherweise müssen Sie auf das Dreipunkt-Symbol im Bereich Steuerelemente klicken, um einige dieser Steuerelemente anzuzeigen.

![Bedienfeld „Steuerelemente“](assets/controls-new.png)

| Aktion | Details |
| ---------- | ---------- |
| Speichern Sie. <p>![Symbol „Speichern“](assets/save-icon-new.png)</p> | <p>Nach dem Speichern Ihres Szenarios wird eine neue Version unter dem Dreipunkt-Menü verfügbar sein, falls Sie in Zukunft darauf zugreifen müssen. Zuvor gespeicherte Szenario-Versionen sind nach der Erstellung der nächsten Szenario-Version 60 Tage lang verfügbar. </p><p>Um den Szenario-Versionsverlauf über 60 Tage hinaus für Audit-Zwecke aufzubewahren, empfehlen wir, eine Blueprint des Szenarios an einem anderen Speicherort zu speichern und zu archivieren.</p> |
| Szenario-Einstellungen <p>Symbol für ![Szenario-Einstellungen](assets/scenario-settings-icon-new.png)</p> | Das Bedienfeld Szenario-Einstellungen enthält erweiterte Einstellungen für das Szenario. Weitere Informationen zu den verfügbaren Einstellungen finden Sie unter [Szenario-Einstellungen konfigurieren](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). Anfrage- und Antwortdetails werden nicht für jeden Durchgang gespeichert. Um sie für die regulären Ausführungen des Szenarios zu erfassen, aktivieren Sie die temporären Debug-Protokolle. Weitere Informationen finden Sie unter [Temporäre Debugging-Protokolle](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs). |
| Anmerkungen <p>![Symbol für Anmerkungen](assets/notes-icon-new.png)</p> | Machen Sie sich Notizen zum Szenario. Andere Benutzende können diese Notizen anzeigen, wenn sie sich im Szenario befinden. In der neuen -Version können Sie eine Notiz an einer beliebigen Stelle auf der Arbeitsfläche platzieren und diese Schaltfläche zum Ein- oder Ausblenden aller Notizen verwenden. Weitere Informationen finden Sie unter [Hinzufügen von Anmerkungen zu einem Szenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md). |
| Automatisch ausrichten <p>![Symbol für automatische Ausrichtung](assets/auto-align-icon-new.png)</p> | Automatische Ausrichtung der Module in Ihrem Szenario. Die Abstände werden durch die Einstellung **[!UICONTROL Abstände für die automatische Ausrichtung]** in den [Designer-Einstellungen](#designer-settings) festgelegt. Durch die automatische Ausrichtung wird nur das eigene Layout geändert, nicht aber das Layout, das andere Benutzer sehen. Weitere Informationen finden Sie unter [Ihr eigenes Layout eines Szenarios](#your-own-layout-of-a-scenario). |
| Suchen <p>![Suchsymbol](assets/search-modules-icon-new.png)</p> | Suche öffnen (drücken Sie **Strg+K** unter Windows oder **⌘K** unter Mac). Die Suche findet Module nach Namen oder ID. Er findet auch jeden zugeordneten Wert, jede Moduleinstellung und jede Filterbedingung im Szenario. Jedes Ergebnis zeigt an, wo die Übereinstimmung gefunden wurde, z. B. _Mapper ・ Genehmigungs-ID_, wobei der übereinstimmende Text hervorgehoben ist. Filter werden in ihrem eigenen Abschnitt aufgelistet. Um jeden Ort zu finden, der einen Wert verwendet, fügen Sie einen Verweis ein, z. B. `{{1.name}}`. Die Suche findet genau diesen Verweis, aber nicht `{{21.name}}` oder `{{1.names}}`. Klicken Sie auf ein Ergebnis, um das Modul oder den Filter zu öffnen. Das entsprechende Feld wird kurz hervorgehoben und in der Ansicht eingeblendet. Wenn Sie mit den Pfeiltasten durch die Filterergebnisse navigieren, zeigt die Arbeitsfläche den Filter und die beiden Module an, die er verbindet. <!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| Suchen und Ersetzen <p>![Symbol „Suchen und Ersetzen“](assets/find-and-replace-icon-new.png)</p> | <p>Variablen, zugeordnete Wertquellen oder Verbindungen in den Modulen des Szenarios suchen und ersetzen. Verwenden Sie die Registerkarten für Folgendes:</p><ul><li>Ersetzen Sie eine zugeordnete Variable im gesamten Szenario oder in einem Modul.</li><li>Ordnen Sie Verweise von einem Quellmodul einem anderen neu zu.</li><li>Kopieren Sie eine Verbindung zu einem oder allen kompatiblen Modulen aus derselben App.</li></ul><p>Das Bedienfeld zeigt eine Vorschau der Module an, die betroffen sind, bevor Sie die Änderung vornehmen. Select eine Zeile in der Vorschau, um zu diesem Modul auf der Arbeitsfläche zu wechseln.</p> <p>Weitere Informationen finden Sie unter [Variablen, Quellen und Verbindungen in einem Szenario suchen und ersetzen](/help/workfront-fusion/manage-scenarios/find-and-replace.md).</p> |
| Snippets <p>![Snippets-Symbol](assets/snippets-icon-new.png)</p> | <p>Snippets sind Szenarioabschnitte, die als Einheit gespeichert werden. Um eines zu erstellen, wählen Sie Module aus und speichern Sie sie als Snippet. Im Snippets-Bedienfeld können Sie Snippets suchen, taggen, in der Vorschau anzeigen, anheften, sortieren, per Drag-and-Drop ziehen und importieren und exportieren. Sie können Snippets für Teams oder Organisationen freigeben oder eine Kopie direkt an einen anderen Benutzer senden. Freigegebene Snippets werden auf ihrer eigenen Registerkarte angezeigt.</p> <p>Weitere Informationen finden Sie unter [Szenarioabschnitte mit Ausschnitten speichern und wiederverwenden](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md).</p> |
| Fluss erläutern <p>![Flusssymbol erläutern](assets/explain-flow-icon-new.png)</p> | Zeigen Sie eine Animation an, in der bewegte Punkte zeigen, wie Daten durch das Szenario fließen. |
| Blueprint exportieren <p>![Symbol „Blueprint exportieren“](assets/export-blueprint-icon-new.png)</p> | Exportiert einen Blueprint des aktuellen Szenarios. Weitere Informationen finden Sie unter [Module oder Szenarien kopieren](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| Als Headless-Vorlage exportieren <p>![Als Headless-Vorlagensymbol exportieren](assets/export-as-headless-template-icon-new.png)</p> | Exportieren Sie das Szenario als Headless-Vorlage. |
| Blueprint importieren <p>![Blueprint-Symbol importieren](assets/import-blueprint-icon-new.png)</p> | Importieren Sie eine zuvor exportierte Szenario-Blueprint. Weitere Informationen finden Sie unter [Module oder Szenarien kopieren](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| DevTool <p>![DevTool-Symbol](assets/devtool-icon-new.png)</p> | Mit dem DevTool können Sie alle manuellen Ausführungen Ihres Szenarios überprüfen, alle ausgeführten Vorgänge überprüfen und die Details jedes durchgeführten API-Aufrufs anzeigen. Sie können sehen, welches Modul, welcher Vorgang oder welche einzelne Antwort den Fehler verursacht hat, und dieses Wissen verwenden, um Ihr Szenario zu verfeinern. Weitere Informationen finden Sie unter [Szenario debuggen](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Frühere Versionen <p>![Symbol für frühere Version](assets/previous-version-icon-new.png)</p> | Frühere Versionen dieses Szenarios anzeigen. Weitere Informationen finden Sie unter [Szenario-Versionen anzeigen und verwalten](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md). |

#### Tools

![Bedienfeld „Tools“](assets/tools-new.png)

| Aktion | Details |
| ---------- | ---------- |
| Flusssteuerung | Konfigurieren Sie Einstellungen, um den Datenfluss durch das Szenario zu steuern. Weitere Informationen finden Sie unter [Flusskontrolle](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Tools | Der Abschnitt Tools enthält mehrere nützliche Module, die Ihre Szenarien verbessern können. Weitere Informationen finden Sie unter [Tools](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Text-Parser | Verwenden Sie das Text-Parser-Tool, um Text zur Verwendung in anderen Szenario-Modulen zu analysieren. Weitere Informationen finden Sie unter [Text-Parser](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favoriten

![Bedienfeld „Favoriten“](assets/favorites-new.png)

Sie können Favoriten verwenden, um schnell auf die häufig verwendeten Apps zuzugreifen.

So starten Sie eine App:

1. Klicken Sie mit der rechten Maustaste auf eine leere Stelle auf der Arbeitsfläche und wählen Sie **[!UICONTROL Modul hinzufügen]**, um den Modul-Browser zu öffnen.
1. Select der Stern neben dem App-Namen.

   Gestartete Apps werden in der Liste **[!UICONTROL Favoriten]** oben im Modul-Browser und im Abschnitt **[!UICONTROL Favoriten]** in der unteren Symbolleiste angezeigt.

Um eine App aus Ihren Favoriten zu entfernen, wählen Sie erneut ihren Stern aus.

| Aktion | Details |
| ---------- | ---------- |
| Ihre Lieblings-Apps | Die von Ihnen gestarteten Apps werden hier gezeigt. |
| Favoritensymbol hinzufügen | Klicken Sie auf dieses Symbol, um eine andere App auszuwählen, die zum Abschnitt Favoriten hinzugefügt werden soll. |
| Overflow-Symbol | Wenn Sie mehr Favoriten haben, als in die Symbolleiste passen, wird ein Überlaufsymbol (drei Punkte) angezeigt, damit Sie auf den Rest zugreifen können. |

Beachten Sie Folgendes:

* Sie haben eine Favoritenliste für alle Ihre Organisationen. Es führt Sie über Browser und Geräte hinweg.
* Sie können integrierte Tools wie Fluss-Steuerung und Tools starten. Sie werden in der Liste **[!UICONTROL Favoriten]** des Modul-Browsers angezeigt. Die Symbolleiste enthält bereits Schaltflächen für sie.
* Eine benutzerdefinierte App, die nur in einer Organisation vorhanden ist, wird nur in dieser Organisation in Ihren Favoriten angezeigt.
* Ihre Favoriten beginnen leer. Favoriten, die Sie vor dieser Änderung markiert haben, wurden nicht übernommen.

#### Ask AI

![Schaltfläche „KI fragen“](assets/ask-ai-new.png)

Klicken Sie auf **KI bitten**, um den KI-Assistenten von Adobe zu öffnen. Diese Option ist möglicherweise aufgrund der KI-Einstellungen Ihres Unternehmens nicht verfügbar.

#### Navigation auf der Arbeitsfläche

![Navigationssteuerelemente der Arbeitsfläche](assets/canvas-navigation-new.png)

| Aktion | Details |
| ---------- | ---------- |
| Vergrößern/Verkleinern | Vergrößern oder Verkleinern der Arbeitsflächenansicht. |
| Focus | Kehren Sie zu einer Ansicht zurück, die zu Ihrem gesamten Szenario auf dem Bildschirm passt. |
| Minikarte | Zeigen Sie eine Miniaturansicht mit einer Übersicht des gesamten Szenarios an. Die Minikarte zeigt Ihren aktuellen Viewport. Klicken oder ziehen Sie, um sich auf der Arbeitsfläche zu bewegen. |

#### Canvas-Anzeige

Die neue Arbeitsfläche ändert auch das Aussehen von Szenarien.

| Funktion | Details |
| ---------- | ---------- |
| Modulkarten | Jedes Modul ist eine horizontale Karte, die das App-Symbol, den Modulnamen, die Beschreibung und die Modul-ID anzeigt. Router werden als kompakte Verzweigungskachel angezeigt, und Anweisungen werden als Karten mit kleinem Akzent angezeigt. |
| Links | Die Verknüpfungen zwischen den Modulen sind gekrümmt und enden in Pfeilspitzen, die die Richtung zeigen. Fehler-Handler-Links sind gestrichelt dargestellt. |
| Modulstatus | Die Indikatoren Grün, Gelb und Rot zeigen den Status der einzelnen Module an. |
| Zoom-Detail | Kartendetails werden beim Vergrößern angezeigt. Beim Verkleinern vereinfachen Module die Symbole, sodass Sie immer noch das gesamte Szenario sehen können. |
| Falten eines Routers | Im Bearbeitungsmodus können Sie einen Router falten, um seine Routen auszublenden. Weitere Informationen finden Sie unter [Router falten](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router). |
| Dunkler Modus | Die Arbeitsfläche entspricht der Einstellung für Ihr dunkles Erscheinungsbild in Ihren Adobe-Voreinstellungen, einschließlich Modulkarten, Links, Bedienfeldern, Steuerelementen und Statusinformationen. |
| Modul oder Filter öffnen | Wenn Sie ein Modul öffnen, bewegt sich die Arbeitsfläche nicht mehr. Stattdessen erhält das Modul eine sich bewegende gestrichelte Kontur. Wenn Sie einen Filter öffnen, erhält dessen Beschriftung auf der Verbindung dieselbe Kontur. Die Konturfarbe passt sich der Modulfarbe an und passt sich automatisch an, sodass sie im Hell- und Dunkelmodus sichtbar bleibt. |
| Rechtes Bedienfeld | Die Moduleinrichtung, die Modulinspektion, der Modul-Browser, Suchen und Ersetzen, Snippets, [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md) und Anfrage- und Antwortdetails werden im selben Bedienfeld auf der rechten Seite der Arbeitsfläche geöffnet. </br>Um die Größe des Bereichs zu ändern, ziehen Sie den linken Rand, um ihn breiter oder schmaler zu machen, oder doppelklicken Sie auf den Rand, um zur Standardbreite zurückzukehren. Ihre Breite wird gespeichert, auch wenn Sie sich über einen anderen Browser anmelden. Auf einem kleineren Bildschirm passt das Bedienfeld automatisch an das Fenster. Während ein Bedienfeld maximiert wird, können Sie seine Breite nicht ändern. |

#### Designer-Einstellungen

Designer-Einstellungen ändern das Aussehen und Verhalten des neuen Szenario-Editors. Ihre Einstellungen werden für Ihre Benutzenden gespeichert und gelten für jedes Szenario. Sie folgen Ihnen über Browser und Geräte hinweg. Sie ändern nie ein Szenario oder das, was Ihre Teammitglieder sehen. Die Einstellungen sind auch verfügbar, wenn Sie eine Ausführung im Verlauf und in unvollständigen Ausführungen anzeigen.

Klicken Sie zum Öffnen der Designer-Einstellungen auf die Zahnradschaltfläche neben **[!UICONTROL Kompakte Ansicht]**.

![Symbol für Designer-Einstellungen](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>Wenn diese Schaltfläche nicht angezeigt wird, hat Ihr Unternehmen diese Funktion nicht aktiviert.

Canvas-Einstellungen:

| Einstellung | Details |
| ---------- | ---------- |
| [!UICONTROL Hintergrundmuster] | Select-Punkte, ein Raster oder kein Muster. |
| [!UICONTROL Hintergrundfarbe] | Select ist standardmäßig grau, eine von sieben Farben wird als Kreise angezeigt, oder **[!UICONTROL Benutzerdefinierte Farbe]**. Workfront Fusion verwendet zur besseren Lesbarkeit einen hellen oder dunklen Farbton. |
| [!UICONTROL Hintergrundfarbe] | Select **[!UICONTROL subtil]**, **[!UICONTROL normal]** oder **[!UICONTROL strong]**. |
| [!UICONTROL Hoher Kontrast] | Einschalten, um den Kontrast der Arbeitsfläche zu erhöhen. |
| [!UICONTROL Minimap] | Ein- oder Ausblenden der Minikarte in der unteren rechten Ecke der Arbeitsfläche. |
| [!UICONTROL Beim Ziehen am Raster ausrichten] | Fangen Sie Module am Raster an, wenn Sie sie ziehen. Dies erfordert ein Punkte- oder Rasterhintergrundmuster. |
| [!UICONTROL Modul-IDs anzeigen] | Zeigt die ID der einzelnen Module auf der Arbeitsfläche an. |

Layout-Einstellungen:

| Einstellung | Details |
| ---------- | ---------- |
| [!UICONTROL Abstand für automatische Ausrichtung] | Select **[!UICONTROL eng]**, **[!UICONTROL normal]** oder **[!UICONTROL locker]**. Während Sie bearbeiten, wird die Arbeitsfläche sofort neu angeordnet. Andernfalls wird der Leerraum beim nächsten automatischen Ausrichten angewendet. |
| [!UICONTROL Link-Stil] | <p>Select **[!UICONTROL gekrümmt]** oder **[!UICONTROL gerade]**. Gerade Glieder haben abgerundete Ecken.</p><p>Diese Einstellung wird im EMS-Markenerlebnis nicht angezeigt, wo Links als Punktreihe angezeigt werden.</p> |
| [!UICONTROL Textgröße] | Select **[!UICONTROL Klein]**, **[!UICONTROL Normal]** oder **[!UICONTROL Groß]**. |

Um alle Einstellungen auf ihre ursprünglichen Werte zurückzusetzen, klicken Sie unten in den Designer-Einstellungen auf **[!UICONTROL Auf Standardeinstellungen zurücksetzen]**.

#### Ihr eigenes Layout eines Szenarios

In der neuen -Version wird die Art und Weise, wie Sie ein Szenario anordnen, nur für Sie gespeichert. Die folgenden Aktionen ändern nur Ihr eigenes Layout:

* Module werden verschoben
* Automatisch ausrichten
* Ein- oder Ausschalten der kompakten Ansicht
* Router ein- oder ausklappen

Diese Änderungen werden automatisch gespeichert. Sie zählen nicht als Änderung am Szenario, sie zeigen keine Warnung vor nicht gespeicherten Änderungen an und sie erstellen keine neue Szenarioversion. Das Hinzufügen, Entfernen und Einrichten von Modulen ändert weiterhin das Szenario für alle.

Beachten Sie Folgendes:

* Rückgängig und Wiederholen gelten für Änderungen am Szenario, nicht für verschobene Module.
* Wenn Sie nur Lesezugriff auf ein Szenario haben, können Sie die kompakte Ansicht dennoch aktivieren oder deaktivieren und Router ausklappen. Zum Verschieben von Modulen benötigen Sie Bearbeitungszugriff.
* Verlauf und unvollständige Ausführungen zeigen Ihre Anordnung des Szenarios.
* Ein Szenario wird im selben Browser auf der Zoom-Ebene und an der Position, an der Sie es belassen haben, wieder geöffnet.

##### Layout freigeben

Der Abschnitt **[!UICONTROL Mein Layout]** in den Einstellungen für Designer bietet die folgenden Optionen:

| Option | Details |
| ---------- | ---------- |
| [!UICONTROL Standardlayout festlegen] | Speichert Ihre Anordnung als Standard-Layout des Szenarios, das Benutzende sehen, bis sie das Szenario selbst anordnen. Dadurch wird auch das Szenario gespeichert. Sie benötigen Bearbeitungszugriff auf das Szenario. |
| [!UICONTROL Auf freigegebenes Layout zurücksetzen] | Verwirft Ihre Anordnung und zeigt das Standard-Layout des Szenarios an. Diese Option wird erst angezeigt, nachdem Sie das Szenario selbst arrangiert haben. |

##### Inhaber des Standardlayouts

Dem Benutzer, der zuletzt **[!UICONTROL Standardlayout festlegen]**, gehört das Standardlayout. Normalerweise ist dies der Benutzer, der das Szenario erstellt hat. Wenn der Eigentümer bzw. die Eigentümerin Module verschiebt, ändert sich das Standard-Layout für alle. Im Abschnitt **[!UICONTROL Mein Layout]** wird der Besitzer informiert: „Sie legen das Standardlayout dieses Szenarios fest, sodass Ihre Änderungen es für alle aktualisieren.“

Die klassische Benutzeroberfläche zeigt immer das Standard-Layout an.

#### Tastaturbefehle

Diese Tastaturbefehle helfen Ihnen, in Bereichen zu arbeiten, ohne die Maus zu bewegen.

| Tastaturbefehl (Mac/Windows) | Funktion |
| ---------- | ---------- |
| **⌘Eingabetaste** / **Strg + Eingabetaste** | Bestätigt das geöffnete Bedienfeld (identisch mit **OK**). Funktioniert bei der Eingabe. Wenn kein Bedienfeld geöffnet ist, führt das Szenario einmal aus. |
| **ESC** | Schließt das geöffnete Bedienfeld, ohne zu speichern. Wenn das Zuordnungsbedienfeld geöffnet ist, wird nur dieses Bedienfeld geschlossen. |
| **⌥←** / **⌥→** (Mac), **Alt + ←** / **Alt + →** (Windows) | Bestätigt das Bedienfeld und öffnet das vorherige oder nächste Modul. Auch verfügbar als die Schaltflächen **‹ ›** in der Panel-Kopfzeile. Funktioniert, wenn sich der Cursor nicht in einem Textfeld befindet. |
| **⌘Umschalt + Eingabetaste** / **Strg + Umschalt + Eingabetaste** | Bestätigt das geöffnete Bedienfeld und führt das Szenario einmal aus. Es wird nichts ausgeführt, wenn das Bedienfeld Fehler aufweist. |
| **⌘K** / **Strg + K** | Öffnet die Suche. |
| **?** | Zeigt die Liste aller Szenario-Designer-Tastaturbefehle an. Ebenfalls verfügbar über das Dreipunkt-Menü unter **Tastaturbefehle**. |

* Breites Bedienfeld zeigt unten die Tastaturbefehle Bestätigen und Abbrechen an.
* Die Schaltflächen **Einmal ausführen** und **Speichern** zeigen ihre Tastaturbefehle in ihren QuickInfos an.
* Wenn Sie zum nächsten oder vorherigen Modul wechseln und es hinter dem Bedienfeld oder außerhalb des Bildschirms ausgeblendet ist, bewegt sich die Arbeitsfläche gerade so, dass es angezeigt wird.

## Verwenden des Szenario-Editors in der klassischen -Version

* [Öffnen Sie den Szenario-Editor und fügen Sie ein Modul hinzu: (Classic)](#open-the-scenario-editor-and-add-a-module-classic)
* [Verfügbare Szenario-Editor-Aktionen (klassisch)](#available-scenario-editor-actions-classic)

### Öffnen Sie den Szenario-Editor und fügen Sie ein Modul hinzu: (Classic)

1. Klicken Sie auf **[!UICONTROL Szenarien]** ![Szenarios-Symbol](assets/scenarios-icon.png) im linken Bedienfeld.
1. Klicken Sie auf das Fragezeichen-Symbol ![Fragezeichen-Symbol](assets/question-mark-full-size.png), suchen Sie nach der App oder dem Service, mit der bzw. dem Sie beginnen möchten, und klicken Sie darauf. Detaillierte Informationen zum Konfigurieren eines Moduls finden Sie unter [Modul konfigurieren](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Verfügbare Szenario-Editor-Aktionen (klassisch)

* [Ausführen eines Szenarios (klassisch)](#run-your-scenario-classic)
* [Planung (klassisch)](#scheduling-classic)
* [Steuerelemente (klassisch)](#controls-classic)
* [Tools (klassisch)](#tools-classic)
* [Favoriten (klassisch)](#favorites-classic)

#### Ausführen eines Szenarios (klassisch)

![Schaltfläche „Szenario ausführen“](assets/run-your-scenario.png)

| Aktion | Details |
|----------|----------|
| Testlauf des Szenarios | Vergewissern Sie sich vor der Aktivierung, dass das Szenario erwartungsgemäß ausgeführt wird. Nach der Aktivierung wird das Szenario gemäß seinem Zeitplan ausgeführt. Wenn nicht alles wie erwartet ausgeführt wird, finden Sie unter [Fehlerbehandlung hinzufügen](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md) weitere Informationen zum Umgang mit Fehlern. |

#### Planung (klassisch)

![Bedienfeld „Planung“](assets/scheduling-scenario-editor.png)

| Aktion | Details |
| ---------- | ---------- |
| Szenario planen | Standardmäßig wird ein Szenario alle 15 Minuten ausgeführt. Sie können dies ändern, indem Sie festlegen, wann und wie oft ein aktiviertes Szenario ausgeführt wird. Fusionsszenarien können so geplant werden, dass sie alle 5 Minuten ausgeführt werden. Weitere Informationen finden Sie unter [Szenario planen](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Steuerelemente (klassisch)

Möglicherweise müssen Sie auf das Dreipunkt-Symbol im Bereich Steuerelemente klicken, um einige dieser Steuerelemente anzuzeigen.

![Bedienfeld „Steuerelemente“](assets/controls-editor-scenario.png)

| Aktion | Details |
| ---------- | ---------- |
| Speichern Sie. <p>![Symbol „Speichern“](assets/save-icon.png)</p> | <p>Nach dem Speichern Ihres Szenarios wird eine neue Version unter dem Dreipunkt-Menü verfügbar sein, falls Sie in Zukunft darauf zugreifen müssen. Zuvor gespeicherte Szenario-Versionen sind nach der Erstellung der nächsten Szenario-Version 60 Tage lang verfügbar. </p><p>Um den Szenario-Versionsverlauf über 60 Tage hinaus für Audit-Zwecke aufzubewahren, empfehlen wir, eine Blueprint des Szenarios an einem anderen Speicherort zu speichern und zu archivieren.</p> |
| Szenario-Einstellungen <p>Symbol für ![Szenario-Einstellungen](assets/scenario-settings-icon.png)</p> | Das Bedienfeld Szenario-Einstellungen enthält erweiterte Einstellungen für das Szenario. Weitere Informationen zu den verfügbaren Einstellungen finden Sie unter [Szenario-Einstellungen konfigurieren](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). |
| Anmerkungen  <p>![Symbol für Anmerkungen](assets/notes-icon.png)</p> | Machen Sie sich Notizen zum Szenario. Andere Benutzende können diese Notizen anzeigen, wenn sie sich im Szenario befinden. |
| Automatisch ausrichten <p>![Symbol für automatische Ausrichtung](assets/auto-align-icon.png)</p> | Automatische Ausrichtung der Module in Ihrem Szenario. |
| Suchmodule <p>![Suchmodule](assets/search-modules-icon.png)  </p> | Geben Sie einen Suchbegriff ein, um ein Modul zu finden, und klicken Sie dann auf die Suchergebnisse, um zu diesem Modul zu gelangen. Sie können nach Modulnamen, ID, Typ oder Anwendung suchen. |
| Fluss erläutern  <p>![Flusssymbol erläutern](assets/explain-flow-icon.png) </p> | Zeigen Sie eine Animation an, in der bewegte Punkte zeigen, wie Daten durch das Szenario fließen. |
| DevTool <p>![DevTool-Symbol](assets/devtool-icon.png)</p> | Mit dem DevTool können Sie alle manuellen Ausführungen Ihres Szenarios überprüfen, alle ausgeführten Vorgänge überprüfen und die Details jedes durchgeführten API-Aufrufs anzeigen. Sie können sehen, welches Modul, welcher Vorgang oder welche einzelne Antwort den Fehler verursacht hat, und dieses Wissen verwenden, um Ihr Szenario zu verfeinern. Weitere Informationen finden Sie unter [Szenario debuggen](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Blueprint exportieren  <p>![Symbol „Blueprint exportieren“](assets/export-blueprint-icon.png) </p> | Exportiert einen Blueprint des aktuellen Szenarios. |
| Als Headless-Vorlage exportieren  <p>![Als Headless-Vorlagensymbol exportieren](assets/export-as-headless-template-icon.png) </p> | Exportieren Sie das Szenario als Headless-Vorlage. |
| Blueprint importieren  <p>![Blueprint-Symbol importieren](assets/import-blueprint-icon.png) </p> | Importieren Sie eine zuvor exportierte Szenario-Blueprint. |
| Vorherige Version  <p>![Symbol für frühere Version](assets//previous-version-icon.png) </p> | Frühere Versionen dieses Szenarios anzeigen. |

#### Tools (klassisch)

![Bedienfeld „Tools“](assets/tools-scenario-editor.png)

| Aktion | Details |
| ---------- | ---------- |
| Flusssteuerung | Einstellungen konfigurieren, um den Datenfluss zu steuern. Weitere Informationen finden Sie unter [Flusskontrolle](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Tools | Der Abschnitt Tools enthält mehrere nützliche Module, die Ihre Szenarien verbessern können. Weitere Informationen finden Sie unter [Tools](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Text-Parser | Verwenden Sie das Text-Parser-Tool, um Text zur Verwendung in anderen Szenario-Modulen zu analysieren. Der Text-Parser benötigt keine Verbindung. Weitere Informationen finden Sie unter [Text-Parser](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favoriten (klassisch)

![Bedienfeld „Favoriten“](assets/favorites-scenario-editor.png)

Mit dem Symbol Favoriten können Sie häufig verwendete Module hinzufügen.

