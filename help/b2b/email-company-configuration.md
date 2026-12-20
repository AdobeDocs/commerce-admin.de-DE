---
title: Unternehmens-E-Mail konfigurieren
description: Erfahren Sie mehr über die E-Mail-Optionen und -Vorlagen, die zum Senden von Nachrichten an Unternehmenskonten verwendet werden.
exl-id: fd61c0c6-0887-4ff2-8002-906ff615bad9
feature: B2B, Companies, Configuration
role: Admin
TQID: 'https://experienceleague.adobe.com/MeNTcQzgfeH-DJ3TVQ-655Okr-Qt5Lv97pGZJ-67sxQ'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '676'
ht-degree: 3%
---
# Konfigurieren von E-Mail-Optionen für Unternehmen

Der [Vertriebsmitarbeiter](account-company-manage.md), der als primärer Kontakt für eine Firma zugewiesen ist, ist standardmäßig als Absender vieler automatisierter E-Mail-Nachrichten konfiguriert, die an die Firma gesendet werden.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Erweitern Sie im linken Bereich **[!UICONTROL Customers]** und wählen Sie **[!UICONTROL Company Configuration]**.

1. Legen Sie bei Bedarf **[!UICONTROL Store View]** auf die Store-Ansicht fest, um den [Bereich](../getting-started/websites-stores-views.md#scope-settings) der Konfiguration zu definieren.

1. Füllen Sie den Abschnitt **[!UICONTROL Company Registration]** aus:

   >[!NOTE]
   >
   >Deaktivieren Sie das Kontrollkästchen **[!UICONTROL Use system value]**, damit das Feld bearbeitet werden kann.

   - Legen Sie **[!UICONTROL Company Registration Email Recipient]** auf den [Store-Kontakt](../getting-started/store-details.md#store-email-addresses) fest, der benachrichtigt werden soll, wenn eine neue Anforderung zur Unternehmensregistrierung empfangen wird.

   - Geben Sie im Feld **[!UICONTROL Send Company Registration Email Copy To]** die E-Mail-Adresse jeder Person ein, die eine Kopie der Registrierungsbenachrichtigung erhalten soll. Trennen Sie mehrere E-Mail-Adressen durch ein Komma.

   - Legen Sie **[!UICONTROL Send Email Copy Method]** auf einen der folgenden Werte fest, um zu bestimmen, wie die Kopie der Benachrichtigung gesendet wird:

     - `Bcc` - Sendet eine _Blinde Höflichkeitskopie_, indem der Empfänger in die Kopfzeile derselben E-Mail eingefügt wird, die an den Kunden gesendet wird. Der BCC-Empfänger ist für den Kunden nicht sichtbar.
     - `Separate Email` - Sendet die Kopie als separate E-Mail.

   - Wenn Sie eine E-Mail-Vorlage vorbereitet haben, die anstelle der Standardvorlage verwendet werden soll, legen Sie **[!UICONTROL Default Company Registration Email]** auf den Namen der Vorlage fest. Standardmäßig wird die Vorlage `Company Registration Request` verwendet.

     Konfiguration von ![Kunden - Unternehmensregistrierung](./assets/company-email-options-company-registration.png){width="600" zoomable="yes"}

1. Füllen Sie den Abschnitt **[!UICONTROL Customer-Related Emails]** aus:

   Wenn Sie alternative E-Mail-Vorlagen vorbereitet haben, die anstelle der Standardvorlagen verwendet werden sollen, wählen Sie die Vorlage aus, die Sie für jede der folgenden Aktionen verwenden möchten:

   - **[!UICONTROL Default 'Sales Rep Assigned' Email]**
   - **[!UICONTROL Default 'Assign Company to Customer' Email]**
   - **[!UICONTROL Default 'Assign Company Admin' Email]**
   - **[!UICONTROL Default 'Company Admin Inactive' Email]**
   - **[!UICONTROL Default 'Company Admin Changed to Member' Email]**
   - **[!UICONTROL Default 'Customer Status Active' Email]**
   - **[!UICONTROL Default 'Customer Status Inactive' Email]**

   ![Kundenkonfiguration - Kundenbezogene E-Mails](./assets/company-email-options-customer-related-emails.png){width="600" zoomable="yes"}

1. Füllen Sie den Abschnitt **[!UICONTROL Company Status Change]** aus:

   - Legen Sie **[!UICONTROL Company Status Change Email Recipient]** auf den [Speicherkontakt](../getting-started/store-details.md#store-email-addresses) fest, der benachrichtigt werden soll, wenn sich der Status eines Unternehmens ändert.

   - Geben Sie im Feld **[!UICONTROL Send Company Status Change Email Copy To]** die E-Mail-Adresse jeder Person ein, die eine Kopie der Statusänderungsbenachrichtigung erhalten soll. Trennen Sie mehrere E-Mail-Adressen durch ein Komma.

   - Legen Sie **[!UICONTROL Send Email Copy Method]** auf einen der folgenden Werte fest, um zu bestimmen, wie die Kopie der Benachrichtigung gesendet wird:

     - `Bcc` - Sendet eine _Blinde Höflichkeitskopie_, indem der Empfänger in die Kopfzeile derselben E-Mail eingefügt wird, die an den Kunden gesendet wird. Der BCC-Empfänger ist für den Kunden nicht sichtbar.
     - `Separate Email` - Sendet die Kopie als separate E-Mail.

   - Wenn Sie über eine vorbereitete E-Mail-Vorlage verfügen, die anstelle der Standardvorlage verwendet werden soll, wenn sich der Unternehmensstatus von `Pending Approval` in `Active` ändert, legen Sie **[!UICONTROL Default 'Company Status Change to Active 1' Email]** auf diese Vorlage fest. Standardmäßig wird die Vorlage `Company Status Active 1` verwendet.

   - Wenn Sie über eine vorbereitete E-Mail-Vorlage verfügen, die anstelle der Standardvorlage verwendet werden soll, wenn sich der Unternehmensstatus von `Rejected` oder `Blocked` in `Active` ändert, legen Sie **[!UICONTROL Default 'Company Status Change to Active 2' Email]** auf diese Vorlage fest. Standardmäßig wird die Vorlage `Company Status Active 2` verwendet.

   - Wenn Sie über eine vorbereitete E-Mail-Vorlage verfügen, die anstelle der Standardvorlage verwendet werden soll, wenn sich der Unternehmensstatus in `Rejected` ändert, legen Sie **[!UICONTROL Default 'Company Status Change to Rejected' Email]** auf diese Vorlage fest. Standardmäßig wird die Vorlage `Company Status Rejected` verwendet.

   - Wenn Sie über eine vorbereitete E-Mail-Vorlage verfügen, die anstelle der Standardvorlage verwendet werden soll, wenn sich der Unternehmensstatus in `Blocked` ändert, legen Sie **[!UICONTROL Default 'Company Status Change to Blocked' Email]** auf diese Vorlage fest. Standardmäßig wird die Vorlage `Company Status Blocked` verwendet.

   - Wenn Sie über eine vorbereitete E-Mail-Vorlage verfügen, die anstelle der Standardvorlage verwendet werden soll, wenn sich der Unternehmensstatus in `Pending Approval` ändert, legen Sie **[!UICONTROL Default 'Company Status Change to Pending Approval' Email]** auf diese Vorlage fest. Standardmäßig wird die Vorlage `Company Status Pending Approval` verwendet.

     Konfiguration von ![Kunden - Änderung des Unternehmensstatus](./assets/company-email-options-company-status-change.png){width="600" zoomable="yes"}

1. Füllen Sie den Abschnitt **[!UICONTROL Company Credit Emails]** aus:

   - Legen Sie **[!UICONTROL Company Credit Change Email Sender]** auf den [Speicherkontakt](../getting-started/store-details.md#store-email-addresses) fest, der benachrichtigt werden soll, wenn das einem Unternehmen zugewiesene Kreditlimit geändert wird. Standardmäßig wird die Benachrichtigung an den _Vertriebsmitarbeiter_ gesendet.

   - Geben Sie im Feld **[!UICONTROL Send Company Credit Change Email Copy To]** die E-Mail-Adresse jeder Person ein, die eine Kopie der Benachrichtigung über die Kreditänderung erhalten soll. Trennen Sie mehrere E-Mail-Adressen durch ein Komma.

   - Legen Sie **[!UICONTROL Send Email Copy Method]** auf einen der folgenden Werte fest, um zu bestimmen, wie die Kopie der Benachrichtigung gesendet wird:

     - `Bcc` - Sendet eine _Blinde Höflichkeitskopie_, indem der Empfänger in die Kopfzeile derselben E-Mail eingefügt wird, die an den Kunden gesendet wird. Der BCC-Empfänger ist für den Kunden nicht sichtbar.
     - `Separate Email` - Sendet die Kopie als separate E-Mail.

   - Wenn Sie E-Mail-Vorlagen vorbereitet haben, die anstelle der Standardvorlagen verwendet werden sollen, wählen Sie die Vorlage für jede der folgenden Benachrichtigungen aus, die an den Unternehmensadministrator gesendet werden.

     - **[!UICONTROL Allocated Email Template]**
     - **[!UICONTROL Updated Email Template]**
     - **[!UICONTROL Reimbursed Email Template]**
     - **[!UICONTROL Refunded Email Template]**
     - **[!UICONTROL Reverted Email Template]**

   Konfiguration von ![Kunden - E-Mails mit Firmenkrediten](./assets/company-email-options-company-credit.png){width="600" zoomable="yes"}

1. Klicken Sie abschließend auf **[!UICONTROL Save Config]**.
