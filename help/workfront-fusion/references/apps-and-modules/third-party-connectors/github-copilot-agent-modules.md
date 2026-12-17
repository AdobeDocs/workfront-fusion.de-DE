---
title: GitHub Copilot Agent-Module
description: In einem Adobe Workfront Fusion-Szenario können Sie eine Textaufforderung an GitHub Copilot senden, dessen Antwort in Ihrem Szenario verwenden und es mit mehreren Anwendungen und Services von Drittanbietern verbinden.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 11%
---
# [!DNL GitHub Copilot Agent]-Module

Verwenden Sie [!DNL GitHub Copilot Agent] in Adobe Workfront Fusion, um eine Textaufforderung an [!DNL GitHub Copilot] zu senden und ihre Antwort in Ihrem Szenario zu verwenden. Die App stellt über Ihr [!DNL GitHub]-Konto eine Verbindung her, und die verfügbaren Modelle und der Zugriff hängen von der [!DNL Copilot]-Berechtigung dieses Kontos und den [!DNL GitHub]-Richtlinien ab.

Anweisungen zum Erstellen eines Szenarios finden Sie in den Artikeln unter [Erstellen von Szenarios: Artikelindex](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Informationen zu Modulen finden Sie in den Artikeln unter [Module: Artikelindex](/help/workfront-fusion/references/modules/modules-toc.md).

>[!NOTE]
>
>Der [!DNL GitHub Copilot Agent]-Connector befindet sich derzeit in der Beta-Phase.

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
   <p>Wenn Ihre Organisation über ein Workfront Select- oder Prime-Paket ohne Workfront Automation and Integration verfügt, muss Ihre Organisation Adobe Workfront Fusion erwerben.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Informationen zu Adobe Workfront Fusion-Lizenzen finden Sie unter [Adobe Workfront Fusion-Lizenzen](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Voraussetzungen

* Sie müssen Zugriff auf Workfront Fusion haben und berechtigt sein, das Szenario und die Verbindung zu konfigurieren, die Sie verwenden möchten.
* Das [!DNL GitHub]-Konto, das die Verbindung verwendet, muss berechtigten [!DNL GitHub Copilot]-Zugriff haben.
* Um den Ausführungsmodus **Starten auf GitHub** verwenden zu können, muss das Konto [!DNL GitHub] auch Zugriff auf das von Ihnen ausgewählte Repository und die Berechtigung zur Verwendung der Ausführung von durch GitHub gehosteten Agenten haben.
* [!DNL GitHub] Organisations- oder Unternehmensregeln, Anwendungsgenehmigung, Single Sign-on (SSO), Token-Berechtigungen und Nutzungsbeschränkungen können sich auf Ihren Zugriff auswirken.
* Für die Nutzung von [!DNL Copilot] können Gebühren gemäß Ihrem [!DNL GitHub]-Plan und Ihren Nutzungsregeln anfallen.

>[!NOTE]
>
>Ein erfolgreicher Verbindungstest überprüft Ihre [!DNL GitHub]-Identität. Es wird nicht überprüft, ob Sie über [!DNL Copilot] Berechtigungen oder die Berechtigung zum Erstellen einer Cloud-Aufgabe verfügen. Die Liste der für Ihre Verbindung verfügbaren Modelle belegt nicht, dass alle Ausführungsmodi für Ihr Konto autorisiert sind.

## Verbinden von [!DNL GitHub Copilot Agent] mit Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

Sie können [!DNL GitHub Copilot Agent] mit Workfront Fusion über eine [!DNL GitHub] OAuth-Verbindung oder mit einem [!DNL GitHub] feinkörnigen Token verbinden.

* [Verbinden des GitHub-Copilot-Agenten mit Workfront Fusion mithilfe von GitHub OAuth](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [Verbinden des GitHub-Copilot-Agenten mit Workfront Fusion mithilfe eines detaillierten Tokens](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### Verbinden des GitHub-Copilot-Agenten mit Workfront Fusion mithilfe von GitHub OAuth

1. Fügen Sie ein [!DNL GitHub Copilot Agent]-Modul zu Ihrem Szenario hinzu.
1. Wählen Sie im Feld **[!UICONTROL Authentifizierung]** **[!UICONTROL GitHub OAuth]** aus.
1. Klicken Sie **[!UICONTROL Hinzufügen]** neben dem Feld **[!UICONTROL Verbindung]**.
1. Füllen Sie bei Bedarf die folgenden Felder aus:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Verbindungsname]</td>
      <td>Geben Sie einen Namen für die Verbindung ein.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Zugriff auf privates Repository zulassen]</td>
      <td>
       <p>Optional. Diese Option ist standardmäßig deaktiviert. Deaktivieren Sie sie, wenn Sie nur die <b>Warten im Ausführungsmodus von Fusion</b> verwenden.</p>
       <p>Bei einer [!DNL GitHub] OAuth-App wird durch Aktivierung dieser Option der breite <code>repo</code>-Bereich angefordert. Es gewährt nicht nur Zugriff auf das Repository, das Sie im Modul benennen.</p>
       <p>Wenn Sie diese Option ändern, verbinden Sie sich erneut mit und genehmigen Sie die Änderung am [!DNL GitHub], damit sie wirksam wird. Durch das Deaktivieren der Option wird ein vorhandener Zuschuss nicht widerrufen. Um die Finanzhilfe zu entfernen, widerrufen Sie die Autorisierung des Programms in [!DNL GitHub].</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-ID]</td>
      <td>Optionales erweitertes Feld. Um einen benutzerdefinierten [!DNL GitHub] OAuth-Client zu verwenden, geben Sie hier dessen Client-ID sowie dessen Client-Geheimnis ein. Lassen Sie dieses Feld und das Client-Geheimnis leer, um den OAuth-Client von Workfront Fusion zu verwenden.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td>
      <td>Optionales erweitertes Feld. Wenn Sie eine Client-ID eingegeben haben, geben Sie das Client-Geheimnis für Ihren benutzerdefinierten [!DNL GitHub] OAuth-Client ein. Schließen Sie in Eingabeaufforderungen, Beispielen, Screenshots oder Support-Nachrichten niemals Client-Geheimnisse ein.</td>
     </tr>
    </tbody>
   </table>

1. Klicken Sie auf **[!UICONTROL Fortsetzen]**, melden Sie sich bei [!DNL GitHub] an und autorisieren Sie die Anwendung.
1. Select : Die von Ihnen erstellte Verbindung. Das Modul lädt seine verbleibenden Felder.

Standardmäßig fordert die Verbindung das <code>Lesen:user an</code> Scope, der allein keinen Zugriff auf private Repositorys gewährt. Wenn Sie ein Benutzer-Token für die [!DNL GitHub]-App verwenden, konfigurieren Sie Repository-Berechtigungen und Installationszugriff in [!DNL GitHub]. Durch Auswahl eines OAuth-Bereichs werden diese Berechtigungen nicht gewährt.

Workfront Fusion versucht, ablaufende OAuth-Anmeldeinformationen zu aktualisieren, wenn [!DNL GitHub] ein verwendbares Aktualisierungstoken ausgegeben hat. Wenn die Aktualisierungsanmeldedaten fehlen, abgelaufen oder widerrufen sind, müssen Sie die Verbindung erneut herstellen.

### Verbinden des GitHub-Copilot-Agenten mit Workfront Fusion mithilfe eines detaillierten Tokens

1. Erstellen Sie in [!DNL GitHub] ein detailliertes persönliches Zugriffstoken mit Repository-Zugriff und Berechtigungen, die für den auszuführenden Vorgang geeignet sind und die Ihr Unternehmen zulässt.
1. Fügen Sie ein [!DNL GitHub Copilot Agent]-Modul zu Ihrem Szenario hinzu.
1. Wählen Sie im Feld **[!UICONTROL Authentifizierung]** **[!UICONTROL GitHub-Token mit Feinabstufung]**.
1. Klicken Sie **[!UICONTROL Hinzufügen]** neben dem Feld **[!UICONTROL Verbindung]**.
1. Geben Sie einen Verbindungsnamen ein und geben Sie Ihr Token im Feld **[!UICONTROL GitHub-Feinkörniges Token]** ein.
1. Klicken Sie auf **[!UICONTROL Weiter]** und wählen Sie dann die von Ihnen erstellte Verbindung aus.

Die Verbindung akzeptiert fein abgestimmte Token (die mit <code>github_pat_ beginnen).</code>). Er lehnt klassische persönliche Zugriffstoken ab (die mit <code>ghp_ beginnen).</code>).

