---
title: Übersicht über freigegebene Kataloge
description: Erfahren Sie mehr über die von Adobe Commerce B2B bereitgestellten freigegebenen Kataloge und darüber, wie Sie sie zur Pflege von Gated-Katalogen mit benutzerdefinierter Preisgestaltung für verschiedene Unternehmenskonten verwenden können.
exl-id: cf7c9099-9b7d-407b-adb9-06a4815624ee
feature: B2B, Companies, Catalog Management
TQID: 'https://experienceleague.adobe.com/9w%2D%2D%2DIjoMFMTgsCSfjp8E0W7Xlp0dxvExVyLMCAJw-c'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: b01a71b7-d17a-42b2-a9ac-af4b8d9d2ef5
    internal-label: 2FA
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '598'
ht-degree: 0%
---
# Übersicht über freigegebene Kataloge

Mit Adobe Commerce B2B können Sie _freigegebene_ Kataloge mit benutzerdefinierten Preisen für verschiedene Unternehmen verwalten. Zusätzlich zum standardmäßigen _primären_ Produktkatalog bietet er dem Kunden Zugriff auf zwei Arten von freigegebenen Katalogen mit unterschiedlichen Preisstrukturen.

Wenn die Funktion [Freigegebener Katalog](enable-basic-features.md) in der Konfiguration aktiviert ist, bleibt der ursprüngliche primäre Katalog im Administrator sichtbar, aber nur der standardmäßige (allgemeine) freigegebene Katalog ist in der Storefront sichtbar. Darüber hinaus können benutzerdefinierte Kataloge erstellt werden, die nur für Mitglieder bestimmter [Firmen-](account-companies.md)-Konten sichtbar sind.

Für den öffentlichen freigegebenen Katalog `Default (General)` müssen Sie Produkte zuweisen, um den Katalog in der Storefront anzuzeigen. Standardmäßig ist es leer und enthält keine Produkte.

