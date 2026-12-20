---
title: Sicherheitsüberprüfung
description: Erfahren Sie, wie Sie eine erweiterte Sicherheitsüberprüfung durchführen und jede Ihrer Adobe Commerce- und Magento Open Source-Sites überwachen.
exl-id: 87d4739f-496c-4e47-89a3-70d3969c0fdb
role: Admin
feature: Security, Site Management, Reporting
TQID: 'https://experienceleague.adobe.com/htuqRHD-ZLrN42IPAdZrEzbea8UirA0xS9eMcksZNQs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 938d2364-5176-55ec-80f1-9415253e5e51
    internal-label: Site Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 99c63c81b0c8211bb765e4da970f71fc31df7713
workflow-type: tm+mt
source-wordcount: '1263'
ht-degree: 0%
---
# Sicherheitsüberprüfung

Überwachen Sie Ihre Adobe Commerce- und Magento Open Source-Sites auf Sicherheitsrisiken und Malware und erhalten Sie Sicherheits-Updates und -Benachrichtigungen.

- Erhalten Sie mit insight einen Echtzeitsicherheitsstatus Ihres Stores.
- Erhalten Sie Vorschläge auf der Grundlage von Best Practices, die Sie bei der Lösung von Problemen unterstützen.
- Planen Sie die Ausführung einer Sicherheitsprüfung wöchentlich, täglich oder nach Bedarf.
- Führen Sie über 21.000 Sicherheitstests durch, um potenzielle Malware zu identifizieren.
- Zugriff auf historische Sicherheitsberichte, die den Fortschritt Ihrer Sites verfolgen und überwachen.
- Greifen Sie mit allen empfohlenen Aktionen auf den Scanbericht zu, der erfolgreiche und fehlgeschlagene Prüfungen anzeigt.

