---
title: Kategorieattribute
description: Erstellen und verwalten Sie Kategorieattribute in Ihrem Katalog.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# Kategorieattribute

>[!NOTE]
>
>Diese Funktion ist für **Adobe Commerce in der Cloud oder lokal** verfügbar, die über [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/overview) in Adobe Commerce Optimizer integriert sind.

Kategorieattribute sind zusätzliche Felder, mit denen Kategorien in Ihrem Katalog beschrieben werden. Sie können beispielsweise Felder für einen Kategorieuntertitel oder eine Zusammenfassung hinzufügen. Die Store-Konfiguration definiert, welche Attribute beim Konfigurieren einer Kategorie verfügbar sind.

Sie können ein Kategorieattribut als einen der folgenden Typen definieren:

* `Text Field` - Ein einzeiliges Feld zur Eingabe von Text, z. B. einem Untertitel.
* `Text Area` - Ein mehrzeiliges Feld zur Eingabe eines längeren Texts, z. B. einer Zusammenfassung.
* `Yes/No` - Eine Auswahl mit vordefinierten `Yes`- und `No`-Werten
* `Date` - Ein Feld zum Auswählen oder Eingeben eines Datums, das angibt, wann ein Ereignis auftritt.

## Kategorieattribute verwalten

Auf der Seite _[!UICONTROL Category Attributes]_&#x200B;werden die Attribute angezeigt, die für Kategorien verfügbar sind.

![Raster für Kategorieattribute](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

Das Raster enthält die folgenden Informationen:

| Spalte | Beschreibung |
|--- |--- |
| [!UICONTROL ID] | Die dem Attribut zugewiesene eindeutige Kennung. |
| [!UICONTROL Attribute Code] | Der interne Name, mit dem das Attribut identifiziert wird. |
| [!UICONTROL Default Label] | Die Beschriftung, die das Attribut identifiziert. |
| [!UICONTROL Data Type] | Der Typ der Informationen, die das Attribut enthält. |

{style="table-layout:auto"}

Verwenden Sie die [Filtersteuerelemente](../getting-started/admin-grid-controls.md), um ein Kategorieattribut im Raster zu finden. Verwenden Sie das Menü **[!UICONTROL Select]** in der Spalte _[!UICONTROL Action]_, um ein Attribut zu verwalten.

## Kategorieattribut erstellen

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**.

1. Klicken Sie oben rechts auf **[!UICONTROL Add New Attribute]**.

   ![Eigenschaften der Kategorieattribute](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. Geben Sie für **[!UICONTROL Default Label]** einen Titel ein, der das Attribut identifiziert.

1. Eindeutige **[!UICONTROL Attribute Code]** eingeben.

   Der Attributcode muss Kleinbuchstaben und Zahlen verwenden, wobei Unterstriche zulässig sind. Der Code muss mit einem Buchstaben beginnen und darf keine Leerzeichen enthalten.

1. Legen Sie **[!UICONTROL Data Type]** auf den Typ der Informationen fest, die das Attribut enthält.

   | Datentyp | Beschreibung |
   |--- |--- |
   | [!UICONTROL Text Field] | Ein einzeiliges Feld zur Texteingabe. |
   | [!UICONTROL Text Area] | Ein mehrzeiliges Feld zur Eingabe eines längeren Textes. |
   | [!UICONTROL Yes/No] | Eine Auswahl mit vordefinierten `Yes`- und `No`-Werten. |
   | [!UICONTROL Date] | Ein Feld zur Auswahl oder Eingabe eines Datums. |

   {style="table-layout:auto"}

1. Klicken Sie auf **[!UICONTROL Save]**.