>[!NOTE]
>
>**[B2B-Version 1.3.0](release-notes.md#b2b-v130) und höher** - Wenn Sie einen freigegebenen Katalog erstellen, wird jede [Kategorieberechtigung](../catalog/category-permissions.md) für den Katalog auf _[!UICONTROL Allow for the Display Product Prices]_&#x200B;und&#x200B;_[!UICONTROL Add to Cart]_ für Kundengruppen festgelegt, denen dieser Zugriff in den Einstellungen für Katalogberechtigungen zugewiesen ist. Zuvor wurden diese Einstellungen automatisch auf `Deny` festgelegt, selbst wenn die Katalogberechtigungen auf `Allow` festgelegt waren.

>[!IMPORTANT]
>
>Alle vorhandenen [Gruppenberechtigungseinstellungen](../configuration-reference/catalog/catalog.md#category-permissions) werden von **_allen_** Kategorien im Katalog ignoriert, wenn die Funktion **_[!UICONTROL Shared Catalog]_** aktiviert ist. [!UICONTROL Shared Catalog] kontrolliert alle Kategorieberechtigungen im Katalog vollständig, wenn er aktiviert ist.

Die Seite _[!UICONTROL Shared Catalogs]_&#x200B;bietet Zugriff auf die Tools, die zum Verwalten Ihrer freigegebenen Kataloge verwendet werden. Die Seite ähnelt mit Filtern und Aktionssteuerelementen dem standardmäßigen [Admin Workspace](../getting-started/admin-workspace.md). Im Raster werden alle freigegebenen Kataloge aufgelistet, einschließlich des standardmäßigen öffentlichen freigegebenen Katalogs und aller benutzerdefinierten Kataloge, die Sie eingerichtet haben.

![Freigegebene Kataloge](./assets/shared-catalogs-grid.png){width="700" zoomable="yes"}

## Auf die Seite [!UICONTROL Shared Catalogs] zugreifen

Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Catalog]** > **[!UICONTROL Shared Catalogs]**.

## Aktionssteuerelemente

Die [Aktionssteuerelemente](../getting-started/admin-actions-control.md) in der oberen linken Ecke können mit dem Massenaktionssteuerelement verwendet werden, um ausgewählte freigegebene Kataloge zu löschen, die nicht mehr benötigt werden. Im Raster enthält die Spalte _[!UICONTROL Actions]_&#x200B;die vollständige Auswahl an Tools zur Verwaltung Ihrer freigegebenen Kataloge.

![Aktionen für freigegebene Kataloge](./assets/shared-catalog-grid-action-column-controls.png){width="350"}

| Kontrolle | Beschreibung |
|------|-----------|
| [[!UICONTROL Set Pricing and Structure]](catalog-shared-pricing-structure.md) | Bestimmt die Produktauswahl und die benutzerdefinierten Preise, die im freigegebenen Katalog verfügbar sind. |
| [[!UICONTROL Assign Companies]](catalog-shared-assign-companies.md) | Legt fest, welche Unternehmen auf einen freigegebenen Katalog zugreifen können. |
| [[!UICONTROL General Settings]](catalog-shared-manage.md) | Bestimmt die Katalogdetailinformationen, einschließlich Name, Katalogtyp, Kundensteuerklasse und Beschreibung. |
| [!UICONTROL Delete] | Löscht die ausgewählten freigegebenen Kataloge. |

{style="table-layout:auto"}

## Spaltenbeschreibungen

| Überschrift | Beschreibung |
|--- |--- |
| [!UICONTROL Select] | Wählt freigegebene Katalogdatensätze zum Anwenden einer Aktion aus. Mit dem Steuerelement in der Kopfzeile können Sie alle freigegebenen Katalogdatensätze im Raster auswählen oder die Auswahl aufheben. Aktivieren Sie das Kontrollkästchen, um einen einzelnen freigegebenen Katalog auszuwählen. |
| [!UICONTROL ID] | Eine eindeutige numerische Kennung, die beim Erstellen des Katalogs nacheinander zugewiesen wird. |
| [!UICONTROL Name] | Der Name des freigegebenen Katalogs. Standardmäßig ist der standardmäßige (allgemeine) freigegebene Katalog verfügbar. |
| [!UICONTROL Type] | Gibt den Typ des freigegebenen Katalogs an als: <br/>**[!UICONTROL Public]**- Der standardmäßige öffentliche freigegebene Katalog wird automatisch bei der Installation von Adobe Commerce B2B erstellt. Sie ist zunächst den Kundengruppen `General` und `Not Logged In` zugewiesen und für Gäste und einzelne angemeldete Kunden sichtbar, die keiner Firma zugeordnet sind. Das System unterstützt jeweils nur einen öffentlichen freigegebenen Katalog.<br/>**[!UICONTROL Custom]** - Ein benutzerdefinierter freigegebener Katalog enthält Preise, die nur für angemeldete Mitarbeiter der zugewiesenen Unternehmenskonten sichtbar sind. Sie können beliebig viele benutzerdefinierte freigegebene Kataloge erstellen. |
| [!UICONTROL Customer Tax Class] | Die Steuerklasse, die der entsprechenden Debitorengruppe zugeordnet ist. Diese Spalte wird nicht im Standardraster angezeigt, kann jedoch hinzugefügt werden, indem das Spalten-Layout geändert wird. |
| [!UICONTROL Created At] | Datum und Uhrzeit der Erstellung des freigegebenen Katalogs. |
| [!UICONTROL Created By] | Der Vor- und Nachname des Store-Administrators, der den freigegebenen Katalog erstellt hat. |
| [!UICONTROL Action] | Listet Aktionen auf, die auf ausgewählte Kataloge angewendet werden können. Optionen: `Set Pricing and Structure` / `Assign Companies` / `General Settings` / `Delete` |

{style="table-layout:auto"}