Das Security Scan Tool ist kostenlos im Dashboard Ihres [Commerce/Magento-Kontos](../getting-started/commerce-account-create.md) verfügbar. Technische Informationen finden Sie unter [Einrichten des Tools für die Sicherheitsprüfung](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/launch/overview#set-up-the-security-scan-tool) im Handbuch zu _Commerce in Cloud-Infrastrukturen_.

![Tool für die Sicherheitsprüfung](./assets/magento-security-scan.png){width="600" zoomable="yes"}

## Workflow

Führen Sie zwei Schritte aus, um das Security Scan Tool für Ihre Adobe Commerce- oder Magento Open Source-Site einzurichten und zu konfigurieren:

1. [Einrichten der Website für die Sicherheitsüberprüfung](#step-1-set-up-your-site-for-security-scanning)
2. [Automatische Sicherheitsprüfungen konfigurieren](#step-2-configure-automatic-security-scans)

### Schritt 1: Richten Sie Ihre Site für die Sicherheitsüberprüfung ein.

1. Melden Sie sich auf der Commerce-Startseite bei Ihrem [Commerce/Magento-Konto](../getting-started/commerce-account-create.md) an.

2. Lesen und akzeptieren Sie die Bedingungen für die Verwendung des Security Scan Tools.

   1. Wählen Sie im linken Bedienfeld **[!UICONTROL Security Scan]** aus.
   1. Klicken Sie auf **[!UICONTROL Go to Security Scan]**.
   1. Lesen Sie **[!UICONTROL Terms and Conditions]**.
   1. Zum Fortsetzen auf **[!UICONTROL Agree]** klicken.

3. Klicken Sie auf der Seite _[!UICONTROL Monitored Websites]_&#x200B;auf **[!UICONTROL +Add Site]**.

   Wenn Sie mehrere Websites mit unterschiedlichen Domains haben, konfigurieren Sie für jede Domain einen separaten Scan.

   ![Überwachte Sites](./assets/monitored-website.png){width="600" zoomable="yes"}

4. Überprüfen Sie, ob Sie Eigentümer der Website-Domain sind, indem Sie einen Bestätigungscode generieren und zum Sicherheits-Scan-Tool hinzufügen.

   Der Prozess zum Hinzufügen des Bestätigungs-Codes hängt vom Typ der verwendeten Storefront ab. Führen Sie die Schritte für Ihren Storefront-Typ aus.

>[!BEGINTABS]

>[!TAB Commerce-Storefront]

1. Geben Sie **[!UICONTROL Site URL]** und **[!UICONTROL Site Name]** ein.
1. Klicken Sie auf **[!UICONTROL Generate Confirmation Code]**.
1. Klicken Sie auf **Kopieren**, um Ihren Bestätigungs-Code in die Zwischenablage zu kopieren.

   ![Bestätigungs-Code generieren](./assets/scan-site1.png){width="400" zoomable="yes"}

1. Melden Sie sich beim Administrator Ihres Stores als Benutzer mit vollständigen Administratorrechten an und führen Sie die folgenden Schritte aus:

   1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Content]** > _[!UICONTROL Design]_>**[!UICONTROL Configuration]**.
   1. Suchen Sie Ihre Site in der Liste und klicken Sie auf **[!UICONTROL Edit]**.
   1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL HTML Head]**.
   1. Scrollen Sie nach unten zu **[!UICONTROL Scripts and Style Sheets]** und klicken Sie in das Textfeld am Ende eines vorhandenen Codes. Fügen Sie den Bestätigungscode in das Textfeld ein.

      ![Skripte und Stylesheets](./assets/scan-paste-code.png){width="600" zoomable="yes"}

   1. Klicken Sie abschließend auf **[!UICONTROL Save Configuration]**.

1. Kehren Sie zur Seite _[!UICONTROL Security Scan]_&#x200B;in Ihrem Commerce-Konto zurück und klicken Sie auf **[!UICONTROL Verify Confirmation Code]**, um die Eigentümerschaft über die Domain herzustellen.

>[!TAB PWA-Storefront]

1. Geben Sie **[!UICONTROL Site URL]** und **[!UICONTROL Site Name]** ein.

1. Wählen Sie für **[!UICONTROL Confirmation Code]** die Option `META Tag` und klicken Sie dann auf **[!UICONTROL Generate Code]**.

1. Klicken Sie auf **[!UICONTROL Copy]**, um den generierten Bestätigungs-Code META Tag in die Zwischenablage zu kopieren.

   ![Bestätigungs-Code generieren](./assets/scan-site2.png){width="400" zoomable="yes"}

1. Gehen Sie zum Projektverzeichnis der PWA Studio-Storefront und gehen Sie folgendermaßen vor:

   1. Wechseln Sie im PWA Studio-Projektverzeichnis zu `packages > venia-concept > template.html`.
   1. Fügen Sie den kopierten Bestätigungs-Code (das generierte META-Tag) zum HTML-Head hinzu und speichern Sie die Änderungen.

      ![Bestätigungs-Code kopieren](./assets/code-pwa.png){width="600" zoomable="yes"}

   1. Kehren Sie zur PWA Studio-CLI zurück, installieren Sie mithilfe von „Garn“ die Projektabhängigkeiten und führen Sie den Projekterstellungsbefehl aus.

      ```sh
      yarn install &&
      yarn build
      ```

   1. *Erstellen Sie in Ihrem Cloud-Projekt* einen Ordner `pwa` und kopieren Sie den Inhalt in den Ordner `dist` Ihres Storefront-Projekts.

      ```sh
      mkdir pwa && cp -r <path to your storefront project>/dist/* pwa
      ```

   1. Verwenden Sie das Git-CLI-Tool, um diese Änderungen zu testen, zu übertragen und in Ihr Cloud-Projekt zu übertragen.

      ```sh
      git add . &&
      git commit -m "Added storefront file bundles" &&
      git push origin
      ```

      Nach Abschluss des Build-Prozesses werden die Änderungen in Ihrer PWA-Storefront bereitgestellt.

1. Kehren Sie zur Seite _[!UICONTROL Security Scan]_&#x200B;in Ihrem Commerce-Konto zurück und klicken Sie auf **[!UICONTROL Verify Confirmation Code]**, um die Eigentümerschaft über die Domain herzustellen.

>[!TAB AEM-Storefront]

1. Geben Sie **[!UICONTROL Site URL]** und **[!UICONTROL Site Name]** ein.

1. Wählen Sie für **[!UICONTROL Confirmation Code]** die Option `HTML Content` oder `META Tag` und klicken Sie dann auf **[!UICONTROL Generate Code]**.

1. Klicken Sie auf **[!UICONTROL Copy]**, um den generierten Bestätigungs-Code in die Zwischenablage zu kopieren.

   ![Bestätigungs-Code generieren](./assets/scan-site3.png){width="400" zoomable="yes"}

1. Gehen Sie zum Projektverzeichnis der AEM-Storefront und gehen Sie folgendermaßen vor:

   1. Wechseln Sie im Projektverzeichnis der AEM-Storefront zu `head.html`.
   1. Fügen Sie den kopierten Bestätigungs-Code (den generierten HTML-Inhalt oder das META-Tag) zur Datei `head.html` hinzu und speichern Sie die Änderungen.

   >[!NOTE]
   >
   >Die Überprüfung des Site-Eigentümers funktioniert nur, wenn die Bestätigung direkt zur Datei `head.html` im AEM-Storefront-Projektverzeichnis hinzugefügt wird. Sie kann nicht über Tools zur Bearbeitung von Web-Seiten wie die Dokumentbearbeitung oder den universellen Editor hinzugefügt werden.

   ![Bestätigungs-Code kopieren](./assets/code-aem.png){width="600" zoomable="yes"}

1. Verwenden Sie das Git-CLI-Tool, um diese Änderungen zu testen, zu übertragen und in Ihr Projekt-Repository zu übertragen.

   ```sh
   git add . &&
   git commit -m "Added security scan confirmation code" &&
   git push origin
   ```

   Nach Abschluss des Build-Prozesses werden die Änderungen an Ihrer AEM-Storefront bereitgestellt.

1. Kehren Sie zur Seite _[!UICONTROL Security Scan]_&#x200B;in Ihrem Commerce-Konto zurück und klicken Sie auf **[!UICONTROL Verify Confirmation Code]**, um die Eigentümerschaft über die Domain herzustellen.

>[!ENDTABS]

### Schritt 2: Automatische Sicherheitsprüfungen konfigurieren

1. Nachdem Sie die Eigentümerschaft der Site erfolgreich überprüft haben, konfigurieren Sie die **[!UICONTROL Set Automatic Security Scan]** Optionen für einen der folgenden Typen:

   **Wöchentlich scannen (empfohlen)**:

   Wählen Sie die **[!UICONTROL Week Day]**, **[!UICONTROL Time]** und **[!UICONTROL Time Zone]** aus, die jede Woche überprüft werden sollen.

   Standardmäßig ist der Scan so geplant, dass er jede Woche um Mitternacht Samstag (UTC) beginnt und bis zum frühen Sonntag fortgesetzt wird.

   ![Wöchentlich scannen](./assets/scan-weekly.png){width="500" zoomable="yes"}

   **Täglich überprüfen**:

   Wählen Sie die **[!UICONTROL Time]** und **[!UICONTROL Time Zone]** aus, die die Überprüfung jeden Tag durchführen soll.

   Standardmäßig ist der Beginn der Suche für jeden Tag um Mitternacht (UTC) geplant.

   ![Täglich überprüfen](./assets/scan-daily.png){width="500" zoomable="yes"}

1. Geben Sie die **[!UICONTROL Email Address]** ein, in der Sie Benachrichtigungen über abgeschlossene Suchvorgänge und Sicherheits-Updates erhalten möchten.

>
>
>Nur das Konto, das die Suche einer Site eingerichtet hat, kann ihre Berichte im Dashboard der [Sicherheitsprüfung](https://account.magento.com/scanner/websites/grid/) anzeigen. Andere Benutzer können ihre eigenen Scans einrichten, um Berichte online anzuzeigen. Um Suchberichte per E-Mail freizugeben, geben Sie bei der Konfiguration der automatischen Suche die Empfänger im Feld **[!UICONTROL Receive report notifications and security updates at]** an.

    ![E-Mail-Adresse](./assets/scan-notification-email.png){width=„400“ zoomable=„yes“}

1. Klicken Sie abschließend auf **[!UICONTROL Submit]**.

   Nachdem das Eigentum an der Domain überprüft wurde, wird die Site in der Liste Überwachte Websites Ihres Commerce-Kontos angezeigt.

1. Wenn Sie mehrere Websites mit unterschiedlichen Domains haben, wiederholen Sie diesen Vorgang, um für jede Website eine Sicherheitsprüfung einzurichten.

## Suchfehler verwalten

Mit dem Security Scan Tool können Sie Suchfehler direkt in der Berichtsansicht verwalten. Sie können bestimmte Überprüfungsfehler als falsch positiv markieren und aus Ihrer Risikobewertung ausschließen.

### Vorteile bei der Verwaltung von Scanfehlern

Die Verwaltung von Suchfehlern hilft Ihnen, eine genauere Sicherheitsübersicht über Ihren Store zu erhalten, indem:

- Reduzierung von Fehlalarmen in Ihren Sicherheitsberichten.
- Konzentration auf relevante Sicherheitsprobleme, die Aufmerksamkeit erfordern.
- Pflegen einer klareren Übersicht über den tatsächlichen Sicherheitsstatus Ihres Stores.
- Die Notwendigkeit, den Support bei bekannten falsch positiven Ergebnissen zu kontaktieren, entfällt.
- Zeitersparnis durch die Selbstverwaltung von bereits untersuchten Scan-Fehlern.

Häufige Szenarien, in denen Sie einen Scan-Fehler als falsch positiv markieren können, sind:

- Wenn Sie bereits einen Sicherheits-Patch angewendet haben, den das Scan-Tool nicht erkannt hat.
- Wenn ein erkanntes Problem nicht auf Ihre spezifische Store-Konfiguration zutrifft.
- Wenn Sie eine alternative Sicherheitsmaßnahme implementiert haben, mit der das Problem behoben wird.
- Wenn der Überprüfungsfehler auf einer Konfiguration basiert, die Sie absichtlich für Ihre Geschäftsanforderungen festgelegt haben.

### Scan-Fehler ignorieren

Gehen Sie wie folgt vor, um Scanfehler zu verwalten, die als falsch positiv identifiziert wurden:

1. Klicken Sie auf der Seite _[!UICONTROL Monitored Websites]_&#x200B;auf **[!UICONTROL View Report]**&#x200B;für die Site, die Sie verwalten möchten.

1. Suchen Sie in der Berichtsansicht den fehlgeschlagenen Scan, den Sie als falsch positiv markieren möchten.

1. Klicken Sie auf **[!UICONTROL Ignore]**, um den jeweiligen Überprüfungsfehler anzuzeigen.

   ![Überprüfungsfehler ignorieren](assets/security-scan-ignore-failure.png){width="600" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Apply Changes]**, um Ihre Auswahl zu speichern.

Der ignorierte Überprüfungsfehler wechselt in den Abschnitt _[!UICONTROL Ignored Results]_&#x200B;und wird aus Ihrer Risikobewertung ausgeschlossen.

### Suchfehler nicht mehr ignorieren

Führen Sie die folgenden Schritte aus, um einen zuvor ignorierten Überprüfungsfehler auf Ihrer aktiven Überwachung wiederherzustellen:

1. Scrollen Sie in der Berichtsansicht zum Abschnitt _[!UICONTROL Ignored Results]_.

1. Klicken Sie auf **[!UICONTROL Stop Ignoring]** für den Suchfehler, den Sie wiederherstellen möchten.

   ![Überprüfungsfehler ignorieren](assets/security-scan-stop-ignoring-failure.png){width="600" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Apply Changes]**, um Ihre Auswahl zu speichern.

Der Scan-Fehler wechselt zurück zum Abschnitt _[!UICONTROL Failed Scans]_&#x200B;und ist in Ihrer Risikobewertung enthalten.

### Ignorierte Scanfehler anzeigen

Ignorierte Ergebnisse werden in einem separaten Abschnitt des Berichts angezeigt. Die Risikobewertung wird automatisch aktualisiert, um nur aktive Scan-Fehler widerzuspiegeln. Sie können mehrere Überprüfungsfehler gleichzeitig verwalten, indem Sie mehrere Elemente auswählen, bevor Sie Änderungen anwenden.

![Ignorierte Überprüfungsfehler anzeigen](assets/security-scan-view-ignored-failures.png){width="600" zoomable="yes"}
