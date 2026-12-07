---
title: Konfigurieren der Admin-Sicherheit
description: Erfahren Sie, wie Sie die Sicherheit für Ihren Store-Administrator konfigurieren.
exl-id: 931fd8ad-96b7-42e5-9c3e-4bb9ca85b1ba
role: Admin
feature: Admin Workspace, Configuration, Security
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
TQID: 'https://experienceleague.adobe.com/UFK-C-W5E0DngIy4VncIVRzM2f6tNS5RgNqaNVk9GJc'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e8818fe6-9c8b-4bc0-9ef8-377a10b7bc75
    internal-label: Architecture
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b01a71b7-d17a-42b2-a9ac-af4b8d9d2ef5
    internal-label: 2FA
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: acc7571574eb9c7e96911266897350a77913488e
workflow-type: tm+mt
source-wordcount: '865'
ht-degree: 0%
---
# Konfigurieren der Admin-Sicherheit

Wir empfehlen Ihnen, einen vielseitigen Ansatz zu wählen, um die Sicherheit Ihres Geschäfts zu schützen. Sie können mit einer [benutzerdefinierten Admin-URL](../stores-purchase/store-urls.md#use-a-custom-admin-url) beginnen, die nicht einfach zu erraten ist, sondern mit dem offensichtlichen „Admin“ oder „Backend“. Standardmäßig müssen Kennwörter, die für die [Anmeldung](../getting-started/admin-signin.md) beim Administrator verwendet werden, mindestens sieben Zeichen lang sein und sowohl Buchstaben als auch Zahlen enthalten. Sie können die erforderliche Mindestkennwortlänge konfigurieren, um die Sicherheit je nach den Anforderungen Ihres Unternehmens zu erhöhen. Als [Best Practice](https://experienceleague.adobe.com/de/docs/commerce-operations/implementation-playbook/best-practices/launch/security-best-practices) sollten Sie nur sichere Administratorkennwörter verwenden, die eine Kombination aus Buchstaben, Zahlen und Symbolen enthalten. Adobe Commerce und Magento Open Source erlauben nicht die Wiederverwendung der letzten vier dem Konto zugewiesenen Kennwörter.

Die Admin-Sicherheitskonfiguration bietet folgende Möglichkeiten:

- Hinzufügen eines geheimen Schlüssels zu URLs
- Kennwörter müssen zwischen Groß- und Kleinschreibung unterscheiden
- Konfigurieren der erforderlichen Mindestkennwortlänge
- Länge der Admin-Sitzungen begrenzen
- Lebensdauer von Kennwörtern begrenzen
- Anzahl der Anmeldeversuche begrenzen, die unternommen werden können, bevor das Admin-Benutzerkonto [gesperrt](permissions-users-all.md#locked-users) ist.

Um die Sicherheit zu erhöhen, können Sie die Dauer der Tastaturinaktivität konfigurieren, bevor die aktuelle Sitzung abläuft, und dabei die Groß-/Kleinschreibung bei Benutzernamen und Kennwort berücksichtigen.

Zusätzlich zu den Sicherheitseinstellungen in diesem Abschnitt ist die [Zwei-Faktor-Authentifizierung](security-two-factor-authentication.md) (2FA) erforderlich, um die Identität von Benutzern mit einem einmaligen Kennwort zu überprüfen, das von einer App oder einem Gerät generiert wird. Beim ersten Anmelden beim Administrator werden Sie aufgefordert, 2FA einzurichten. Zur zusätzlichen Sicherheit kann die Admin-Anmeldung auch so konfiguriert werden, dass ein [CAPTCHA](security-captcha.md) erforderlich ist.

>[!NOTE]
>
>Bei Stores mit aktivierter [!DNL Adobe Identity Management Services] (IMS)-Authentifizierung sind das native Adobe Commerce und Magento Open Source 2FA deaktiviert. Admin-Benutzende, die mit ihren Adobe-Anmeldeinformationen bei ihrer Commerce-Instanz angemeldet sind, müssen sich für viele Admin-Aufgaben nicht erneut authentifizieren. Die Authentifizierung wird von Adobe IMS durchgeführt, wenn sich der Administrator bei seiner aktuellen Sitzung anmeldet. Siehe Übersicht über die [[!DNL Adobe Identity Management Service] (IMS)-Integration](../getting-started/adobe-ims-integration-overview.md).

Technische Informationen finden Sie unter [Sicherheitsübersicht](https://developer.adobe.com/commerce/php/architecture/basics/security){:target="_blank"} in der Entwicklerdokumentation.

![Admin-Sicherheit](../configuration-reference/advanced/assets/admin-security.png){width="600" zoomable="yes"}

## Konfigurieren der Admin-Sicherheit

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Wählen Sie im linken Bedienfeld unter _[!UICONTROL Advanced]_&#x200B;**[!UICONTROL Admin]**&#x200B;aus.

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Security]**.

1. Um zu verhindern, dass sich Admin-Benutzer auf verschiedenen Geräten über dasselbe Konto anmelden, setzen Sie **[!UICONTROL Admin Account Sharing]** auf `No`.

1. Um die Methode zu ermitteln, die zum Verwalten von Anfragen zum Zurücksetzen von Kennwörtern verwendet wird, legen Sie **[!UICONTROL Password Reset Protection Type]** auf einen der folgenden Werte fest:

   - `By IP and Email` - Das Kennwort kann online zurückgesetzt werden, nachdem eine Antwort von der Benachrichtigung an die mit dem Admin-Konto verknüpfte E-Mail-Adresse gesendet wurde.
   - `By IP` - Das Kennwort kann online ohne zusätzliche Bestätigung zurückgesetzt werden.
   - `By Email` - Das Kennwort kann nur zurückgesetzt werden, indem per E-Mail auf die Benachrichtigung geantwortet wird, die an die mit dem Admin-Konto verknüpfte E-Mail-Adresse gesendet wird.
   - `None` - Das Kennwort kann nur vom Store-Administrator zurückgesetzt werden.

1. Sicherheitsoptionen für die Anmeldung festlegen:

   - Für **[!UICONTROL Recovery Link Expiration Period (hours)]** geben Sie die Anzahl der Stunden ein, für die ein Link zur Passwortwiederherstellung gültig bleibt.

   - Um die maximale Anzahl von Passwortanfragen zu ermitteln, die pro Stunde gesendet werden können, geben Sie die Zahl für **[!UICONTROL Max Number of Password Reset Requests]** ein.

   - Geben Sie für **[!UICONTROL Min Time Between Password Reset Requests]** die Mindestanzahl von Minuten ein, die zwischen den Anforderungen zum Zurücksetzen des Kennworts vergehen müssen.

   - Um der Admin-URL vorsichtshalber einen geheimen Schlüssel anzuhängen, setzen Sie **[!UICONTROL Add Secret Key to URLs]** auf `Yes`. Diese Einstellung ist standardmäßig aktiviert.

   - Um zu verlangen, dass die Verwendung von Groß- und Kleinbuchstaben in den eingegebenen Anmeldedaten mit den im System gespeicherten Zeichen übereinstimmen muss, setzen Sie **[!UICONTROL Login is Case Sensitive]** auf `Yes`.

   - Um die Länge einer Admin-Sitzung vor der Zeitüberschreitung zu ermitteln, geben Sie die Dauer der Sitzung in Sekunden für das Feld **[!UICONTROL Admin Session Lifetime (seconds)]** ein. Der Wert muss 60 Sekunden oder länger betragen.

   - Geben Sie für **[!UICONTROL Maximum Login Failures to Lockout Account]** an, wie oft ein Benutzer versuchen kann, sich beim Administrator anzumelden, bevor das Konto gesperrt wird. Standardmäßig sind sechs Versuche zulässig. Lassen Sie das Feld für unbegrenzte Anmeldeversuche leer.

   - Für **[!UICONTROL Lockout Time (minutes)]** geben Sie die Anzahl der Minuten ein, die ein Admin-Konto gesperrt ist, wenn die maximale Anzahl an Versuchen erreicht wird.

1. Kennwortoptionen festlegen:

   - Geben Sie für **[!UICONTROL Minimum Admin Password Length]** die Mindestanzahl von Zeichen ein, die für Admin-Kennwörter erforderlich sind. Der Standardwert ist 7, und der minimal zulässige Wert ist 7.

     >[!WARNING]
     >
     >Wenn Sie diesen Wert von der Standardeinstellung ändern, kann es zu Problemen mit der Abwärtskompatibilität mit vorhandenen Services kommen. Diese Einstellung wirkt sich auf Änderungen des Administratorkennworts, die Erstellung neuer Admin-Benutzer über die Admin-Benutzeroberfläche und die CLI sowie auf Vorgänge zum Zurücksetzen des Kennworts über den Administrator aus.

   - Um die Lebensdauer von Admin-Kennwörtern zu begrenzen, geben Sie die Anzahl der Tage ein, für die ein Kennwort gültig ist **[!UICONTROL Password Lifetime (days)]**. Lassen Sie das Feld für eine unbegrenzte Lebensdauer leer.

   - Legen Sie **[!UICONTROL Password Change]** auf einen der folgenden Werte fest:

     - `Forced` - Erfordert, dass Admin-Benutzer ihr Passwort nach der Kontoeinrichtung ändern.
     - `Recommended` - empfiehlt Admin-Benutzern, ihre Kennwörter nach der Einrichtung des Kontos zu ändern.

1. Klicken Sie abschließend auf **[!UICONTROL Save Config]**.

## Administratorkennwort-Anforderungen

Standardmäßig muss ein Administratorkennwort mindestens sieben Zeichen lang sein und sowohl Buchstaben als auch Zahlen enthalten. Mit der Einstellung **[!UICONTROL Minimum Admin Password Length]** können Sie die erforderliche Mindestkennwortlänge konfigurieren, um die Sicherheitsstandards Ihres Unternehmens zu erfüllen. Eine Erhöhung dieses Werts kann sich jedoch auf die Kompatibilität mit vorhandenen Services und Integrationen auswirken.
