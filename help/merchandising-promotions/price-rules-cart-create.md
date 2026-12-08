---
title: Erstellen einer Warenkorb-Preisregel
description: Erfahren Sie, wie Sie eine Warenkorb-Preisregel basierend auf Warenkorb- oder Produktattributen erstellen.
exl-id: 7260e7c3-3b1e-43e5-9c09-c40538e37378
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/wCXMFRIybcV59Hj3WwLoseT-IzxdfVCiS96rZv0enTY'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ce37b0c2df1f0d1b410cf3487e650d839ce4f8b5
workflow-type: tm+mt
source-wordcount: '3712'
ht-degree: 0%
---

# Erstellen einer Warenkorb-Preisregel

Führen Sie die folgenden Schritte aus, um eine Regel hinzuzufügen, die Bedingungen zu beschreiben und die Aktionen zu definieren. Füllen Sie auch die Kennzeichnungen aus und testen Sie die Regel. Preisregelbedingungen können auf Warenkorb- oder [Produktattributen](../catalog/product-attributes.md) oder [Real-Time CDP-Zielgruppen](#use-real-time-cdp-audiences-to-set-a-condition) basieren, jedoch nicht auf [anpassbaren Optionen](../catalog/settings-advanced-custom-options.md).

## Schritt 1: Regel hinzufügen

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**.

1. Klicken Sie auf **[!UICONTROL Add New Rule]** und führen Sie folgende Schritte aus:

   - Füllen Sie unter _[!UICONTROL Rule Information]_&#x200B;die Felder **[!UICONTROL Rule Name]**&#x200B;und **[!UICONTROL Description]**&#x200B;aus.

   - Wenn die Regel nicht sofort in Kraft treten soll, setzen Sie **[!UICONTROL Active]** auf `No`.

   ![Warenkorb-Preisregel - Regelinformationen](./assets/price-rule-cart-new.png){width="600" zoomable="yes"}

1. Gehen Sie wie folgt vor, um den [Umfang](../getting-started/websites-stores-views.md#scope-settings) der Regel festzulegen:

   - Select Die **[!UICONTROL Websites]**, in der die Promotion verfügbar sein soll.

   - Select : Die **[!UICONTROL Customer Groups]**, für die die Promotion gilt.

     Wenn die Promotion nur für registrierte Kunden verfügbar sein soll, **_wählen Sie nicht_** die Option `NOT LOGGED IN`.

1. Legen Sie die Regel, die mit oder ohne [Coupon](price-rules-cart-coupon.md) angewendet werden soll, wie folgt fest:

   - Damit die Warenkorbregel ohne Couponcode angewendet wird, legen Sie **[!UICONTROL Coupon]** auf `No Coupon` fest und fahren Sie mit Schritt 5 fort.

   - Um einen Coupon mit einer Preisregel zu verknüpfen, setzen Sie **[!UICONTROL Coupon]** auf `Specific Coupon` und gehen Sie wie folgt vor:

     - Geben Sie einen Freitext **[!UICONTROL Coupon Code]** ein, den der Kunde eingeben muss, um den Rabatt zu erhalten.

     - Um festzulegen, wie oft der Coupon verwendet werden kann, füllen Sie die folgenden Optionen aus:

     | Option | Beschreibung |
     |------|-----------|
     | `Uses per Coupon` | Bestimmt, wie oft der Gutscheincode verwendet werden kann. Wenn es keine Beschränkung gibt, lassen Sie das Feld leer. |
     | `Uses per Customer` | Bestimmt, wie oft die Warenkorbpreisregel von demselben registrierten Kunden verwendet werden kann, der zu einer der ausgewählten Kundengruppen gehört. Die Einstellung gilt nicht für Gasteinkäufer, die Mitglieder der Kundengruppe NOT LOGGED IN sind, oder für Kunden, die einkaufen, ohne sich bei ihren Konten anzumelden. Wenn es keine Beschränkung gibt, lassen Sie das Feld leer. |

     {style="table-layout:auto"}

     Weitere Informationen finden Sie unter [Gutscheincodes](price-rules-cart-coupon.md).

     ![Warenkorb-Preisregel - Couponeinstellungen](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

   - ![Magento Open Source](../assets/open-source.svg) (nur Magento Open Source) Verwenden Sie das _Kalendersymbol_ (![Kalendersymbol](../assets/icon-calendar.png)), um den Datumsbereich **[!UICONTROL From]** und **[!UICONTROL To]** für die Promotion auszuwählen.
   - ![Adobe Commerce](../assets/adobe-logo.svg) (Nur Adobe Commerce as a Cloud Service) Verwenden Sie das _Kalender_ (![Kalendersymbol](../assets/icon-calendar.png)), um den Datums- und Zeitbereich **[!UICONTROL From]** und **[!UICONTROL To]** für die Promotion auszuwählen.
   - ![Adobe Commerce](../assets/adobe-logo.svg) (Nur Adobe Commerce as a Cloud Service) Um jedem [benutzerdefinierten Couponcode](price-rules-cart-coupon.md#method-3-custom-coupon-codes) ein eigenes Ablaufdatum zu geben, legen Sie **[!UICONTROL Use individual coupon expiration dates]** auf `Yes` fest. Diese Option ist verfügbar, wenn **[!UICONTROL Coupon]** auf `Specific Coupon` gesetzt und **[!UICONTROL Use Auto Generation]** deaktiviert ist. Jeder Coupon funktioniert ab seinem eigenen Ablaufdatum oder am **[!UICONTROL To]**-Datum der Regel, je nachdem, was zuerst eintritt.

1. Geben Sie eine Zahl ein, um die **[!UICONTROL Priority]** dieser Preisregel in Bezug auf die Aktionseinstellungen anderer Preisregeln zu definieren, die gleichzeitig aktiv sind.

   Wenn mehrere Regeln oder Coupons für den Warenkorb auf dasselbe Produkt angewendet werden, wird zuerst die Regel mit der höchsten Priorität (niedrigste Zahl) angewendet. Regeln mit derselben Priorität werden nicht kombiniert. Sie werden basierend auf der Regel-ID separat angewendet. Um die Reihenfolge zu steuern, in der Rabatte angewendet werden, weisen Sie eindeutige Prioritäten zu und erwägen Sie, im Schritt „Aktionen“ die [nachfolgenden Preisregeln verwerfen](#step-3-define-the-actions), um das Stapeln von Rabatten zu verhindern.

1. Um die Regel auf veröffentlichte [RSS-Feeds](social-rss.md#rss-feeds) anzuwenden, setzen Sie **Public im RSS-Feed** auf `Yes`.

1. Klicken Sie auf **[!UICONTROL Save and Continue Edit]**.

   - ![Magento Open Source](../assets/open-source.svg) (Nur Magento Open Source) Nach dem Speichern der Regel wird der Name der Warenkorbpreisregel oben auf der Seite angezeigt.

   - ![Adobe Commerce](../assets/adobe-logo.svg) (Nur Adobe Commerce) Nach dem Speichern der Regel werden der Name der Warenkorbpreisregel und das Feld [Geplante Änderungen](price-rule-cart-scheduled-changes.md) oben auf der Seite angezeigt.

     ![Warenkorb-Preisregel - Geplante Änderungen](./assets/price-rule-cart-scheduled-changes.png){width="600" zoomable="yes"}

## Schritt 2: Bedingungen beschreiben

>[!NOTE]
>
>Wenn Sie Zielgruppen aus Real-Time CDP verwenden, fahren Sie mit [diesem Abschnitt](#use-real-time-cdp-audiences-to-set-a-condition) fort.

In diesem Schritt werden die Bedingungen beschrieben, die für eine Bestellung erfüllt sein müssen, um sich für die Promotion zu qualifizieren. Bedingungen wirken sich auf folgende Weise auf die Regeln für den Warenkorbpreis aus:

- Die Preisregel für den Warenkorb wird auf **_jedes_** Produkt im Warenkorb angewendet, wenn die Bedingungen auf der Registerkarte _[!UICONTROL Conditions]_&#x200B;erfüllt sind. Um die Anzahl der von der Warenkorbpreisregel betroffenen Produkte zu begrenzen, fügen Sie Bedingungen auf der Registerkarte&#x200B;_[!UICONTROL Actions]_ hinzu, um die Anzahl der Produkte zu begrenzen, die von der Warenkorbpreisregel betroffen sind.

- Wenn mindestens ein bedingtes Produktattribut einen leeren Wert aufweist, wird die Warenkorbpreisregel nicht auf das Produkt angewendet.

1. Wählen Sie im linken Bedienfeld **[!UICONTROL Conditions]** aus.

   ![Warenkorb-Preisregel - Bedingungen](./assets/conditions.png){width="600" zoomable="yes"}

   Die erste Bedingung wird standardmäßig angezeigt und weist folgende Status auf:

   `If **ALL** of these conditions are **TRUE**:`

   Die Anweisung enthält zwei fett gedruckte Links, auf die Sie klicken können, um die Auswahl der Optionen für diesen Teil der Anweisung anzuzeigen. Sie können unterschiedliche Bedingungen erstellen, indem Sie die Kombination dieser Werte ändern. Führen Sie einen der folgenden Schritte aus:

   - Klicken Sie auf **[!UICONTROL ALL]** und wählen Sie `ALL` oder `ANY`.
   - Klicken Sie auf **[!UICONTROL TRUE]** und wählen Sie `TRUE` oder `FALSE`.
   - Lassen Sie die Bedingung unverändert, um die Regel auf alle Produkte anzuwenden.

1. Klicken Sie auf _Hinzufügen_ (![Symbol hinzufügen](../assets/icon-add-green-circle.png)) am Anfang der nächsten Zeile und wählen Sie eine Option für die Bedingung aus, z. B. Warenkorbattribut, Produktunterauswahl oder Kombination.

   Für dieses Beispiel schließen Sie den nächsten Teil der Bedingung wie folgt ab:

   - Nach der Aufforderung zu **[!UICONTROL Choose the condition to add]** wählen Sie `Products Subselection` aus.

     ![Preisregelbedingung für den Warenkorb - Produktunterauswahl](./assets/price-rule-cart-condition-products-subselection.png){width="600" zoomable="yes"}

   - Klicken Sie in der Bedingungsanweisung auf **[!UICONTROL total quantity]** und wählen Sie `total quantity` oder `total amount` aus.

   >[!IMPORTANT]
   >
   >[!UICONTROL Total amount] ist eine Zeilensumme, daher sind Steuern nicht in der `total amount` für die Preisregel [!UICONTROL Products Subselection] für den Warenkorb enthalten. Verwenden Sie die Bedingung [!UICONTROL Subtotal (Incl. Tax)], um Steuern einzuschließen.

   - Klicken Sie in der Bedingungsanweisung auf **[!UICONTROL is]** und wählen Sie `greater than` aus.

1. Wenn der nächste Teil der Bedingung angezeigt wird, klicken Sie auf die Elemente der Anweisung, damit Sie sehen können, wo sich die einzelnen Links mit Variablenwerten befinden.

1. Klicken Sie auf „Mehr“ (…) Verknüpfen Sie und geben Sie `100` ein.

   Für diese Bedingung muss die Gesamtmenge des Warenkorbs `101` oder höher sein.

   ![Regelbedingung für Warenkorbpreis - Gesamtmengenwert](./assets/condition-products-subselection3.png){width="600" zoomable="yes"}

1. Klicken Sie auf **Hinzufügen** (![Symbol hinzufügen](../assets/icon-add-green-circle.png)) am Anfang der nächsten Zeile und fügen Sie dann eine Bedingung hinzu, die auf **Kategorie** basiert.

   ![Preisregelbedingung für den Warenkorb - Produktattributkategorie](./assets/condition-products-subselection4.png){width="600" zoomable="yes"}

1. Klicken Sie im nächsten Teil der Bedingung auf _mehr_ (**…**) Verknüpfen Sie , um das Eingabefeld anzuzeigen, und öffnen Sie dann die _Auswahl_ (![Listen-Symbol](../assets/icon-list-chooser.png)), um die Kategoriestruktur anzuzeigen.

1. Aktivieren Sie das Kontrollkästchen der Kategorie, die Sie als Bedingung für die Preisregel verwenden möchten, und klicken Sie auf das Symbol ![Hinzufügen](../assets/icon-checkmark-green-circle.png), um die Kategorieauswahl zu akzeptieren.

   Die Bedingung kann auf einer beliebigen Kategorie basieren, die ein untergeordnetes Element der [Stammkategorie](../catalog/category-root.md) des Stores ist.

   ![Preisregelbedingung für den Warenkorb - Produktkategorie](./assets/subselection-category.png){width="600" zoomable="yes"}

1. Um weitere Bedingungen hinzuzufügen, klicken Sie auf _Hinzufügen_ (![Symbol hinzufügen](../assets/icon-add-green-circle.png)) und definieren Sie eine weitere Bedingung.

   Sie können den Vorgang so oft wie nötig wiederholen, um die Bedingungen zu beschreiben, die für die Preisregel erfüllt werden müssen. Im Folgenden finden Sie einige Beispiele:

   **Beispiel 1:** Regionale Preisregel

   Um eine regionale Preisregel zu erstellen, verwenden Sie eines der folgenden Warenkorbattribute:

   - `Shipping Postcode`
   - `Shipping Region`
   - `Shipping State/Province`
   - `Shipping Country`

   **Beispiel 2:** Warenkorbsummen

   Um die Bedingung auf die Gesamtwerte des Warenkorbs zu stützen, verwenden Sie eines der folgenden Attribute für den Warenkorb:

   - `Subtotal`
   - `Total Items Quantity`
   - `Total Weight`

>[!NOTE]
>
>Bei mehreren parallelen Promotions wird die Bedingung _Zwischensumme_ auf die Zwischensumme **_der _Basis_ des Warenkorbs angewendet, bevor_** Rabatte gewährt werden.

>[!IMPORTANT]
>
>**Nur für Bestellungen**: Wenn eine Warenkorbpreisregel auf der Grundlage einer oder mehrerer bestimmter Zahlungsmethoden festgelegt wird, wird der Rabatt auf die Gesamtsumme angewendet, wenn eine Bestellung erstellt wird. Nachdem die Bestellung erstellt wurde, bleibt der Rabatt auf die Summe angewendet, wenn die Zahlungsmethode in eine geändert wird, die nicht von der Warenkorb-Preisregel abgedeckt wird.

### Hinzufügen eines Produktattributs zu Warenkorb-Preisregeln

1. Wechseln Sie zu **[!UICONTROL Stores]** > _[!UICONTROL Attributes]_>**[!UICONTROL Product]**&#x200B;und öffnen Sie das Produktattribut.

1. Wählen Sie im linken Bedienfeld **[!UICONTROL Storefront Properties]** aus.

1. **[!UICONTROL Use for Promo Rule Conditions]** auf `Yes` setzen.

1. Klicken Sie auf **[!UICONTROL Save Attribute]**.

1. Wechseln Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL Cart Price Rules]** und öffnen Sie die erforderliche Warenkorb-Preisregel.

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Condition]** und wählen Sie **[!UICONTROL Product attribute combination]** aus.

1. Legen Sie diese Bedingung auf einen der folgenden Werte fest:

   - Klicken Sie auf **[!UICONTROL FOUND]** und wählen Sie `FOUND` oder `NOT FOUND`.

   - Klicken Sie auf **[!UICONTROL ALL]** und wählen Sie `ALL` oder `ANY`.

1. Klicken Sie auf das Symbol _Hinzufügen_ (![Symbol hinzufügen](../assets/icon-add-green-circle.png)) und wählen Sie die **[!UICONTROL Product Attribute]** aus, die Sie für Bedingungen für Promotions-Regeln eingerichtet haben.

1. Klicken Sie auf **[!UICONTROL Save]**.

>[!NOTE]
>
>Bei Verwendung der Bedingung `is not one of` mit einem _SKU_-Produktattribut und einem konfigurierbaren Produkt müssen sowohl die übergeordneten als auch die untergeordneten Produkt-SKUs ausgewählt werden. Um zu vermeiden, dass alle untergeordneten SKUs in der Regel aufgelistet werden, können Sie die Bedingung `does not contain` mit gemeinsamen SKU-Teilen eines konfigurierbaren Produkts und seiner untergeordneten Produkte verwenden.

### Verwenden von Real-Time CDP-Zielgruppen zum Festlegen einer Bedingung

Sie können eine Bedingung für eine Warenkorb-Preisregel festlegen, die auf einer Real-Time CDP [Audience](../customers/audience-activation.md) basiert.

1. Erweitern Sie **[!UICONTROL Conditions]**, klicken Sie auf das Symbol &quot;+&quot; und wählen Sie **[!UICONTROL Real-Time CDP Audience]** aus der Liste aus.

   ![Zielgruppenbedingung für Select Real-Time CDP](./assets/rtcdp-conditions.png){width="300"}

1. Select die _Mehr_ (**…**) auf **[!UICONTROL Open Chooser]** klicken und alle verfügbaren Real-Time CDP-Zielgruppen anzeigen.

   ![Real-Time CDP-Zielgruppen anzeigen](./assets/rtcdp-conditions-chooser.png){width="600" zoomable="yes"}

1. Select : Die Real-Time CDP-Zielgruppe, die Sie für die Warenkorb-Preisregel verwenden möchten.

   | Option | Beschreibung |
   |------|-----------|
   | `ID` | Eine interne Kennung der im Admin verwendeten Zielgruppe |
   | `Real-Time CDP Audience ID` | Eindeutige Kennung der Zielgruppe, als sie in Experience Platform erstellt wurde |
   | `Name` | Name der Zielgruppe, z. B. `Orders over $50` |
   | `Description` | Beschreibung der Zielgruppe, z. B. `People who placed an order over $50 in the last month.`. |
   | `Source` | Gibt an, woher die Zielgruppe stammt, z. B. `Experience Platform`. |
   | `Website` | Gibt an, welche Website Sie mit dem Datenstrom verknüpft haben, der die Zielgruppen enthält. Sie erstellen diesen Link, wenn Sie Ihre Commerce-Instanz über die Erweiterung [[!DNL Data Connection]](https://experienceleague.adobe.com/de/docs/commerce/data-connection/fundamentals/connect-data) mit der Experience Platform verbinden. |

   {style="table-layout:auto"}

Im nächsten Schritt definieren Sie die Aktion, die ausgeführt werden soll, wenn die Bedingung erfüllt ist.

## Schritt 3: Definieren der Aktionen

Die Preisregelaktionen für den Warenkorb beschreiben, wie Preise aktualisiert werden, wenn die Bedingungen erfüllt sind.

1. Scrollen Sie nach unten zu **[!UICONTROL Actions]** und erweitern Sie den ![Erweiterungsselektor](../assets/icon-display-expand.png) im Abschnitt.

   ![Warenkorb-Preisregel - Aktionen &#x200B;](./assets/price-rule-cart-actions.png){width="600" zoomable="yes"}

1. **[!UICONTROL Apply]** auf eine der folgenden Rabattoptionen setzen:

   | Option | Beschreibung |
   |------|-----------|
   | `Percent of product price discount` | Rabattposition durch Abziehen eines Prozentsatzes vom ursprünglichen Preis. Der Rabatt gilt für jeden qualifizierten Artikel im Warenkorb. Beispiel: Geben Sie `10` in [!UICONTROL Discount Amount] für einen aktualisierten Preis ein, der 10 % niedriger ist als der ursprüngliche Preis. |
   | `Fixed amount discount` | Rabattartikel, indem ein fester Betrag vom ursprünglichen Preis jedes qualifizierten Artikels im Warenkorb abgezogen wird. Beispiel: Geben Sie `10` in [!UICONTROL Discount Amount] für einen aktualisierten Preis ein, der 10 $ unter dem ursprünglichen Preis liegt. |
   | Fester Rabatt für den gesamten Warenkorb | Rabatte auf den gesamten Warenkorb, indem ein fester Betrag von der Summe des Warenkorbs abgezogen wird. Beispiel: Geben Sie 10 in [!UICONTROL Discount Amount] ein, um 10 $ von der Gesamtsumme des Warenkorbs abzuziehen. Standardmäßig gilt der Rabatt nur für die Zwischensumme des Warenkorbs. Um den Rabatt auf die Zwischensumme und den separaten Versand anzuwenden, verwenden Sie die Option _[!UICONTROL Apply to Shipping Amount]_. |
   | `Buy X get Y free` | Definiert eine Menge X, die der Kunde erwerben muss, um eine Menge Y **desselben Produkts/derselben Variante** kostenlos zu erhalten. (Der Wert [!UICONTROL Discount Amount] ist Y.) Eine Gesamtmenge von X+Y desselben Artikels muss im Warenkorb vorhanden/hinzugefügt werden, damit der Rabatt angewendet werden kann. |
   | `Free Gift` | Fügt ein kostenloses Geschenkprodukt in den Warenkorb, wenn die Regelbedingungen erfüllt sind. Select Das kostenlose Produkt und die Menge, die dem Warenkorb hinzugefügt werden soll. <br/><br/>**Hinweis:** ![Adobe Commerce](../assets/adobe-logo.svg) Dies ist eine exklusive Funktion, die nur in Adobe Commerce verfügbar ist und nicht in Magento Open Source. ([Weitere Informationen](https://experienceleague.adobe.com/de/docs/commerce-admin/user-guides/home#product-editions)) <br/><br/>Diese Funktion wird in Luma-Storefronts nicht unterstützt. Es ist über [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift/) zugänglich und in Edge Delivery Services (EDS)-Storefronts verfügbar. |

   {style="table-layout:auto"}

   - Um Festbetragsrabatte einheitlich auf Websites mit unterschiedlichen Währungen anzuwenden (ohne von der globalen Basiswährung zu konvertieren), setzen Sie die Option **[!UICONTROL Catalog Price Scope]** auf `Website` und definieren Sie eine Basiswährung für jede Website.

   - Geben Sie **[!UICONTROL Discount Amount]** als Zahl ohne Symbole ein. Je nach ausgewählter Rabattoption kann die Zahl 10 beispielsweise einen Prozentsatz, einen festen Betrag oder eine Menge von Artikeln angeben.

   - Für einen _X-Rabatt erhalten_, geben Sie die Menge in das Feld **[!UICONTROL Discount Qty Step (Buy X)]** eines einzelnen Produkts/einer einzelnen Artikelnummer/eines einzelnen Zeileneintrags ein, den der Kunde erwerben muss, um den Rabatt auf die Y-Menge zu erhalten. Sowohl X als auch Y beziehen sich auf Mengen derselben SKU. Diese spezifische Menge (Varianten eines konfigurierbaren Produkts werden separat gezählt) des Artikels muss dem Warenkorb manuell hinzugefügt werden.

   - Geben Sie in das Feld **[!UICONTROL Maximum Qty Discount is Applied To]** die maximale Menge desselben Produkts ein, die für den Rabatt im selben Kauf qualifiziert werden kann.

   - Legen Sie **[!UICONTROL Apply to Shipping Amount]** (![Umschalter für Optionen](../assets/toggle-yes.png)) wie folgt fest:

     | Option | Beschreibung |
     |------|-----------|
     | `Yes` | Wendet den Rabattbetrag separat auf die Zwischensumme und die Versandbeträge an. |
     | `No` | Wendet den Rabattbetrag nur auf die Zwischensumme an. |

     {style="table-layout:auto"}

   - Um die Verarbeitung anderer Regeln nach Anwendung dieser Regel zu stoppen, setzen Sie **[!UICONTROL Discard Subsequent Rules]** (![Optionsschalter](../assets/toggle-yes.png)) auf `Yes`. Diese Einstellung verhindert, dass mehrere Rabatte auf dasselbe Produkt angewendet werden.

     | Option | Beschreibung |
     |------|-----------|
     | `Yes` | Verhindert die Anwendung anderer Preisregeln, die möglicherweise auf ein Produkt angewendet werden. Wenn mehrere Preisregeln für dasselbe Produkt gelten, wird nur die Preisregel mit der höchsten definierten Priorität (in einem Feld [!UICONTROL Priority] der Regel) auf das qualifizierte Produkt angewendet. Dadurch wird verhindert, dass mehrere Preisregeln gestapelt werden und unbeabsichtigte zusätzliche Rabatte bereitgestellt werden. |
     | `No` | Ermöglicht die Anwendung mehrerer Preisregeln auf dasselbe Produkt. Dies kann dazu führen, dass der Listenpreis gestapelt und mit mehreren Rabatten versehen wird. |

     {style="table-layout:auto"}

     >[!IMPORTANT]
     >
     >Um nachfolgende Regeln zu verwerfen, muss eine Preisregel die definierten Prioritäten verwenden, die im Feld Priorität jeder Regel festgelegt sind. Außerdem sollten für mehrere Regeln nicht dieselbe Priorität definiert sein. Siehe **[!UICONTROL Priority]** im Schritt _Neue Regel hinzufügen_.

1. Um die **_exakten_** Produkte im Warenkorb zu definieren, die von der Warenkorbpreisregel betroffen sind, fügen Sie die **_zusätzlichen_** Bedingungen hinzu, die für die Aktion erforderlich sind.

   Um festzustellen, ob auf Bestellungen, die die Bedingungen erfüllen, der kostenlose Versand angewendet wird, legen Sie **[!UICONTROL Free Shipping]** auf einen der folgenden Werte fest:

   | Option | Beschreibung |
   |------|-----------|
   | `No` | Kostenloser Versand ist nicht verfügbar. |
   | `For matching items only` | Kostenloser Versand ist nur für Artikel verfügbar, die den Bedingungen der Regel entsprechen. |
   | `For shipment with matching items` | Kostenloser Versand ist für jede Sendung verfügbar, die passende Artikel enthält. Die Versandmethode [Kostenloser Versand](../stores-purchase/shipping-free.md) muss aktiviert sein, um diese Option verwenden zu können. |

   {style="table-layout:auto"}

1. ![Adobe Commerce](../assets/adobe-logo.svg) (nur Adobe Commerce) Für **[!UICONTROL Add Rewards Points]** geben Sie die feste Anzahl von Punkten ein, die der Kunde **_einmal_** pro Bestellung verdient, wenn die Warenkorbpreisregel angewendet wird.

   Wenn die Belohnungspunkte nicht aktiviert sind, lassen Sie dieses Feld leer.

1. Klicken Sie abschließend auf **[!UICONTROL Save and Continue Edit]**.

## Schritt 4: Vervollständigen Sie die Beschriftungen

Die Bezeichnung wird im Abschnitt „Gesamtsummen“ der Bestellung angezeigt, um den Rabatt anzugeben. Der Titeltext ist nach dem Wort `Discount` in Klammern eingeschlossen. Sie können eine Standardbeschriftung für alle Shop-Ansichten eingeben oder für jede Ansicht eine andere Beschriftung eingeben.

![Warenkorb für Storefront - Rabattbeschriftungen](./assets/order-totals-section-discount-special.png){width="600"}

1. Scrollen Sie nach unten zu **[!UICONTROL Labels]** und erweitern Sie den ![Erweiterungsselektor](../assets/icon-display-expand.png)den Abschnitt.

1. Geben Sie den Text ein, der als **[!UICONTROL Default Rule Label for All Store Views]** verwendet werden soll.

   ![Warenkorb-Preisregel - Standardbezeichnung](./assets/label-default.png){width="600" zoomable="yes"}

1. Wenn Ihr Store mehrere Ansichten oder mehrere Websites mit mehreren Ansichten hat, geben Sie den entsprechenden Beschriftungstext für jede Ansicht ein.

   Wenn sich beispielsweise jede Shop-Ansicht in einer anderen Sprache befindet, geben Sie die Übersetzung der Beschriftung für jede Ansicht ein.

   ![Bestimmte Kennzeichnungen speichern](./assets/label-store-specific.png){width="600" zoomable="yes"}

## Schritt 5: Zugehörige dynamische Blöcke hinzufügen (optional)

{{ee-feature}}

[Dynamische Blöcke](../content-design/dynamic-blocks.md), die mit der Regel verknüpft sind, werden in der Storefront angezeigt, wenn die Bedingungen erfüllt sind.

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **[!UICONTROL Related Dynamic Blocks]**.

1. Verwenden Sie die [Suchfilter](../getting-started/admin-workspace.md), um die Blöcke zu finden, die Sie mit der Regel verknüpfen möchten.

1. Aktivieren Sie das Kontrollkästchen in der ersten Spalte, um den Block mit der Regel zu verknüpfen.

   Weitere Informationen finden Sie unter [Dynamische Blöcke in Preisregeln](../content-design/dynamic-blocks-price-rules.md).

## Schritt 6: Speichern und Testen der Regel

1. Klicken Sie abschließend auf **[!UICONTROL Save Rule]**.

1. Testen Sie die Regel, um sicherzustellen, dass sie korrekt funktioniert.

   Preisregeln werden jede Nacht automatisch mit anderen Systemregeln verarbeitet. Wenn Sie eine Preisregel erstellen, warten Sie, bis sie in das System aufgenommen wurde. Testen Sie auch die Regel, um sicherzustellen, dass sie korrekt funktioniert. Mit der Einführung neuer Regeln berechnet Commerce die Preise und Prioritäten entsprechend neu.

## Demo der Warenkorbpreisregel

In diesem Video erfahren Sie mehr über das Erstellen von Regeln für den Warenkorbpreis:

>[!VIDEO](https://video.tv.adobe.com/v/3411359?captions=ger&quality=12&learn=on)

## Feldbeschreibungen

### [!UICONTROL Rule Information]

| Feld | Beschreibung |
|--- |--- |
| [!UICONTROL Rule Name] | (Erforderlich) Der Name der Regel dient als interne Referenz. |
| [!UICONTROL Description] | Eine Beschreibung der Regel sollte den Zweck der Regel enthalten und erklären, wie sie verwendet wird. |
| [!UICONTROL Active] | (Erforderlich) Bestimmt, ob die Regel im Store aktiv ist. Optionen: `Yes` / `No` |
| [!UICONTROL Websites] | (Erforderlich) Gibt die Websites an, auf denen die Regel verwendet werden kann. |
| [!UICONTROL Customer Groups] | (Erforderlich) Identifiziert die Kundengruppen, für die die Regel gilt. |
| [!UICONTROL Coupon] | (Erforderlich) Zeigt an, ob der Regel ein Coupon zugeordnet ist. Optionen: <br/>**[!UICONTROL No Coupon]**- Der Regel ist kein Coupon zugeordnet.<br/>**[!UICONTROL Specific Coupon]** - Der Regel ist ein bestimmter Coupon zugeordnet. <br/>**[!UICONTROL Coupon Code]**- Geben Sie bei Aufforderung den Gutscheincode ein, den der Kunde eingeben muss, um die Promotion nutzen zu können.<br/>**[!UICONTROL Use Auto Generation]** - Select aktiviert das Kontrollkästchen, um automatisch mehrere Gutscheincodes zu generieren, die mit der Promotion verwendet werden können. <br/>**[!UICONTROL Auto]**- Zeigt den Abschnitt _[!UICONTROL Manage Coupon Codes]_&#x200B;an, um das Format der zu generierenden Couponcodes zu definieren. |
| [!UICONTROL Uses per Coupon] | Bestimmt, wie oft der Gutscheincode verwendet werden kann. Wenn es keine Beschränkung gibt, lassen Sie das Feld leer. |
| [!UICONTROL Uses per Customer] | Bestimmt, wie oft die Warenkorb-Preisregel von demselben registrierten Kunden verwendet werden kann, der zu einer ausgewählten Kundengruppe gehört. Gilt nicht für Gasteinkäufer, die Mitglieder der Kundengruppe NOT LOGGED IN sind, oder für Kunden, die einkaufen, ohne sich bei ihren Konten anzumelden. Für keine Beschränkung lassen Sie das Feld leer. |
| [!UICONTROL Use individual coupon expiration dates] | (Nur Adobe Commerce as a Cloud Service) Verfügbar, wenn **[!UICONTROL Coupon]** auf `Specific Coupon` gesetzt und **[!UICONTROL Use Auto Generation]** deaktiviert ist. Wenn er auf `Yes` gesetzt ist, funktioniert jeder benutzerdefinierte Couponcode ab seinem eigenen Ablaufdatum oder am **[!UICONTROL To]**-Datum der Regel, je nachdem, was zuerst eintritt. Bei Festlegung auf `No` (Standard) werden die Couponablaufdaten gespeichert, aber nicht erzwungen. Siehe [Benutzerdefinierte Gutscheincodes](price-rules-cart-coupon.md#method-3-custom-coupon-codes). |
| [!UICONTROL Priority] | Eine Zahl, die die Priorität dieser Regel im Verhältnis zu anderen angibt. Die Prioritäten vom höchsten zum niedrigsten sind `0,1,2,3...` |
| [!UICONTROL Public in RSS Feed] | Legt fest, ob die Promotion im öffentlichen RSS-Feed Ihres Stores enthalten ist. Optionen: `Yes` / `No` |
| [!UICONTROL From] | ![Magento Open Source](../assets/open-source.svg) (nur Magento Open Source) Das erste Datum, an dem der Coupon verwendet werden kann.<br><br>![Adobe Commerce](../assets/adobe-logo.svg) (nur [!DNL Adobe Commerce as a Cloud Service]) Datum und Uhrzeit der Verwendung des Coupons. |
| [!UICONTROL To] | ![Magento Open Source](../assets/open-source.svg) (nur Magento Open Source) Das letzte Datum, an dem der Coupon verwendet werden kann.<br><br>![Adobe Commerce](../assets/adobe-logo.svg) (nur [!DNL Adobe Commerce as a Cloud Service]) Das letzte Datum und die letzte Uhrzeit, zu der der Coupon verwendet werden kann. |

{style="table-layout:auto"}

### [!UICONTROL Conditions]

Gibt die Bedingungen an, die erfüllt sein müssen, bevor die Warenkorbpreisregel in Kraft tritt. Wenn Sie das Feld leer lassen, gilt die Regel für alle Produkte im Warenkorb. Bedingungen können auf einer beliebigen Kombination aus Warenkorb- und Produktattributen basieren. [Anpassbare Optionen](../catalog/settings-advanced-custom-options.md) können jedoch nicht in Warenkorb-Preisregelbedingungen referenziert werden.

| Feld | Beschreibung |
|--- |--- |
| [!UICONTROL **Artikelattribut für den Warenkorb**] |  |
| [!UICONTROL Price in cart] | Produktpreis. Die Regel gilt, wenn der Produktpreis in der Warenkorbbedingung erfüllt ist. |
| [!UICONTROL Quantity in cart] | Produktmenge. Die Regel gilt, wenn die Produktmenge in der Warenkorbbedingung erfüllt ist. |
| [!UICONTROL Row total in cart] | Summe der Produktzeilen. Die Regel gilt, wenn die Bedingung für die gesamte Produktzeile im Warenkorb erfüllt ist. |
| [!UICONTROL **Produktattribut**] |  |
| [!UICONTROL Attribute Set] | Produktattribut festgelegt. Die Regel gilt, wenn das Produkt die Produktattributbedingung erfüllt. |
| [!UICONTROL Category/Other attribute] | Produktkategorie/anderes Attribut. Die Regel gilt, wenn entweder das Produkt selbst oder die untergeordneten Elemente die Kategorie-/andere Attributbedingung erfüllen. Für das Attribut muss [!UICONTROL Use for Promo Rule Conditions] auf `Yes` gesetzt sein. |
| [!UICONTROL Category/Other attribute (Children Only)] | Untergeordnete Produktkategorie/anderes Attribut Die Regel gilt, wenn nur die untergeordneten Produkteigenschaften die Kategorie-/andere Attributbedingung erfüllen (das Produkt selbst ist hier nicht markiert). Das Attribut muss [!UICONTROL Use for Promo Rule Conditions] bis `Yes` aufweisen. |
| [!UICONTROL Category/Other attribute (Parent Only)] | Übergeordnete Produktkategorie/anderes Attribut. Die Regel gilt nur, wenn das Produkt selbst die Kategorie-/andere Attributbedingung erfüllt (untergeordnete Produkte sind hier nicht markiert). Für das Attribut muss [!UICONTROL Use for Promo Rule Conditions] auf `Yes` gesetzt sein. |
| [!UICONTROL **Warenkorbattribut**] |  |
| [!UICONTROL Subtotal (Excl. Tax)] | Zwischensumme zum Warenkorb (ohne Steuer). Die Regel gilt, wenn der Warenkorb die Bedingung „Zwischensumme (ohne Steuer)“ erfüllt. |
| [!UICONTROL Subtotal (Incl. Tax)] | Warenkorb-Zwischensumme (einschließlich Steuer). Die Regel gilt, wenn der Warenkorb die Bedingung für Zwischensummen (einschließlich Steuern) erfüllt. |
| [!UICONTROL Subtotal] | Warenkorb-Zwischensumme. Die Regel gilt, wenn der Warenkorb eine Teilsummenbedingung erfüllt. Scheck schließt Steuern gemäß den aktuellen Steuereinstellungen ein oder aus. |
| [!UICONTROL Total Items Quantity] | Gesamtmenge aller Produkte im Warenkorb. Die Regel gilt, wenn der Warenkorb eine Bedingung für die Gesamtmenge der Artikel erfüllt. |
| [!UICONTROL Total Weight] | Gesamtgewicht aller Produkte im Warenkorb. Die Regel gilt, wenn der Warenkorb die Bedingung für das Gesamtgewicht erfüllt. |
| [!UICONTROL Payment Method] | Bei der Kasse ausgewählte Zahlungsmethode. Die Regel gilt, wenn die Bedingung für die Zahlungsmethode erfüllt ist. |
| [!UICONTROL Shipping Method] | Bei der Kasse ausgewählte Versandart. Die Regel gilt, wenn die Bedingung für die Versandmethode erfüllt ist. |
| [!UICONTROL Shipping Postcode] | Postleitzahl der Lieferadresse. Die Regel gilt, wenn die Lieferadresse die Postleitzahl-Bedingung erfüllt. |
| [!UICONTROL Shipping Region] | Region der Versandadresse. Die Regel gilt, wenn die Lieferadresse die Regionsbedingung erfüllt. |
| [!UICONTROL Shipping State/Province] | Lieferadresse Bundesland/Region. Die Regel gilt, wenn die Lieferadresse die Bedingung Bundesland/Provinz erfüllt. |
| [!UICONTROL Shipping Country] | Lieferadresse Land. Die Regel gilt, wenn die Lieferadresse die Landesbedingung erfüllt. |
| [!UICONTROL Customer Segment] | Die Regel gilt, wenn ein registrierter oder Gast-Kunde die Kundensegmentbedingung erfüllt. |

### [!UICONTROL Actions]

| Feld | Beschreibung |
|--- |--- |
| [!UICONTROL Apply] | Bestimmt die Art der Berechnung, die auf den Kauf angewendet wird. Optionen: <br/>**[!UICONTROL Percent of product price discount]**- Rabattartikel, indem ein Prozentsatz vom ursprünglichen Preis abgezogen wird. Beispiel: Geben Sie `10` in _[!UICONTROL Discount Amount]_&#x200B;für einen aktualisierten Preis ein, der 10 % niedriger ist als der ursprüngliche Preis.<br/>**[!UICONTROL Fixed amount discount]**- Rabattartikel, indem ein fester Betrag vom ursprünglichen Preis jedes qualifizierten Artikels im Warenkorb abgezogen wird. Beispiel: Geben Sie `10` in&#x200B;_[!UICONTROL Discount Amount]_ für einen aktualisierten Preis ein, der 10 $ unter dem ursprünglichen Preis liegt. <br/>**[!UICONTROL Fixed amount discount for whole cart]**- Rabatt auf den gesamten Warenkorb, indem ein fester Betrag von der Zwischensumme des Warenkorbs abgezogen wird. Beispiel: Geben Sie `10` in _[!UICONTROL Discount Amount]_&#x200B;ein, um $10 von der Zwischensumme des Warenkorbs abzuziehen. Standardmäßig gilt der Rabatt nur für die Zwischensumme des Warenkorbs. Um den Rabatt auf die Zwischensumme anzuwenden und separat zu versenden, siehe_Auf Versandbetrag anwenden _.<br/>**[!UICONTROL Buy X Get Y Free (discount amount is Y)]**- Definiert eine Menge, die der Kunde erwerben muss, um eine Menge kostenlos zu erhalten. (Das&#x200B;_[!UICONTROL Discount Amount]_ ist Y.) <br/>**[!UICONTROL Free Gift]**- Fügt ein kostenloses Geschenkprodukt zum Warenkorb hinzu, wenn die Regelbedingungen erfüllt sind. Select Das kostenlose Produkt und die Menge, die dem Warenkorb hinzugefügt werden soll. ![Adobe Commerce](../assets/adobe-logo.svg) (nur Adobe Commerce). Diese Funktion wird in Luma-Storefronts nicht unterstützt. Es ist über [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift/) zugänglich und in Edge Delivery Services (EDS)-Storefronts verfügbar. |
| [!UICONTROL Discount Amount] | (Erforderlich) Der Rabattbetrag, der angeboten wird. |
| [!UICONTROL Maximum Qty Discount is Applied To] | Legt die maximale Anzahl von Produkten fest, auf die der Rabatt im selben Kauf angewendet werden kann. |
| [!UICONTROL Discount Qty Step (Buy X)] | Legt die Anzahl der Produkte fest, die durch `X` in einer `Buy X Get Y Free`-Promotion repräsentiert werden. Definiert außerdem, wie viele Produkte in Stapeln zum Warenkorb hinzugefügt werden müssen, um `Fixed amount discount`- und `Percent of product price discount`-Promotions anzuwenden. |
| [!UICONTROL Apply to Shipping Amount] | Legt fest, ob der Rabatt separat auf die Zwischensumme und die Versandbeträge angewendet wird. Andernfalls wird sie nur auf die Zwischensumme angewendet. Optionen: `Yes` / `No` |
| [!UICONTROL Discard Subsequent Rules] | Bestimmt, ob Regeln niedrigerer Priorität (1 ist die höchste Priorität) auf das Produkt angewendet werden können, wenn diese Warenkorb-Preisregel eine Übereinstimmung aufweist. Aktivieren Sie diese Option, um zu verhindern, dass mehrere Rabatte auf dasselbe Produkt angewendet werden. Optionen: `Yes` / `No` |
| [!UICONTROL Free Shipping] | Legt fest, ob der kostenlose Versand in der Promotion enthalten ist und falls ja, für welche Artikel. Optionen: <br/>**[!UICONTROL No]**- Für die aktuelle Regel ist kein kostenloser Versand verfügbar.<br/>**[!UICONTROL For matching items only]** - Kostenloser Versand ist nur für bestimmte Artikel im Warenkorb verfügbar, die der Regel entsprechen. <br/>**[!UICONTROL For shipment with matching items]**- Für alle Artikel im Warenkorb ist ein kostenloser Versand verfügbar. Die Versandmethode [Kostenloser Versand](../stores-purchase/shipping-free.md) muss aktiviert sein, um diese Option verwenden zu können. |
| [!UICONTROL Add Reward Points] | ![Adobe Commerce](../assets/adobe-logo.svg) (nur Adobe Commerce) Gibt die Anzahl von [Prämienpunkten](rewards-loyalty.md) an, die vom Kunden bei Anwendung der Preisregel verdient werden. |

{style="table-layout:auto"}

### [!UICONTROL Labels]

| Feld | Beschreibung |
|--- |--- |
| [!UICONTROL Default Rule Label for All Store Views] | Eine Standardbeschriftung, die den Rabatt angibt und für alle Store-Ansichten verwendet werden kann. |
| [!UICONTROL Store View Specific Labels] | Gibt ggf. eine andere Beschriftung an, um den Rabatt für jede Shop-Ansicht anzugeben. |

{style="table-layout:auto"}

### [!UICONTROL Related Dynamic Blocks]

{{ee-feature}}

Identifiziert alle [dynamischen Blöcke](../content-design/dynamic-blocks.md), die mit der Regel verknüpft sind.