Sie sind dafür verantwortlich, ein detailliertes Token zu ersetzen, wenn es abläuft. Workfront Fusion aktualisiert die von Ihnen bereitgestellten Token nicht.

Ein feinkörniges Token, das von der Verbindung akzeptiert wird, hat möglicherweise immer noch nicht die Berechtigung, jeden [!DNL Copilot]-Vorgang auszuführen. Gewähren Sie keine umfassenderen Berechtigungen nur, um einen Autorisierungsfehler zu unterdrücken.

## [!DNL GitHub Copilot Agent]-Module und ihre Felder

Beim Konfigurieren von [!DNL GitHub Copilot Agent]-Modulen werden in Workfront Fusion die unten aufgeführten Felder angezeigt. Darüber hinaus können abhängig von Faktoren wie Ihrer Zugriffsebene in der Anwendung oder im Service weitere Felder angezeigt werden. Ein fett formatierter Titel in einem Modul kennzeichnet ein Pflichtfeld.

Wenn die Schaltfläche „Zuordnung“ über einem Feld oder einer Funktion angezeigt wird, können Sie damit Variablen und Funktionen für dieses Feld festlegen. Weitere Informationen finden Sie unter [Zuordnen von Informationen zwischen Modulen](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Umschalter „Zuordnung“](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Eingabeaufforderung verarbeiten](#process-a-prompt)
* [Ausführungsstatus abrufen](#get-execution-status)

### Eingabeaufforderung verarbeiten

Dieses Modul sendet eine Aufforderung an [!DNL GitHub Copilot]. Je nach ausgewähltem Ausführungsmodus wartet das Modul entweder auf eine Textantwort oder sendet eine Aufgabe an [!DNL GitHub].

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL -Authentifizierung]</td>
   <td>Select der Verbindungstyp, den Sie verwenden möchten: <b>[!UICONTROL GitHub OAuth]</b> (Standard) oder <b>[!UICONTROL GitHub-Feingrau-Token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td>Select verwendet eine [!DNL GitHub]-Verbindung des ausgewählten Typs. Anweisungen zum Verbinden von [!DNL GitHub Copilot Agent] mit Workfront Fusion finden Sie unter <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Verbinden des GitHub-Copilot-Agenten mit Workfront Fusion</a> in diesem Artikel.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Prompt]</td>
   <td>
    <p>Geben Sie den Text ein, den Sie senden möchten, oder ordnen Sie ihn zu. Die Eingabeaufforderung darf nicht leer sein und nicht größer als 32 kB UTF-8-Daten sein. Das Limit basiert auf Bytes, nicht auf Zeichen.</p>
    <p>Die Aufforderung wird an [!DNL GitHub] und [!DNL Copilot] gesendet.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL -Modell]</td>
   <td>Select ist ein Modell. Die Liste der Modelle hängt von Ihrem [!DNL GitHub]-Konto ab. Der Standardwert ist <b>[!UICONTROL Automatic]</b>. Wenn Sie <b>[!UICONTROL Automatic]</b> auswählen, zeigt das Modul nicht an, welches Modell verwendet wurde.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ausführungsmodus]</td>
   <td>
    <p>Select Wie das Modul ausgeführt werden soll:</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> (Standard): Das Modul wartet auf eine Textantwort und stellt sie für spätere Module zur Verfügung.</p>
      <p>Weitere Informationen finden Sie unter <a href="#wait-in-fusion" class="MCXref xref">In Fusion warten</a>.</p></li>
     <li><p><b>[!UICONTROL Start on GitHub]</b>: Das Modul sendet eine Aufgabe für ein [!DNL GitHub]-Repository und gibt zurück, nachdem [!DNL GitHub] die Eingabeaufforderung bestätigt hat. Das Modul wartet nicht auf den Abschluss der Aufgabe.</p>
      <p>Weitere Informationen finden Sie unter <a href="#start-on-github" class="MCXref xref">Starten auf GitHub</a>.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub-Repository]</td>
   <td>Wenn Sie <b>[!UICONTROL Start on GitHub]</b> ausgewählt haben, geben Sie das Repository in der Form <code>owner/repository</code> ein. Geben Sie keine URL oder kein GitLab-Repository ein.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Verzweigung]</td>
   <td>Wenn Sie <b>[!UICONTROL Start on GitHub]</b> ausgewählt haben, geben Sie den Namen einer [!DNL GitHub]-Verzweigung ein, die mit der Aufgabe verknüpft werden soll. Wenn Sie dieses Feld leer lassen, wird die Standardverzweigung verwendet. In diesem Feld wird keine Verzweigung erstellt.</td>
  </tr>
 </tbody>
