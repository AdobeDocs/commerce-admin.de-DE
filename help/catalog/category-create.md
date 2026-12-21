---
title: Kategorien erstellen
description: Je nach der in der Konfiguration festgelegten maximalen Menütiefe können Sie beliebig viele zusätzliche Unterkategorien erstellen.
exl-id: 8ba5fc1a-3bf2-4a29-bbc3-709fc0ad7497
feature: Catalog Management, Categories
TQID: https://experienceleague.adobe.com/BZwvDT-VCy2JS9RpQT-IdG9s22genACydrfHcyWmCls
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f9328d84176d537c56109420039f13ef196f869f
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 0%
---
# Kategorien erstellen

Die Kategoriestruktur Ihres Katalogs ist wie ein umgekehrter Baum, wobei das Stammverzeichnis an der Spitze steht. Jeder Abschnitt der Baumstruktur kann erweitert und reduziert werden. Alle deaktivierten oder ausgeblendeten Kategorien werden ausgegraut. Die Kategorien auf der ersten Ebene (unter dem [Stamm](category-root.md)) werden normalerweise als Optionen im [Hauptmenü](navigation-top.md) angezeigt. Je nach der in der Konfiguration festgelegten maximalen Menütiefe können Sie beliebig viele zusätzliche Unterkategorien erstellen. Kategorien können per Drag-and-Drop an andere Stellen in der Baumstruktur verschoben werden. Die Kategorie-ID-Nummer wird oben auf der Seite in Klammern hinter dem Kategorienamen angezeigt.

Für eine Website mit mehreren [Stores](../stores-purchase/stores.md#add-stores) können Sie für jeden Store eine andere Stammkategorie erstellen, die den Kategoriesatz definiert, der für die [obere Navigation](navigation-top.md) verwendet wird.

![Kategoriestruktur](./assets/category-selected.png){width="700" zoomable="yes"}

## Best Practices

Verwenden Sie diese Best Practices, wenn Sie Kategorien planen und erstellen.

### Kategoriestruktur

Die Struktur der Kategorien im Hauptmenü kann sich auf das Kundenerlebnis und die Leistung auswirken. Es empfiehlt sich, eine übergeordnete Kategorie auf oberster Ebene zu identifizieren und zu vermeiden, dass andere Kategorien denselben Namen haben. Anstatt beispielsweise mehrere Kategorien für „Kinder“ in verschiedenen Abteilungen wie `Clothing/Kids`, `Shoes/Kids`, `Accessories/Kids` zu organisieren. Es kann effizienter sein, die übergeordnete Kategorie `Kids` der obersten Ebene zu erstellen und dann unten nach Bedarf Unterkategorien zu erstellen. Konsistent mit der Kategoriestruktur sein und denselben Ansatz für alle Produkttypen in Ihrem Katalog verwenden.

### Geschäftsregeln und Automatisierung

Beachten Sie die Kategoriestruktur und die verfügbaren Attributwerte, wenn Sie Business-Logik verwenden, um ähnliche Elemente auf einer Katalogseite anzuzeigen oder eine personalisierte Promotion, einen automatisierten Prozess oder Suchkriterien einzurichten. Wenn Sie beispielsweise „Polo“ als übergeordnete Kategorie angeben, können die Ergebnisse Produkte mit gemischtem Geschlecht und unangemessenem Alter enthalten. Wenn Sie jedoch eine bestimmte Unterkategorie von Poloshirts abgleichen, sind die Ergebnisse enger und werden wahrscheinlich einen bestimmten Kunden ansprechen. Die Ergebnisse können sogar noch spezifischer sein, wenn sie mit anderen Attributwerten kombiniert werden, die auf einen bestimmten Kunden abzielen. Berücksichtigen Sie die Anzahl der Produkte, die gefiltert und abgerufen werden müssen, wenn auf einen bestimmten Kategoriepfad verwiesen wird. Der Unterschied bei den Ergebnissen kann dramatisch sein. Beachten Sie die verschiedenen Ergebnisse, die von den folgenden Kategoriepfaden zurückgegeben werden:

- `[Category:  All Products/Shirts/Father's Day/Polos/Sale]`
- `[Category Path: Men/Shirts/Polos]`
- `[Child Category: Polos]`

Kategoriale Beziehungen müssen klar definiert werden, z. B.:

- Übergeordnete Kategorie
- Unterkategorie
- Kategoriepfad

Definieren Sie auch alle zugehörigen Keywords und Attribute, z. B.:

- Verfügbarkeit
- Verkaufspreis
- Marke
- Größe
- Farbe

## Schritt 1: Kategorie erstellen

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**.

1. Um zu bestimmen, wo die neue Kategorie verfügbar sein soll, legen Sie **[!UICONTROL Store View]** fest.

1. Wählen Sie in der Kategoriestruktur die übergeordnete Kategorie der neuen Kategorie aus.

   Das übergeordnete Element befindet sich eine Ebene über der neuen Kategorie.

   Wenn Sie von Anfang an ohne Daten beginnen, enthält die Liste möglicherweise nur zwei Kategorien: _Standardkategorie_, die das Stammverzeichnis ist, und eine _Beispielkategorie_

1. Klicken Sie auf **[!UICONTROL Add Subcategory]**.

## Schritt 2: Vervollständigen Sie die grundlegenden Informationen

1. Wenn die Kategorie sofort im Store verfügbar sein soll, setzen Sie **[!UICONTROL Enable Category]** auf `Yes`.

1. Um die Kategorie in die [obere Navigation](navigation-top.md) aufzunehmen, setzen Sie **[!UICONTROL Include in Menu]** auf `Yes`.

1. Geben Sie **[!UICONTROL Category Name]** ein.

   ![Grundlegende Kategorieinformationen](./assets/catalog-categories-currently-active.png){width="500" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Save]** und fahren Sie fort.

## Schritt 3: Kategorieinhalt vervollständigen

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Content]**.

   ![Kategorieinhalt](./assets/category-content.png){width="600" zoomable="yes"}

