---
title: Commerce-Konto erstellen und aufrufen
description: Erfahren Sie, wie Sie ein [!DNL Commerce]-Konto erstellen, sich mit einer Adobe ID anmelden, Ihre MAGE-ID verknüpfen, Ihr Kennwort zurücksetzen und den Kontozugriff für vertrauenswürdige Benutzer freigeben.
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# [!DNL Commerce]-Konto erstellen und aufrufen

Bei Adobe Commerce-Projekten, die in der Cloud-Infrastruktur oder lokal bereitgestellt werden, ist ein [!DNL Commerce]-Konto Ihr zentraler Zugriffspunkt für die Verwaltung von Adobe Commerce-Services. Über das Konto-Dashboard können Sie Abonnements anzeigen, [!DNL Commerce] Service-API-Schlüssel verwalten, historische Abrechnungsinformationen überprüfen und mit anderen Benutzern in Ihrer Organisation zusammenarbeiten.

Beim Zugriff auf ein [!DNL Commerce]-Konto sind zwei Kennungen beteiligt:

- Adobe ID: Der Benutzername, mit dem Sie sich bei Ihrem [!DNL Commerce]-Konto anmelden.
- BILD-ID: Die Kennung für Ihr [!DNL Commerce]-Konto und dessen Berechtigungen. Er wird bei der Erstellung und Verknüpfung des Kontos mit Ihrer Adobe ID generiert.

Dieses Thema hilft Ihnen bei Folgendem:

- Erstellen Sie ein [!DNL Commerce]-Konto, melden Sie sich an und setzen Sie Ihr Kennwort zurück.
- [Szenarien mit Adobe ID- und MAGE-ID](#adobe-id-and-mage-id-scenarios) in häufigen Situationen verstehen.
- Sehen Sie, wie sich [Kontoeigentum und Lizenzen](#account-ownership-and-licenses) auf Ihre Zugriffs- und Support-Berechtigungen auswirken, einschließlich der Suche nach Ihrer [!DNL Commerce]-Organisation.
- Freigeben des Zugriffs auf Ihr Konto.

Um [Ihren ersten Support-Fall einzureichen](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) oder Ihre Adobe Commerce-Beziehung außerhalb einer bestimmten Storefront zu verwalten, erstellen Sie zunächst Ihr [!DNL Commerce]-Konto oder greifen Sie darauf zu.

Greifen Sie auf der Anmeldeseite [[!DNL Commerce] Konto](https://account.magento.com/customer/account/login) auf Ihr [!DNL Commerce]-Konto zu. Welche Informationen und Services Ihnen zur Verfügung stehen, hängt von der Kontoinhaberschaft, den Berechtigungen und den Berechtigungen Ihres Unternehmens ab.

Beispielsweise kann nur der [Lizenzinhaber](#account-ownership-and-licenses) die [!DNL Commerce] Services-API-Schlüssel generieren, die erforderlich sind, um [!DNL Commerce] Services mit Ihren SaaS-Datenbereichen zu verbinden. Standardmäßig umfasst jedes Projekt einen Produktions- und zwei Testdatenräume. Freigegebene Benutzer können keine Schlüssel im Namen des Lizenzbesitzers generieren. Lizenzinhaber können Schlüssel nach Bedarf für das Entwicklungs-Team freigeben.

Der folgende Screenshot zeigt das Konto-Dashboard.

![Ihr [!DNL Commerce]-Konto](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>Das Konto [!DNL Commerce] bietet keinen Zugriff mehr auf die aktuellen Rechnungsnachweise. Im Abschnitt [!UICONTROL Billing History] werden nur ältere Rechnungen angezeigt, die erstellt wurden, bevor Adobe die Fakturierung in ein anderes System verschoben hat. Für Rechnungen, die nach Dezember 2024 ausgestellt wurden, wenden Sie sich an Ihren Customer Success Manager (CSM). Diese Rechnungen sind auf der Kontoseite [!DNL Commerce] nicht verfügbar.

Die Anmeldung bei Ihrem [!DNL Commerce]-Konto ist getrennt von der Anmeldung bei Ihrem Store-Admin. Normalerweise verwenden Sie für jedes System unterschiedliche Anmeldeinformationen, und der Zugriff auf jedes System wird unabhängig verwaltet. Informationen zur Verwendung Ihrer Adobe ID, um sich auch bei der Store-Verwaltung anzumelden, finden Sie unter [Konfigurieren der  [!DNL Commerce] Admin-Integration mit Adobe ID](/help/getting-started/adobe-ims-config.md) im *IMS-Integrationshandbuch für[!DNL Commerce]*.

## [!DNL Commerce] Konto erstellen {#create-a-commerce-account}

Jeder kann ein kostenloses [!DNL Commerce]-Konto erstellen. Die von Ihnen verwendete E-Mail-Adresse kann nur mit einem [!DNL Commerce]-Konto verknüpft werden.

>[!NOTE]
>
>Verwenden Sie eine Adobe ID, um ein [!DNL Commerce]-Konto zu erstellen und darauf zuzugreifen.
>
>Wenn Sie ein neuer Lizenzinhaber sind oder ein bestehender Kontoinhaber sind, der sich seit August 2022 nicht mehr angemeldet hat, müssen Sie mit einer Adobe ID erstellen oder sich mit derselben E-Mail-Adresse wie Ihre MAGE-ID anmelden. Bevor Sie [Freigegebenen Zugriff](#providing-shared-access-to-your-commerce-account) gewähren oder [!DNL Commerce] Services-API-Schlüssel generieren können, müssen Sie Ihre Adobe ID mit Ihrer MAGE-ID verknüpfen. Siehe [Anmelden bei Ihrem [!DNL Commerce] Konto](#sign-in-to-your-commerce-account).

1. Zur Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login/).

1. Klicken Sie auf **[!UICONTROL Sign in with Adobe ID]**.

1. Wenn Sie keine Adobe ID haben, klicken Sie auf **[!UICONTROL Create an account]**. Andernfalls gehen Sie zum letzten Schritt.

   ![Konto-Link erstellen](./assets/account-create-link.png){width="700"}

1. Füllen Sie das Registrierungsformular aus.

   ![Kontoinformationen](./assets/account-create.png){width="700"}

1. Klicken Sie auf **[!UICONTROL Create account]**.

1. Geben Sie den Verifizierungs-Code ein, der an Ihre E-Mail-Adresse gesendet wurde.

   ![Verifizierungs-Code eingeben](./assets/verification-code.png){width="700"}

1. Nachdem Ihr Adobe ID erstellt und überprüft wurde, kehren Sie zur Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login) zurück.

   Es wird eine BILD-ID generiert und automatisch mit Ihrer Adobe ID verknüpft.

>[!NOTE]
>
>Nachdem Sie Ihr Konto erstellt haben, empfiehlt Adobe, die [zweistufige Verifizierung für Ihr Adobe ID](https://helpx.adobe.com/de/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html) einzurichten.

## Bei Ihrem [!DNL Commerce]-Konto anmelden {#sign-in-to-your-commerce-account}

Für den Zugriff auf Ihr [!DNL Commerce]-Konto ist eine Adobe ID erforderlich. Sie müssen eine Adobe ID mit derselben E-Mail-Adresse wie Ihre MAGEID verknüpfen, wenn Sie in eine der folgenden Gruppen fallen:
- **Neue Lizenzinhaber**: Ihre Commerce-Lizenz wurde kürzlich mit einer MAGEID versehen, und Sie haben sie noch nicht mit einer Adobe ID verknüpft.
- **Alte Kontoinhaber**: Sie haben ein älteres MAGEID-Konto und sind seit August 2022 nicht mehr angemeldet.

1. Zur Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login/).

1. Klicken Sie auf **[!UICONTROL Sign in with Adobe ID]**.

   ![Mit Adobe-Anmeldebildschirm anmelden](./assets/sign-in-with-adobe.png){width="700"}

1. Geben Sie Ihre E-Mail-Adresse ein und klicken Sie auf **[!UICONTROL Continue]**.

1. Um die Anmeldung abzuschließen, folgen Sie den Anweisungen.

   Das Dashboard Ihres [!DNL Commerce]-Kontos wird geöffnet.

## Passwort zurücksetzen

Setzen Sie das Kennwort für Ihre Adobe ID zurück.

1. Zur Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login/).

1. Klicken Sie auf **[!UICONTROL Sign in with Adobe ID]**.

1. Klicken Sie auf **[!UICONTROL Get help signing in]**.

   ![Hilfe bei der Anmeldung erhalten](./assets/sign-in-get-help.png){width="700"}

1. Klicken Sie auf **[!UICONTROL Reset your password]**.

   ![Kennwort ändern](./assets/change-password.png){width="700"}

1. Geben Sie Ihre E-Mail-Adresse ein.

1. Klicken Sie auf **[!UICONTROL Continue]**.

   Um das Zurücksetzen abzuschließen, folgen Sie den Anweisungen.

## Adobe ID- und MAGE-ID-Szenarien {#adobe-id-and-mage-id-scenarios}

Ein klassisches [!DNL Commerce]-Konto, auch als Magento-Konto bezeichnet, ist das Konto, das Ihre MAGE-ID und deren Berechtigungen enthält. Sie verwalten es über die Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login) und melden sich mit einer Adobe ID an, die mit der MAGE-ID verknüpft ist. Er ist nicht mit dem Zugriff auf Ihr Cloud-Projekt identisch.

Die folgende Tabelle zeigt, was Sie in jeder Situation mit Ihrer Adobe ID- und MAGE-ID tun müssen und was Sie danach erwarten können.

| Szenario | Was ist los? | Vorgehensweise bei Adobe ID | Vorgehensweise für das MAGE-ID-/[!DNL Commerce]-Konto | Ergebnis |
| --- | --- | --- | --- | --- |
| Neu bei Adobe und [!DNL Commerce] | Keine Adobe ID, keine MAGE-ID | Erstellen Sie eine Adobe ID, wenn Sie während der Anmeldung bei der Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login) dazu aufgefordert werden. | Melden Sie sich nach der Erstellung des Adobe ID erneut an. | Es wird ein [!DNL Commerce]-Konto erstellt und eine BILD-ID generiert und mit der Adobe ID verknüpft |
| Hat Adobe ID, aber noch keine MAGE-ID | Verwendet nur andere Adobe-Produkte oder hat sich noch nie über die Anmeldeseite des [!DNL Commerce]-Kontos angemeldet. | Beim [Adobe Commerce-Konto](https://account.magento.com/customer/account/login) mit einer Adobe ID anmelden. | Bei der ersten erfolgreichen Anmeldung werden das Konto [!DNL Commerce] und die BILD-ID erstellt | Die Bild-ID wird automatisch erstellt und verknüpft |
| Alter [!DNL Commerce]-Kunde mit alter BILD-ID | Hat eine historische MAGE-ID, aber keine Adobe ID | Erstellen Sie eine Adobe ID unter <https://account.adobe.com> mit derselben E-Mail wie die vorhandene BILD-ID | Anmelden auf der Anmeldeseite des [[!DNL Commerce] Kontos](https://account.magento.com/customer/account/login) mit **[!UICONTROL Sign in with Adobe ID]** | Die bestehende MAGE ID ist mit der neuen Adobe ID verknüpft. |
| Kontoübertragung an einen neuen Eigentümer oder eine neue E-Mail-Adresse | Der richtige Pfad hängt davon ab, ob der aktuelle und der neue Eigentümer bereits über Adobe-IDs und MAGE-IDs verfügen | Identifizieren Sie Ihren Übertragungstyp unter [Adobe Commerce-Konto übertragen](commerce-account-transfer.md). Einige Übertragungspfade verwenden eine temporäre E-Mail-Adresse. | Nachdem die Adobe ID-E-Mail-Änderungen abgeschlossen sind, sendet der neue Eigentümer eine Support-Anfrage, damit der Support die Kontoaufzeichnungen aktualisieren kann. | Der neue Besitzer hat das Konto [!DNL Commerce]. Die Verantwortung für Cloud-Projekte ändert sich nicht. |
| Verwendet nur die Anmeldung bei Cloud-Projekten (accounts.magento.cloud) | Kann auf das Cloud-Projekt zugreifen, jedoch nicht auf das klassische Konto [!DNL Commerce]. | Adobe ID weiterhin für das Cloud-Projekt verwenden | Wenn Marketplace/Lizenzen erforderlich sind, melden Sie sich auch auf der Anmeldeseite [[!DNL Commerce] Konto](https://account.magento.com/customer/account/login) mit derselben Adobe ID an. | Ein klassisches [!DNL Commerce]-Konto und eine BILD-ID werden erstellt und mit der Adobe ID verknüpft. Der Zugriff auf Cloud-Projekte bleibt separat. Informationen zum Verbinden Ihrer accounts.magento.cloud- und Magento.com-Anmeldungen finden Sie unter [Verknüpfen von Magento.com und accounts.magento.cloud-Kontoanmeldungen](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins). |
| Neuer Lizenzinhaber mit neu bereitgestellter MAGEID | Für Ihre E-Mail-Adresse wurde eine neue [!DNL Commerce]-Lizenz und MAGEID erstellt, aber Sie haben sich noch nicht angemeldet oder eine Adobe ID verknüpft. | Melden Sie sich auf der Anmeldeseite des [Commerce-Kontos](https://account.magento.com) mit **[!UICONTROL Sign in with Adobe ID]** an. | Geben Sie die E-Mail-Adresse ein, die mit der in der Lizenz übereinstimmt, oder erstellen Sie unter account.adobe.com eine neue Adobe ID mit derselben E-Mail-Adresse. | Ihre Adobe ID ist mit der neu bereitgestellten MAGEID verknüpft, sodass Sie Ihre [!DNL Commerce] Kontoberechtigungen freischalten und gemeinsamen Zugriff gewähren können. |

Wenn Sie [!DNL Commerce] Berechtigungen erwarten, aber keine MAGE-ID sehen, melden Sie sich beim [[!DNL Commerce] Konto](https://account.magento.com/customer/account/login) bei der Adobe ID an, die die mit diesen Berechtigungen verknüpfte E-Mail-Adresse verwendet. Wenn die MAGE-ID oder die Berechtigungen weiterhin nicht angezeigt werden, wenden Sie sich an den Support oder den Kontoinhaber.

## Kontoinhaber und Lizenzen {#account-ownership-and-licenses}

Kontoeigentum und Ihre [!DNL Commerce]-Lizenz bestimmen, was Sie mit Ihrem Konto tun können und ob Support-Berechtigungen verfügbar sind.

Der Kontoinhaber, auch als Lizenzinhaber bezeichnet, verwaltet das klassische Commerce-Konto und die mit seiner Lizenz verbundenen geschäftlichen Verantwortlichkeiten. Der Kontoinhaber kann freigegebenen Zugriff gewähren.

Eine [!DNL Commerce]-Organisation ist die Entität im Adobe Experience League-Support, mit der Ihr [!DNL Commerce]-Konto und Ihre Support-Berechtigungen verknüpft sind. Select : Die Organisation beim Senden oder Verwalten von [!DNL Commerce] Support-Fällen.

- Wenn Sie nicht der Kontoinhaber sind, [erstellen Sie zuerst Ihr [!DNL Commerce] Konto](#create-a-commerce-account) und bitten Sie dann den Kontoinhaber, Ihnen [gemeinsamen Zugriff](#providing-shared-access-to-your-commerce-account) zu gewähren, wodurch Sie eingeschränkten Zugriff auf das Konto erhalten.
- Wenn sich der Kontoinhaber seit August 2022 nicht mehr angemeldet hat, muss er eine Adobe ID mit derselben E-Mail-Adresse wie seine MAGE-ID erstellen. Bevor sie freigegebenen Zugriff gewähren können, müssen sie die Adobe ID mit der MAGE-ID verknüpfen. Siehe [Anmelden bei Ihrem [!DNL Commerce] Konto](#sign-in-to-your-commerce-account).
- Wenn der Kontoinhaber das Unternehmen verlassen hat, keinen Zugriff mehr auf das Konto hat oder Sie das Konto an eine andere E-Mail-Adresse übertragen müssen, verwenden Sie den [Prozess zur Kontoübertragung](commerce-account-transfer.md), um den Besitz an einen neuen Kontakt oder eine neue E-Mail-Adresse zu übertragen.
- Wenn Sie beim Senden eines [Support-Falls](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) Ihre [!DNL Commerce]-Organisation nicht finden können, überprüfen Sie Folgendes:
  - Bestätigen Sie, dass Sie die richtige Organisation ausgewählt haben.
  - Vergewissern Sie sich, dass Ihr Konto über die erforderliche Support-Berechtigung verfügt.
  - Wenn beide Werte korrekt sind, wenden Sie sich an den Support oder den Kontoinhaber, um die Verbindung zwischen Ihrem -Konto und der Organisation zu untersuchen.
- Wenn die Lizenz abgelaufen ist, sind die Support-Berechtigungen erst verfügbar, wenn die Lizenz erneuert wird.
- Wenn die Lizenz unter einem neuen Vertrag neu gebucht oder an ein anderes Unternehmen übertragen wird, muss der neue Lizenzinhaber seine Adobe ID mit der MAGE-ID verknüpfen, die mit der neuen Lizenz verknüpft ist, und erneut den gemeinsamen Zugriff gewähren. Der freigegebene Zugriff von der vorherigen Bild-ID wird nicht automatisch übernommen.

  Wenn durch die Umbuchung auch eine neue Organisation [!DNL Commerce] erstellt wurde, müssen Benutzer Support-Anfragen unter der neuen Organisation einreichen, da die vorherige Organisation keine neuen Anfragen mehr akzeptiert.

## Zugriff auf Ihr [!DNL Commerce]-Konto freigeben {#providing-shared-access-to-your-commerce-account}

Kontoinhaber können vertrauenswürdigen Mitarbeitern und Dienstleistern gemeinsamen Zugriff gewähren, damit sie mit Support- und kontobezogenen Funktionen arbeiten können, einschließlich der Erstellung und Verfolgung von Support-Fällen. Der freigegebene Zugriff bietet eingeschränkten Zugriff auf Ihr [!DNL Commerce]-Konto. Es überträgt keine Eigentümerschaft und gewährt keinen Projektzugriff auf die Cloud Console.

- Wenn Sie nicht der Kontoinhaber sind, [erstellen Sie Ihr [!DNL Commerce] Konto](#create-a-commerce-account), bevor Sie den Kontoinhaber bitten, den gemeinsamen Zugriff zu gewähren.

- Wenn der Kontoinhaber das Unternehmen verlassen hat oder keinen Zugriff mehr auf das Konto hat, verwenden Sie den [Prozess zur Kontoübertragung](commerce-account-transfer.md), um den Besitz an einen neuen Kontakt zu übertragen. Der Kontoinhaber konfiguriert den freigegebenen Zugriff. Der Support konfiguriert dies nicht.

>[!NOTE]
>
>Freigegebene Benutzer können anderen Benutzern keinen freigegebenen Zugriff gewähren oder übertragen.

Detaillierte Anweisungen finden Sie unter [Freigeben eines [!DNL Commerce] Kontos](/help/getting-started/commerce-account-share.md).

>[!MORELIKETHIS]
>
>- [Konto freigeben [!DNL Commerce] 2—Eingeschränkten Zugriff für vertrauenswürdige Benutzer gewähren](commerce-account-share.md)
>- [Adobe Commerce-Konto übertragen](commerce-account-transfer.md): Verschieben Sie den Besitz an einen neuen Kontakt oder eine neue E-Mail-Adresse.
>- [Konto schützen [!DNL Commerce] 2—Zwei-Faktor-Authentifizierung aktivieren](commerce-account-secure.md)
>- [Benutzerhandbuch für den Experience League-Support für Adobe Commerce](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)—Senden und Verwalten von Support-Fällen