</table>

#### In Fusion warten

Das Modul wartet auf eine Textantwort und stellt sie für spätere Module in Ihrem Szenario zur Verfügung.

* Die Antwort ist nur Text. Das Modul kann nicht auf Repository-Dateien zugreifen, Tools ausführen, Verzweigungen erstellen oder Commits durchführen.
* Jeder Aufruf ist unabhängig. Sie können eine Wartesitzung nicht fortsetzen oder später mit dem Modul **[!UICONTROL Ausführungsstatus abrufen]** nachschlagen.
* Eine vom Modul für diesen Modus zurückgegebene Ausführungs-ID bedeutet nicht, dass eine [!DNL GitHub]-Cloud-Aufgabe vorhanden ist.

Ein Beispiel für die Verwendung dieses Modus finden Sie unter [Beispiel: Verwenden einer Textantwort in einem Szenario](#example-use-a-text-response-in-a-scenario).

#### Auf GitHub starten

Das Modul sendet eine Eingabeaufforderung für das von Ihnen ausgewählte Repository und gibt zurück, wenn [!DNL GitHub] die Übermittlung bestätigt.

* Ein Ergebnis mit dem Status <code>gesendet</code> bedeutet nicht, dass die Aufgabe abgeschlossen ist. Dies bedeutet auch nicht, dass eine Verzweigung, ein Commit oder eine Pull-Anfrage erstellt wurde.
* Der Remote-Agent von [!DNL GitHub] kann unter Ihren [!DNL GitHub] Berechtigungen und Richtlinien Tools verwenden und das Repository ändern. Die Beschränkungen für reinen Text von **[!UICONTROL Warten in Fusion]** gelten nicht für diesen Modus.
* [!DNL GitHub] verwaltet die Laufzeit und die Aufbewahrung der Aufgabe nach der Übermittlung. Beim Anhalten des Workfront Fusion-Szenarios wird die Remote-Aufgabe nicht abgebrochen.
* Es gibt kein Modul, um eine Remote-Aufgabe abzubrechen. Workfront Fusion versucht die Übermittlung nicht automatisch erneut.

>[!IMPORTANT]
>
>Wenn eine Übermittlung mehrdeutig fehlschlägt, ist möglicherweise bereits eine Aufgabe vom Typ [!DNL GitHub] vorhanden. Überprüfen Sie vor einem erneuten Versuch Ihren [!DNL GitHub] Aufgabenverlauf und alle vom Modul zurückgegebenen Ausführungs-IDs oder Aufgaben-URLs. Konfigurieren Sie keine automatischen Wiederholungsversuche für diesen Modus. Konfigurieren Sie nicht die Szenario-Fehlerbehandlung, um einen Startvorgang ohne vorherige Überprüfung erneut zu übermitteln.

Um die Unterhaltung und die Ergebnisse der Aufgabe anzuzeigen, verwenden Sie [!DNL GitHub].

#### Ausgabe

Das Modul gibt seine Ergebnisse in der **[!UICONTROL Datenerfassung]** zurück. Die zurückgegebenen Felder hängen vom Ausführungsmodus ab.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>Feld</b></td>
   <td><b>In Fusion warten</b></td>
   <td><b>Auf GitHub starten</b></td>
   <td><b>Beschreibung</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ausführungs-ID]</td>
   <td>Ja</td>
   <td>Ja</td>
   <td>Warten Sie auf Fusion, die ID der lokalen Sitzung. Für den Start auf GitHub die ID der gesendeten Aufgabe [!DNL GitHub].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connector-Status]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>Das Ergebnis des Moduls. Dies ist nicht der endgültige Status einer [!DNL GitHub]-Aufgabe.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Antworttext (Warten)]</td>
   <td>Ja</td>
   <td>Nein</td>
   <td>Der von [!DNL Copilot] generierte Text.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL angefordertes Modell (Warten)]</td>
   <td>Ja</td>
   <td>Nein</td>
   <td>Die ID des angeforderten Modells. Kann <code>auto</code> sein. Es ist nicht unbedingt das Modell, das [!DNL GitHub] verwendet hat.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub-Repository]</td>
   <td>Nein</td>
   <td>Ja</td>
   <td>Das eingegebene Repository.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub-Aufgaben-URL (falls angegeben)]</td>
   <td>Nein</td>
   <td>manchmal</td>
   <td>Die URL der Aufgabe, wenn [!DNL GitHub] eine bereitstellt. Keine Aufgaben-URL aus der Ausführungs-ID erstellen</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Gestartet um]</td>
   <td>Ja</td>
   <td>Nein</td>
   <td>Wann der Vorgang gestartet wurde.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL abgeschlossen um (Warten)]</td>
   <td>Ja</td>
   <td>Nein</td>
   <td>Wann die Antwort abgeschlossen war.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Gesendet um (Start)]</td>
   <td>Nein</td>
   <td>Ja</td>
   <td>Zeitpunkt, zu dem die Aufgabe gesendet wurde. Dies ist nicht die Zeit, zu der die Aufgabe abgeschlossen ist.</td>
  </tr>
 </tbody>
