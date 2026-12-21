---
title: Übertragen eines Adobe Commerce-Kontos
description: Erfahren Sie, wie Sie ein Adobe Commerce-Konto an einen neuen Eigentümer oder eine neue E-Mail-Adresse übertragen, den richtigen Übertragungstyp auswählen, E-Mail-Änderungen überprüfen und sich an den Support wenden.
exl-id: f6528931-dbf1-4702-8989-232c27969c4a
feature: User Account
TQID: 'https://experienceleague.adobe.com/CIyzus4f8WcBH-jW9R1nCL-gkl065DLTHbjNn0K6e7E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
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
source-git-commit: 3fc2ca341785d1b5c03897794c49501b73338c85
workflow-type: tm+mt
source-wordcount: '1836'
ht-degree: 0%
---
# Übertragen eines Adobe Commerce-Kontos

Wenn sich die geschäftlichen Zuständigkeiten ändern, müssen Sie Ihr Adobe Commerce-Konto möglicherweise an einen neuen Eigentümer oder an eine andere E-Mail-Adresse übertragen. Diese Übertragung erfordert eine Änderung der mit dem Konto verknüpften E-Mail-Adresse des primären Benutzers.

>[!NOTE]
>
>Gehen Sie wie folgt vor, um innerhalb derselben Organisation Standardlizenzen von einem Benutzer an einen anderen zu übertragen.
>
>Wenn Ihre Übertragung mit einem neuen Vertrag oder einer organisatorischen Änderung verbunden ist, z. B. einer Umstrukturierung, einer Fusion oder einer Übernahme, lesen Sie [Lizenzübertragung aufgrund einer Umstrukturierung](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-25234) oder [Supportanfrage einreichen](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case). Fügen Sie Ihre Vertragsdetails hinzu, damit der Adobe Commerce-Support Ihre Kontostruktur bewerten kann.

Die folgenden Informationen beschreiben den Prozess zur Übertragung eines Adobe Commerce-Accounts (MAGEID). Sie umfasst keine Änderungen an der Eigentümerschaft von Adobe Commerce in Cloud-Infrastrukturprojekten oder der Eigentümerschaft von [!DNL New Relic]. Weitere Informationen zum Zugriff auf Cloud-Projekte finden Sie unter [Benutzerzugriff verwalten](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/project/user-access) im Handbuch zu _Commerce in Cloud-Infrastruktur_.