1. Um ein **[!UICONTROL Category Image]** oben auf der Seite anzuzeigen, können Sie entweder Ihr eigenes Bild hochladen oder ein Bild verwenden, das im [Medienspeicher](../content-design/media-storage.md) vorhanden ist.

   - Um Ihr eigenes Bild hochzuladen, klicken Sie auf **[!UICONTROL Upload]** und wählen Sie das Bild aus, das Sie für die Kategorie darstellen möchten.

   - Um Bilder aus dem Medienspeicher zu verwenden, klicken Sie auf **[!UICONTROL Select from Gallery]** und wählen Sie das Bild aus, das Sie für die Kategorie darstellen möchten.

   Innerhalb der Mediensammlung können Sie auch die [Adobe Stock-Integration](../content-design/adobe-stock.md) verwenden, um ein passendes Bild zu finden, indem Sie auf **[!UICONTROL Search Adobe Stock]** klicken.

   >[!NOTE]
   >
   > Wenn AEM Assets aktiviert ist, finden Sie unter [Kategorien verwalten](../content-design/aem-assets-manage.md) weitere Informationen.

1. Geben Sie für **[!UICONTROL Description]** den Text oder andere Inhalte ein, die auf der Landingpage der Kategorie angezeigt werden sollen.

   Weitere Informationen finden Sie unter [Kategorieinhalt](categories-content-settings.md).

1. Um einen Inhaltsbaustein in die Landingpage der Kategorie aufzunehmen, wählen Sie die **[!UICONTROL CMS Block]** aus, die Sie anzeigen möchten.

1. Klicken Sie auf **[!UICONTROL Save]** und fahren Sie fort.

## Schritt 4: Anzeigeeinstellungen abschließen

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Display Setting]**.

   ![Anzeigeeinstellungen](./assets/category-display-settings.png){width="600" zoomable="yes"}

   Weitere Informationen zu diesen Optionen finden Sie unter Weitere Informationen zu diesen Optionen finden Sie unter [Anzeigeeinstellungen](categories-display-settings.md).