</table>

Das serialisierte Ergebnis darf einschließlich der Metadaten 1 MiB nicht überschreiten. Ein größeres Ergebnis führt dazu, dass das Modul fehlschlägt. Sie wird nicht gekürzt.

### Ausführungsstatus abrufen

Dieses Modul liest den Status einer Aufgabe, die Sie am [!DNL GitHub] begonnen haben. Der Skill ist schreibgeschützt. Verwenden Sie sie für eine Aufgabe, die **[!UICONTROL Start auf GitHub]** übermittelt hat, und nicht für eine **[!UICONTROL Wartezeit in der Fusion]**-Sitzung.

Das Modul liest den Remote-Sitzungskatalog von [!DNL GitHub]. Sie nimmt die Aufgabe nicht wieder auf, sendet keine Eingabeaufforderung, bricht die Aufgabe ab oder gibt den Antworttext der Cloud-Aufgabe zurück. Die Aufgaben, die das Modul sehen kann, hängen von der [!DNL GitHub]-Identität der Verbindung ab. Sie sind nicht auf Aufgaben beschränkt, die von dieser Verbindung erstellt wurden.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL -Authentifizierung]</td>
   <td>Select : Der Verbindungstyp, den Sie verwenden möchten: <b>[!UICONTROL GitHub OAuth]</b> oder <b>[!UICONTROL GitHub-feinkörniges Token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Verbindung]</td>
   <td>Verbindung mit Select A [!DNL GitHub]. Die Identität [!DNL GitHub] muss in der Lage sein, die Aufgabe und das Repository zu sehen.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub-Repository]</td>
   <td>Geben Sie in der Form <code>owner/repository</code> das Repository ein, in dem sich die Aufgabe befindet.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ausführungs-ID]</td>
   <td>Geben Sie die Ausführungs-ID ein, die das Modul <b>[!UICONTROL Process a prompt]</b> beim Starten der Aufgabe zurückgegeben hat, oder ordnen Sie sie zu.</td>
  </tr>
 </tbody>