>[!IMPORTANT]
>
>Wenn der neue Kontoinhaber mithilfe von Shared Access Erweiterungen erworben hat, geht der Zugriff auf diese Erweiterungen verloren, sobald die Kontoübertragung beginnt.
>
>Überprüfen Sie die Marketplace-Erweiterungen, bevor Sie mit einer Kontoübertragung beginnen. Erweiterungen und Zugriffsschlüssel sind mit BILD-IDs verknüpft. Wenn die Übertragung beginnt, geht der Zugriff auf Erweiterungen verloren, die unter Shared Access erworben wurden. Beim standardmäßigen Kontoübertragungsprozess werden Erweiterungskäufe nicht auf ein anderes Konto übertragen. Möglicherweise müssen Sie eine Rückerstattung anfordern und die Erweiterungen unter dem vorgesehenen Konto zurückkaufen. Wenn Ihre Übertragung Teil einer Lizenzumstrukturierung ist, wenden Sie sich an den Adobe Commerce-Support, um zu bestätigen, ob ein separater Übertragungsprozess angewendet wird.
>
>Bevor Sie eine Kontoübertragung anfordern, stellen Sie sicher, dass der neue Besitzer die Bestell-IDs für die Käufe von [seinem [!DNL Commerce Marketplace] Konto](https://commercemarketplace.adobe.com/sales/order/history/) abruft und eine Rückerstattung vom [[!DNL Commerce Marketplace] Team](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) anfordert. Erweiterungskäufe können nicht auf ein anderes Konto übertragen werden.
>
>Planen Sie außerdem, neue Zugriffsschlüssel für die empfangende MAGE-ID zu generieren und die Composer-Anmeldeinformationen zu aktualisieren, die von Ihren -Bereitstellungen verwendet werden. Führen Sie die entsprechende Erweiterung und die wichtigsten Schritte aus, bevor Sie mit der Kontoübertragung beginnen.

## Art der Übertragung angeben

Der geeignete Adobe Commerce-Kontoübertragungsprozess hängt vom Kontostatus des aktuellen Inhabers und des neuen Inhabers ab und davon, ob die E-Mail-Adresse des aktuellen Inhabers noch zugänglich ist. Wenn beispielsweise der aktuelle Eigentümer das Unternehmen verlassen hat, benötigen Sie möglicherweise weiterhin Zugriff auf E-Mails, die an diese Adresse gesendet werden.

In den folgenden Szenarien werden die verfügbaren Übertragungsoptionen anhand dieser Bedingungen beschrieben.

| Übertragungstyp | Derzeitiger Besitzer | Neuer Besitzer |
| ------------- | ------------- | --------- |
| [Neue Adobe ID- und E-Mail-Änderung](#new-adobe-id-and-email-change) | Hat eine MAGEID, die nicht mit einer Adobe ID verbunden wurde | Hat keine MAGEID und keine Adobe ID. |
| [Nur E-Mail-Änderung](#email-change) | Hat eine MAGEID, die mit einer Adobe ID verbunden ist. | Hat eine Adobe ID, aber keine mit dem Account verbundene MAGEID. |
| [Adobe ID-Kontowechsel](#adobe-id-account-switch) | Hat eine MAGEID, die mit einer Adobe ID verbunden ist. | Hat eine MAGEID und ist mit einer Adobe ID verbunden. |

{style="table-layout:auto"}

>[!NOTE]
>
>Da Adobe Commerce weiterhin mit anderen Adobe-Lösungen integriert wird, ist für ein Adobe Commerce-Konto (MAGEID) jetzt eine Verknüpfung mit einer Adobe ID erforderlich. Der Adobe ID verwendet dieselbe E-Mail-Adresse, die mit Ihrem [Adobe Commerce-Konto](/help/getting-started/commerce-account-create.md#create-a-commerce-account) verbunden ist.

## Überprüfen einer Adobe ID-E-Mail-Änderung

Mehrere Übertragungspfade verwenden denselben Verifizierungs-Workflow auf [account.adobe.com](https://account.adobe.com/). Nachdem Sie die Ziel-E-Mail-Adresse eingegeben und auf **[!UICONTROL Change]** geklickt haben, führen Sie die folgenden Schritte aus:

1. Öffnen Sie die Bestätigungs-E-Mail an die eingegebene Adresse und suchen Sie den Bestätigungscode.

1. Geben Sie den Bestätigungscode ein.

1. Klicken Sie auf **[!UICONTROL Verify]**.

## Neue Adobe ID- und E-Mail-Änderung

>[!IMPORTANT]
>
>Überprüfen Sie die [Übertragungstypen](#identify-your-transfer-type) und bestätigen Sie, dass dieser Pfad Ihrer Situation entspricht:
>
>- Der aktuelle Besitzer ist immer noch bei der Firma.
>- Der aktuelle Besitzer hat entweder keine Adobe ID oder eine Adobe ID, die nicht mit seinem [Adobe Commerce-Konto (MAGEID)](/help/getting-started/commerce-account-create.md#create-a-commerce-account) verbunden ist.
>- Der neue Besitzer hat keine Adobe ID und kein Adobe Commerce-Konto.

Verwenden Sie diesen Pfad, wenn der aktuelle Besitzer über eine MAGEID verfügt, die noch nicht mit einer Adobe ID verknüpft ist. Der aktuelle Eigentümer erstellt und verknüpft zunächst eine Adobe ID und ändert dann diese Adobe ID-E-Mail-Adresse in die E-Mail-Adresse des neuen Eigentümers.

1. Zur Anmeldeseite des [Adobe Commerce-Kontos](https://account.magento.com/customer/account/login/) wechseln.

1. Klicken Sie auf **[!UICONTROL Sign in with Adobe ID]**.

1. Klicken Sie auf **[!UICONTROL Create an account]**.

1. Geben Sie die E-Mail-Adresse und das Passwort des aktuellen Besitzers ein.

1. Klicken Sie auf **[!UICONTROL Continue]**.

   In diesem Schritt wird eine Adobe ID erstellt und mit dem aktuellen Adobe Commerce-Konto (MAGEID) verknüpft. Mit diesem Konto-Link wird das Feld _[!UICONTROL Email]_&#x200B;für alle Änderungen gesperrt. Die Konfiguration der zugehörigen E-Mail-Adresse wird über das Adobe ID-Konto verwaltet.

1. Navigieren Sie zu [account.adobe.com](https://account.adobe.com/).

1. Klicken Sie auf **[!UICONTROL Change Email]**.

1. Geben Sie die E-Mail-Adresse des neuen Besitzers ein.

   Wenn die neue E-Mail-Adresse bereits mit einem anderen Konto im System verknüpft ist, kann sie nicht direkt für die Übertragung verwendet werden. Folgen Sie stattdessen dem Pfad [Adobe ID-Kontowechsel](#adobe-id-account-switch) und verwenden Sie eine [temporäre E-Mail-Adresse](#change-to-a-temporary-account).

1. Führen Sie die [E-Mail-Verifizierungsschritte](#verify-an-adobe-id-email-change) aus.

Nachdem der neue Eigentümer die E-Mail-Adresse überprüft hat, fahren Sie mit den [letzten Schritten](#final-steps) fort, damit der Adobe Commerce-Support Account-Datensätze wie das [[!DNL Commerce Marketplace]](https://commercemarketplace.adobe.com/)-Profil aktualisieren kann.

>[!VIDEO](https://video.tv.adobe.com/v/3447668/?captions=ger&learn=on){transcript=true}

## Nur E-Mail-Änderung {#email-change}

>[!IMPORTANT]
>
>Überprüfen Sie die [Übertragungstypen](#identify-your-transfer-type) und bestätigen Sie, dass dieser Pfad Ihrer Situation entspricht:
>
>- Der aktuelle Besitzer ist immer noch bei der Firma.
>- Der aktuelle Besitzer hat eine Adobe ID, die mit seinem [Adobe Commerce-Konto (MAGEID)](/help/getting-started/commerce-account-create.md#create-a-commerce-account) verbunden ist.
>- Der neue Besitzer hat einen Adobe ID, der nicht mit einem Adobe Commerce-Konto verbunden ist.

Bevor Sie beginnen, beachten Sie, dass dieser Übertragungstyp dazu führt, dass der aktuelle Kontoinhaber den Zugriff auf andere Adobe-Produkte verliert, die mit dieser Adobe ID verknüpft sind.

1. Navigieren Sie zu [account.adobe.com](https://account.adobe.com/) und füllen Sie die Adobe-Anmeldung aus.

1. Klicken Sie unter Ihrem Kontonamen und Avatar auf **[!UICONTROL Change Email]**.

1. Geben Sie im Dialogfeld die E-Mail-Adresse des neuen Besitzers ein.

   Wenn die neue E-Mail-Adresse bereits mit einem anderen Konto im System verknüpft ist, kann sie nicht direkt für die Übertragung verwendet werden. Folgen Sie stattdessen dem Pfad [Adobe ID-Kontowechsel](#adobe-id-account-switch) und verwenden Sie eine [temporäre E-Mail-Adresse](#change-to-a-temporary-account).

1. Führen Sie die [E-Mail-Verifizierungsschritte](#verify-an-adobe-id-email-change) aus.

Nachdem der neue Eigentümer die E-Mail-Adresse überprüft hat, fahren Sie mit den [letzten Schritten](#final-steps) fort, damit der Adobe Commerce-Support Account-Datensätze wie das [[!DNL Commerce Marketplace]](https://commercemarketplace.adobe.com/)-Profil aktualisieren kann.

## Adobe ID-Kontowechsel

>[!IMPORTANT]
>
>Überprüfen Sie die [Übertragungstypen](#identify-your-transfer-type) und bestätigen Sie, dass dieser Pfad Ihrer Situation entspricht:
>
>- Der aktuelle Eigentümer ist nicht mehr mit dem Unternehmen verbunden, aber E-Mails, die an die E-Mail-Adresse des aktuellen Eigentümers gesendet werden, sind weiterhin zugänglich, oder Ihr IT-Team kann diese E-Mails an einen autorisierten Kontakt weiterleiten.
>- Der aktuelle Besitzer hat eine Adobe ID, die mit seinem [Adobe Commerce-Konto (MAGEID)](/help/getting-started/commerce-account-create.md#create-a-commerce-account) verbunden ist.
>- Der neue Eigentümer verfügt über eine Adobe ID, die mit seinem Adobe Commerce-Konto verbunden ist.

Dieser Übertragungstyp verwendet eine temporäre E-Mail-Adresse, um den Kontoeigentümer zu wechseln, wenn sowohl der aktuelle als auch der neue Eigentümer über vorhandene Adobe-IDs verfügen und Sie beide Adobe-IDs beibehalten möchten. Um die Übertragung der Verantwortung abzuschließen, müssen Sie eine temporäre E-Mail-Adresse verwenden, die nicht mit einer Adobe ID verknüpft ist.

### Wechsel zu einem temporären Konto

Führen Sie diese Schritte aus, um die Adobe ID des aktuellen Besitzers mit einer temporären E-Mail-Adresse zu verknüpfen. Sie müssen Zugriff auf diese E-Mail-Adresse haben, damit Sie den Bestätigungscode abrufen können.

>[!NOTE]
>
>Wenn Sie nicht auf die E-Mail-Adresse des aktuellen Besitzers zugreifen können, bitten Sie Ihr IT-Team, die E-Mail-Weiterleitung für die E-Mail-Adresse des Kontos in Ihrem E-Mail-System des Unternehmens einzurichten. Wenn die E-Mail-Weiterleitung nicht konfiguriert werden kann, stellen Sie sicher, dass der neue Kontoinhaber über eine Adobe ID verfügt, und [senden Sie dann eine Support-Anfrage](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) mit allen erforderlichen Details, um die Kontoübertragung einzuleiten.

1. Navigieren Sie zu [account.adobe.com](https://account.adobe.com/) und füllen Sie die Adobe-Anmeldung aus.

1. Klicken Sie unter Ihrem Kontonamen und Avatar auf **[!UICONTROL Change Email]**.

1. Geben Sie im Dialogfeld eine gültige temporäre E-Mail-Adresse ein, die nicht von einer Adobe ID verwendet wird.

1. Führen Sie die [E-Mail-Verifizierungsschritte](#verify-an-adobe-id-email-change) aus.

1. Melden Sie sich vom Adobe-Konto ab.

### Schritte für neuen Verantwortlichen

Nachdem der aktuelle Inhaber die Übertragung an eine temporäre E-Mail-Adresse abgeschlossen hat, muss der neue Inhaber diese Schritte ausführen, um seine Adobe ID-E-Mail-Adresse in die ursprüngliche E-Mail-Adresse des aktuellen Inhabers zu ändern.

1. Navigieren Sie zu [account.adobe.com](https://account.adobe.com/) und füllen Sie die Adobe-Anmeldung aus.

1. Klicken Sie unter Ihrem Kontonamen und Avatar auf **[!UICONTROL Change Email]**.

1. Geben Sie im Dialogfeld die ursprüngliche E-Mail-Adresse des aktuellen Besitzers ein.

1. Führen Sie die [E-Mail-Verifizierungsschritte](#verify-an-adobe-id-email-change) aus.

1. Melden Sie sich vom Adobe-Konto ab.

### Folgeschritte

Nachdem der neue Eigentümer seine Adobe ID erfolgreich mit der ursprünglichen E-Mail-Adresse des aktuellen Eigentümers konfiguriert hat, führen Sie diese Schritte aus, um diese E-Mail-Adresse dem neuen Eigentümer zuzuweisen.

1. Navigieren Sie zu [account.adobe.com](https://account.adobe.com/) und füllen Sie die Adobe-Anmeldung mit der E-Mail-Adresse für das [temporäre Konto](#change-to-a-temporary-account) aus.

1. Klicken Sie unter dem Kontonamen und Avatar auf **[!UICONTROL Change Email]**.

1. Geben Sie im Dialogfeld die E-Mail-Adresse des neuen Besitzers ein.

1. Führen Sie die [E-Mail-Verifizierungsschritte](#verify-an-adobe-id-email-change) aus.

Nachdem der neue Eigentümer die E-Mail-Adresse überprüft hat, fahren Sie mit den [letzten Schritten](#final-steps) fort, damit der Adobe Commerce-Support Account-Datensätze wie das [[!DNL Commerce Marketplace]](https://commercemarketplace.adobe.com/)-Profil aktualisieren kann.

## Benötigen Sie Hilfe bei Ihrer Kontoübertragung?

Senden Sie ein Adobe Commerce-Support-Ticket, wenn einer der folgenden Punkte zutrifft:
* Ihre Lizenzübertragung beinhaltet einen neuen Vertrag oder eine Änderung an Ihrer Organisation, z. B. eine Umstrukturierung, Reorganisation, Fusion oder Übernahme. Eine Anleitung finden Sie unter [Lizenzübertragung aufgrund von Umstrukturierung](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-25234).
* Keiner der oben genannten Übertragungstypen entspricht Ihrer Situation.
* Sie können nicht auf die E-Mail-Adresse des aktuellen Besitzers zugreifen und Ihr IT-Team kann keine E-Mail-Weiterleitung einrichten.

In Ihrer [Support-Anfrage](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) erklären Sie, warum Ihre Übertragung außerhalb der standardmäßigen Übertragungstypen liegt. Geben Sie alle Vertragsdetails an, die Sie haben, zusammen mit der MAGEID, Adobe ID und der zugehörigen E-Mail-Adresse für aktuelle und neue Eigentümer, falls bekannt.

## Letzte Schritte

Führen Sie diese Schritte nach Abschluss des Prozesses [Neue Adobe ID- und E-Mail-Änderung](#new-adobe-id-and-email-change), [Nur E-Mail-Änderung](#email-change) oder [Adobe ID-Kontowechsel](#adobe-id-account-switch) aus.

1. Als neuer Eigentümer [senden Sie eine Support-Anfrage](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case).

   Fügen Sie die folgenden Details hinzu:

   - Die E-Mail-Adresse des früheren Kontoinhabers
   - Die E-Mail-Adresse des neuen Inhabers
   - Hinweis, dass Sie die Adobe Commerce-Kontoübertragung abgeschlossen und die Adobe ID-E-Mail-Adresse aktualisiert haben

1. Warten Sie, bis der Adobe Commerce-Support die Aktualisierung bestätigt.

   Der Support aktualisiert auch zugehörige Datensätze, z. B. die E-Mail-Adresse in Ihrem [[!DNL Commerce Marketplace]](https://commercemarketplace.adobe.com/)-Profil.

Nachdem der Support die Anfrage abgeschlossen hat, kann sich der neue Eigentümer mit seinem Adobe ID beim Adobe Commerce-Konto anmelden. Die MAGEID bleibt die Berechtigungskennung für das Konto.
