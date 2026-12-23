---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: Überprüfen Sie die Konfigurationseinstellungen auf der Seite [!UICONTROL Customers] > [!UICONTROL Wish List] des Commerce-Administrators.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '270'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>Eine Wunschliste ermöglicht registrierten Kunden, eigene Kollektionen von Produkten zu erstellen, die sie in Zukunft kaufen möchten. Wunschlisten können von Kunden gemeinsam genutzt werden.

## [!UICONTROL General Options]

![Allgemeine Optionen](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Feld | [Umfang](../../getting-started/websites-stores-views.md#scope-settings) | Beschreibung |
|--- |--- |--- |
| [!UICONTROL Enabled] | Shop-Ansicht | Aktiviert das Wunschzettelmodul für Ihren Shop. Optionen: `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | Shop-Ansicht | Gibt die Sichtbarkeit der Wunschlisten in der Seitenleiste an. <br/>Optionen: `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | Website | ![Adobe Commerce](../../assets/adobe-logo.svg) (Nur Adobe Commerce as a Cloud Service) Legt fest, ob Käufer nicht vorrätige Produkte auf Wunschlisten hinzufügen können. Diese Einstellung wirkt sich nur auf das Verhalten der Wunschliste aus. Dies ändert weder die Sichtbarkeit des Katalogs noch die Skalierbarkeit des Produkts. Optionen: `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | Shop-Ansicht | ![Adobe Commerce](../../assets/adobe-logo.svg) (Nur Adobe Commerce) Wenn auf `Yes` eingestellt, können Kundinnen und Kunden mehrere Wunschlisten erstellen und verwalten. Optionen: `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | Shop-Ansicht | ![Adobe Commerce](../../assets/adobe-logo.svg) (Nur Adobe Commerce) Wenn mehrere Wunschlisten aktiviert sind, bestimmt die maximale Anzahl von Wunschlisten, die Kundinnen und Kunden mit ihrem Konto verknüpfen können. |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![Freigabeoptionen](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Feld | [Umfang](../../getting-started/websites-stores-views.md#scope-settings) | Beschreibung |
|--- |--- |--- |
| [!UICONTROL Email Sender] | Shop-Ansicht | Bestimmt den Store-Kontakt, der als Absender der Nachricht angezeigt wird, die bei der Freigabe einer Wunschliste gesendet wird. Standardkontakt: `General Contact` |
| [!UICONTROL Email Template] | Shop-Ansicht | Bestimmt die E-Mail-Vorlage, die für die Nachricht verwendet wird, die gesendet wird, wenn eine Wunschliste freigegeben wird. Standardvorlage: `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | Shop-Ansicht | Bestimmt die maximale Anzahl von E-Mails, die in einem Batch gesendet werden können. Das Festlegen einer Höchstgrenze kann die Last auf dem Server reduzieren. Die maximal zulässige Anzahl ist 10.000. Standardwert: `10` |
| [!UICONTROL Email Text Length Limit] | Shop-Ansicht | Bestimmt die maximale Anzahl von Zeichen, die in der Nachricht enthalten sein können. Die maximal zulässige Anzahl ist 10.000. Standardwert: `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![Link auf meiner Wunschliste](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Feld | [Umfang](../../getting-started/websites-stores-views.md#scope-settings) | Beschreibung |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | Website | Konfiguriert die Anzeige der Wunschzettelzusammenfassung im Kundenkonto-Dashboard. Optionen: `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