</table>

Das Modul gibt Folgendes in der **[!UICONTROL Datenerfassung]** zurück:

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Ausführungs-ID]</td>
   <td>Die von Ihnen angeforderte Ausführungs-ID.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub-Repository]</td>
   <td>Das ausgewählte Repository.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Provider-Status verfügbar]</td>
   <td><code>true</code> Wenn [!DNL GitHub] einen Aufgabenstatus angegeben hat. Andernfalls <code>false</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub-Aufgabenstatus]</td>
   <td>Der Aufgabenstatus, genau wie [!DNL GitHub] ihn meldet. Dieses Feld wird nicht zurückgegeben, wenn kein Status verfügbar ist. Ein fehlender oder inaktiver Status bedeutet nicht, dass die Aufgabe abgeschlossen ist.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Gestartet um]</td>
   <td>Die Zeit, die [!DNL GitHub] meldet, dass die Aufgabe gestartet wurde.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Aktualisiert um]</td>
   <td>Die Zeit, zu der [!DNL GitHub] meldet, dass die Aufgabe zuletzt geändert wurde.</td>
  </tr>
 </tbody>
</table>

Wenn die Aufgabe nicht sichtbar ist, gibt das Modul ein <code>NOT_FOUND zurück</code> Fehler. Die Aufgabe wurde möglicherweise noch nicht indiziert, ist für Ihre Verbindung möglicherweise nicht zugänglich oder wird nicht mehr gespeichert. Der Fehler beweist nicht, dass die Aufgabe nie existiert hat. Um die Konversation und die Ergebnisse anzuzeigen, verwenden Sie die Aufgaben-URL, die von **[!UICONTROL einer Eingabeaufforderung verarbeitet]** zurückgegeben wurde, oder Ihren [!DNL GitHub] Aufgabenverlauf.