1. Legen Sie **[!UICONTROL Display Mode]** auf einen der folgenden Werte fest:

   - `Products Only`
   - `Static Block Only`
   - `Static Block and Products`

1. Wenn die Kategorieseite den Abschnitt _`Filter by Attribute`_der mehrschichtigen Navigation enthalten soll, setzen Sie **[!UICONTROL Anchor]**&#x200B;auf `Yes`.

1. Wählen Sie für die **[!UICONTROL Available Product Listing Sort By]** Optionen einen oder mehrere der verfügbaren Werte aus, damit Kunden die Liste sortieren können. Diese Einstellung gilt nicht für das Widget [!DNL Live Search] [Produktlistenseite](https://experienceleague.adobe.com/en/docs/commerce/live-search/live-search-storefront/plp-styling).

   Standardmäßig sind alle verfügbaren Werte enthalten. Um die Auswahl zu ändern, deaktivieren Sie das Kontrollkästchen **[!UICONTROL Use All]**. Die Werte können beispielsweise Folgendes umfassen:

   - `Position`
   - `Product Name`
   - `Price`

1. Um die standardmäßige Sortierreihenfolge für die Kategorie festzulegen, wählen Sie den Wert **[!UICONTROL Default Product Listing Sort By]**. Diese Einstellung gilt nicht für das Widget [!DNL Live Search] [Produktlistenseite](https://experienceleague.adobe.com/en/docs/commerce/live-search/live-search-storefront/plp-styling).

1. Gehen Sie wie folgt vor, um die Standardeinstellung für die mehrschichtige Navigation [Preisschritt](navigation-layered.md#configure-price-navigation) zu ändern:

   - Deaktivieren Sie das Kontrollkästchen **[!UICONTROL Use Config Settings]**.

   - Geben Sie den Wert ein, der als inkrementeller Preisschritt für die mehrschichtige Navigation verwendet werden soll.

1. Klicken Sie auf **[!UICONTROL Save]** und fahren Sie fort.

## Schritt 5: Vervollständigen Sie die Einstellungen für die Suchmaschinenoptimierung

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Search Engine Optimization Settings]**.

   ![Suchmaschinenoptimierung](./assets/categories-search-engine-optimization.png){width="600" zoomable="yes"}

   Weitere Informationen zu diesen Optionen finden Sie unter [Suchmaschinenoptimierung](categories-search-engine-optimization.md).

1. Die folgenden [Metadaten](../merchandising-promotions/meta-data.md) für die Kategorie ausfüllen:

   - [!UICONTROL Meta Title]
   - [!UICONTROL Meta Keywords]
   - [!UICONTROL Meta Description]

1. Klicken Sie auf **[!UICONTROL Save]** und fahren Sie fort.

## Schritt 6: Wählen Sie die Produkte in der Kategorie

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Products in Category]**.

   ![Produkte in Kategorie](./assets/category-products-in-category.png){width="600" zoomable="yes"}

   Weitere Informationen zu diesen Optionen finden Sie unter [Produkte in Kategorie](categories-product-assignments.md).

1. Verwenden Sie bei Bedarf die [Filter](../getting-started/admin-grid-controls.md), um die Produkte zu finden.

   Um alle Datensätze anzuzeigen, die noch nicht in der Kategorie enthalten sind, setzen Sie die Datensatzauswahl in der ersten Spalte auf `No` und klicken Sie auf **[!UICONTROL Search]**.

1. Aktivieren Sie in der ersten Spalte das Kontrollkästchen für jedes Produkt, das in die Kategorie aufgenommen werden soll.

1. Klicken Sie auf **[!UICONTROL Save]** und fahren Sie fort.

## Schritt 7: Festlegen der Kategorieberechtigungen

{{ee-feature}}

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Category Permissions]**.

1. Wählen Sie für eine Installation mit mehreren Sites die **[!UICONTROL Website]**, für die die Kategorieberechtigungen gelten.