## Beispiel: Verwenden einer Textantwort in einem Szenario

1. Fügen Sie den **[!UICONTROL GitHub-Copilot-Agenten]** > **[!UICONTROL Ein Prompt]**-Modul verarbeiten zu Ihrem Szenario hinzu.
1. Select : Der Authentifizierungstyp und die Verbindung.
1. Lassen Sie **[!UICONTROL Modell]** auf **[!UICONTROL Automatisch]** eingestellt und wählen Sie **[!UICONTROL In Fusion warten]** im Feld **[!UICONTROL Ausführungsmodus]**.
1. Geben Sie im Feld **[!UICONTROL Eingabeaufforderung]** eine Eingabeaufforderung ein, die keine vertraulichen Informationen enthält. Beispiel: `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. Führen Sie das Modul aus.
1. Im nächsten Modul ordnen Sie **[!UICONTROL Daten]** > **[!UICONTROL Antworttext (Warten)]** zu.

Der Wortlaut der Antwort variiert. Verwenden Sie **[!UICONTROL nicht In Fusion warten]** auf Anfragen, die ein Repository überprüfen oder einen Commit erstellen müssen.

## Zeitüberschreitungen

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

Die maximale Wartezeit für ein Modul beträgt 15 Minuten. Die maximale Wartezeit umfasst die Verbindungsvalidierung und den Start. Die Dauer einer [!DNL GitHub]-Aufgabe wird nicht beschränkt.

Durch Erhöhen der maximalen Wartezeit wird kein Berechtigungsfehler behoben und **[!UICONTROL Warten in Fusion]** erhält keinen Zugriff auf Repository-Tools.

## Fehlerbehebung

Fehler aus diesen Modulen werden <code>CopilotAgentError genannt.</code>. Zu den Fehlern gehört das Stadium, in dem sie aufgetreten sind, z. B. die Sitzungserstellung oder die sofortige Übermittlung. Verwenden Sie die Phase , um einen Zugriffsfehler aufgrund einer Zeitüberschreitung zu melden.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">Die Verbindung ist abgelaufen oder es tritt ein Authentifizierungsfehler auf</td>
   <td>Verbinden Sie Ihre [!DNL GitHub] OAuth-Verbindung erneut oder ersetzen Sie ein abgelaufenes, feinkörniges Token. Beim Aktualisieren kann der widerrufene Zugriff nicht wiederhergestellt werden.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein unzulässiger Fehler, eine Richtlinie oder ein Berechtigungsfehler tritt auf</td>
   <td>Überprüfen Sie die [!DNL Copilot]-Eignung Ihres Kontos, die Antragsgenehmigung, Token- und Repository-Berechtigungen und die [!DNL GitHub]-Richtlinien. Ein 403-Fehler allein kann die Ursache nicht identifizieren.</td>
  </tr>
  <tr>
   <td role="rowheader">Eine Zeitüberschreitung tritt auf</td>
   <td>Bitten Sie Ihren Administrator, die Zeitüberschreitung des Moduls zu überprüfen. Die maximale Wartezeit umfasst Start und Validierung. Wenn bei einer GitHub-Übermittlung eine Zeitüberschreitung auftritt, überprüfen Sie den Aufgabenverlauf von [!DNL GitHub], bevor Sie die Übermittlung erneut durchführen.</td>
  </tr>
  <tr>
   <td role="rowheader">Die Modellliste wird nicht geladen</td>
   <td>Überprüfen Sie Ihre Verbindung und Ihren Zugriff auf den Service.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> Aus Ausführungsstatus abrufen</td>
   <td>Überprüfen Sie das Repository, die Ausführungs-ID und die Sichtbarkeit von [!DNL GitHub]. Die Aufgabe wurde möglicherweise noch nicht indiziert oder wird nicht mehr gespeichert.</td>
  </tr>
  <tr>
   <td role="rowheader">Ein Fehler bei der Ratenbegrenzung tritt auf</td>
   <td>Nutzung und Kontingent von [!DNL GitHub] überprüfen. Senden Sie eine mehrdeutige Aufgabe vom Typ „Start auf GitHub“ nicht automatisch erneut.</td>
  </tr>
  <tr>
   <td role="rowheader">TLS- oder Netzwerkfehler</td>
   <td>Bitten Sie Ihren Administrator, Zertifikate, DNS, Verbindungen und Proxy-Anforderungen zu überprüfen. Deaktivieren Sie nicht die TLS-Überprüfung.</td>
  </tr>
  <tr>
   <td role="rowheader">Eingabeaufforderung oder Ergebnis ist zu groß</td>
   <td>Verringern Sie den Inhalt der Eingabeaufforderung oder die Größe der von Ihnen angeforderten Antwort. Die Beschränkungen basieren auf Bytes, nicht auf Zeichen.</td>
  </tr>
 </tbody>
</table>

## Datenverarbeitung

* Eingabeaufforderungen werden an [!DNL GitHub] und [!DNL Copilot] gesendet, und die Ergebnisse können in spätere Module in Ihrem Szenario einfließen.
* Remote-Aufgaben können gemäß den Richtlinien von [!DNL GitHub] Repository-Kontext und Aufgabenverlauf beibehalten. Beim Löschen einer lokalen Sitzung wird kein Remote-Verlauf gelöscht.
* Speichern von Anmeldeinformationen in Workfront Fusion-Verbindungen. Geben Sie sie niemals in Eingabeaufforderungen, Quellcode, Ausgabebeispiele oder Screenshots ein.