1. Wählen Sie die **[!UICONTROL Customer Group]**, für die die Kategorieberechtigungen gelten.

   ![Adobe Commerce B2B](../assets/b2b.svg) ([Nur Adobe Commerce B2B](../b2b/introduction.md)) Bei Bedarf können Sie stattdessen **[!UICONTROL Shared Catalog]** auswählen.

1. Legen Sie die folgenden Berechtigungen nach Bedarf fest:

   - [!UICONTROL Browsing Category]
   - [!UICONTROL Display Product Prices]
   - [!UICONTROL Add to Cart]

1. Um eine weitere Berechtigungsregel hinzuzufügen, klicken Sie auf **[!UICONTROL New Permission]** und wiederholen Sie den Vorgang.

   ![Kategorieberechtigungen](./assets/category-create-permissions.png){width="600" zoomable="yes"}

## Schritt 8: Zuweisen benutzerdefinierter Attributwerte

>[!NOTE]
>
>Diese Funktion ist für **Adobe Commerce in der Cloud oder lokal** verfügbar, die über [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/overview) in Adobe Commerce Optimizer integriert sind.

Kategorieattribute sind Felder, die Kategorien in Ihrem Katalog beschreiben. Beispielsweise könnte eine Kategorie einen Untertitel oder eine Zusammenfassung haben. Die Attribute, die beim Konfigurieren einer Kategorie verfügbar sind, werden durch die Konfiguration der Store-Ansicht bestimmt.
Weitere Informationen zum Erstellen und Verwalten dieser Attribute finden Sie unter [Kategorieattribute](categories-attributes.md).

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Custom Attributes]**.

1. Geben Sie für jedes Attribut einen Wert ein oder wählen Sie ihn aus:

   - Text in eine [!UICONTROL Text Field] oder [!UICONTROL Text Area] eingeben.
   - Select `Yes` oder `No` für ein [!UICONTROL Yes/No]-Attribut.
   - Datum für ein [!UICONTROL Date]-Attribut eingeben oder auswählen.

1. Klicken Sie auf **[!UICONTROL Save]**.

## Schritt 9: Fertigstellen der Designeinstellungen

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Design]**.

1. Legen Sie die Designeinstellungen nach Bedarf fest:

   - ([Nur Adobe Commerce B2B](../b2b/introduction.md)) Um die Design-Einstellungen der übergeordneten Kategorie auf diese Kategorie anzuwenden, setzen Sie **[!UICONTROL Use Parent Category Settings]** auf `Yes`.

   - Um das Design der Kategorieseiten zu ändern, wählen Sie die **[!UICONTROL Theme]** aus, die Sie anwenden möchten.

   - Um das Spalten-Layout der Kategorieseiten zu ändern, wählen Sie die **[!UICONTROL Layout]** aus, die Sie anwenden möchten.

   - Um benutzerdefinierten Code einzugeben, geben Sie gültigen XML-Code in das Feld **[!UICONTROL Layout Update XML]** ein.

   - Um dasselbe Design für Produktseiten zu verwenden, setzen Sie **[!UICONTROL Apply Design to Products]** auf `Yes`.

   ![Entwurfseinstellungen](./assets/category-design.png){width="600" zoomable="yes"}

1. ![Magento Open Source](../assets/open-source.svg) (Nur Magento Open Source) Gehen Sie wie folgt vor, um die Aktualisierung des Designs für einen bestimmten Zeitraum zu planen:

   - Erweitern Sie den Abschnitt _[!UICONTROL Schedule Design Update]_.

   - Verwenden Sie den Kalender (![Kalendersymbol](../assets/icon-calendar.png)), um die Zeitplanaktualisierungsdaten **[!UICONTROL from]** und **[!UICONTROL to]** auszuwählen.

   ![Geplantes Design-Update](./assets/category-scheduled-design-update.png){width="600" zoomable="yes"}

1. Klicken Sie abschließend auf **[!UICONTROL Save]**.
