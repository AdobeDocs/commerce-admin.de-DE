---
title: Couponcodes
description: Erfahren Sie, wie Sie Gutscheincodes mit Warenkorbpreisregeln verwenden können, um einen Rabatt anzuwenden, wenn eine Reihe von Bedingungen erfüllt ist.
exl-id: 4f2e6203-0de2-44eb-a5f7-edd7b5f714d1
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/axmELQfcYT3VH7GBKMh-Z3xdN1v6eROpIp9FDYb6zBg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fe1b5eaa3b540d86c6657616eaa7d16accb9116e
workflow-type: tm+mt
source-wordcount: '2736'
ht-degree: 0%
---
# Couponcodes

Gutscheincodes werden mit [Warenkorb-Preisregeln](price-rules-cart.md) verwendet, um einen Rabatt anzuwenden, wenn eine Reihe von Bedingungen erfüllt ist. Beispielsweise kann ein Gutscheincode für eine bestimmte Kundengruppe oder für jede Person erstellt werden, die einen Kauf über einen bestimmten Betrag tätigt. Um den Gutschein auf einen Kauf anzuwenden, kann der Kunde den Gutscheincode im Warenkorb oder möglicherweise in der Kasse Ihres _Geschäfts mit Beton_ eingeben. Im Folgenden finden Sie einige Möglichkeiten, wie Sie Gutscheine in Ihrem Store verwenden können:

- Gutscheine per E-Mail an Kunden senden
- Produzieren gedruckter Coupons
- Erstellen von Gutscheinen für mobile Benutzer im Geschäft

Couponcodes können per E-Mail gesendet oder in Newslettern, Katalogen und Werbung eingeschlossen werden. Die Liste der Gutscheincodes kann exportiert und an eine kommerzielle Druckerei gesendet werden. Sie können auch Gutscheine im Geschäft mit einem schnellen Antwort-Code erstellen, den Käufer mit ihrem Smartphone scannen können. Der QR-Code kann auf eine Seite auf Ihrer Website mit weiteren Informationen über die Promotion verlinken.

Ab Commerce 2.4.7 können Käufer mehrere Coupons auf einen Warenkorb anwenden. Händler können auch mehrere Gutscheine mit Shopping-Hilfe beantragen.

>[!NOTE]
>
>Regeln für den Warenkorbpreis, die dieselbe Priorität haben, führen nicht zu einem kombinierten Rabatt. Jede Regel (Coupon) wird separat auf übereinstimmende Produkte angewendet, und zwar einzeln entsprechend der Warenkorb-Preisregel-ID in der Datenbank. Um die Reihenfolge zu steuern, in der Rabatte angewendet werden, empfiehlt Adobe, für jede zusätzliche Warenkorb-Preisregel eine andere Priorität festzulegen.

## Gutscheincodes konfigurieren

>[!BEGINSHADEBOX]

Standardmäßig unterstützt Commerce zwei Methoden zum Erstellen von Gutscheincodes:

1. Erstellen eines einzelnen spezifischen Gutscheincodes
1. Mehrere _zufällige_ Gutscheincodes werden generiert

Wenn Sie bereits über eine Liste von Gutscheincodes verfügen, die Sie importieren und mit einer Warenkorb-Preisregel verknüpfen möchten, sollten Sie eine Erweiterung aus der [Commerce Marketplace](https://marketplace.magento.com/) verwenden.

>[!ENDSHADEBOX]

Die Länge und das Format der automatisch generierten Couponcodes werden von der Konfiguration gesteuert. Die Zeichen können auf alle Zahlen, alle Buchstaben oder eine Kombination festgelegt werden. Sie können in festgelegten Abständen einen Bindestrich einfügen, um die Lektüre zu vereinfachen, und ein Präfix und ein Suffix hinzufügen, um den Code mit einer bestimmten Kampagne oder Initiative zu verknüpfen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Erweitern Sie im linken Bereich **[!UICONTROL Customers]** und wählen Sie **[!UICONTROL Promotions]**.

   ![Kundenkonfiguration - automatisch generierte spezifische Gutscheincodes](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Erweitern Sie den Abschnitt **[!UICONTROL Auto Generated Specific Coupon Codes]**.

   ![Kundenkonfiguration - automatisch generierte spezifische Gutscheincodes](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Geben Sie **[!UICONTROL Code Length]** ein, einschließlich Präfix, Suffix und Trennzeichen.

1. Legen Sie **[!UICONTROL Code Format]** auf einen der folgenden Werte fest:

   - `Alphanumeric`
   - `Alphabetical`
   - `Numeric`

1. Geben Sie für **[!UICONTROL Code Prefix]** den Wert ein, der am Anfang aller Couponcodes angezeigt werden soll.

1. Geben Sie für **[!UICONTROL Code Suffix]** den Wert ein, der am Ende aller Couponcodes angezeigt werden soll.

1. Geben Sie für **[!UICONTROL Dash Every X Characters]** die Anzahl der Zeichen zwischen den einzelnen Bindestrichen ein.

   Couponcodes mit unterschiedlichen Bindestrichmustern werden als unterschiedliche Codes betrachtet, auch wenn die Zahlen gleich sind.

1. Klicken Sie abschließend auf **[!UICONTROL Save Config]**.

## Erstellen von Gutscheinen

>[!NOTE]
>
>[!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."} Bevor Sie Coupons erstellen, überprüfen Sie mit dem Befehl `bin/magento cron:run`, ob Cron ausgeführt wird. Weitere Informationen finden Sie unter [Cron über die Befehlszeile ausführen](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#run-cron-from-the-command-line) im _Konfigurationshandbuch_.

### Methode 1: Erstellen eines bestimmten Coupons

1. Befolgen Sie die Anweisungen zum Erstellen einer [Warenkorb-Preisregel](price-rules-cart.md).

1. Legen Sie **[!UICONTROL Coupon]** im Abschnitt **[!UICONTROL Rule Information]** auf `Specific Coupon` fest.

1. Geben Sie eine **[!UICONTROL Coupon Code]** ein, die mit der Promotion verwendet werden soll.

   Das Format des Codes (numerisch, alphanumerisch oder alphabetisch) wird durch die [Konfiguration](#configure-coupon-codes) bestimmt.

1. Gehen Sie wie folgt vor, um zu begrenzen, wie oft der Coupon verwendet werden kann:

   - Geben Sie die Zahl von **[!UICONTROL Uses per Coupon]** ein.
   - Geben Sie die Zahl von **[!UICONTROL Uses per Customer]** ein.

   Lassen Sie diese Felder leer, um sie unbegrenzt zu verwenden.

   ![Warenkorb-Preisregel - Couponinformationen](./assets/coupon-info.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >Wird ein Coupon von mehreren Kunden gleichzeitig verwendet, kann es vorkommen, dass die festgelegte Nutzungsbeschränkung aufgrund einer verzögerten Verarbeitung des Coupons überschritten wird.

1. Gehen Sie wie folgt vor, um den Gutschein für einen bestimmten Zeitraum gültig zu machen:

   - ![Magento Open Source](../assets/open-source.svg) (nur Magento Open Source) Füllen Sie die Datumsangaben **Von** und **Bis** aus. Um das Datum auszuwählen, klicken Sie auf das Symbol **Kalender** (![Kalendersymbol](../assets/icon-calendar.png)) neben jedem Feld. Wenn Sie den Datumsbereich leer lassen, läuft die Regel nicht ab.

   - ![Adobe Commerce](../assets/adobe-logo.svg) (nur Adobe Commerce) Führen Sie einen der folgenden Schritte aus:

     **Option 1:** Neue Aktualisierung planen

     - Klicken Sie oben rechts auf der Seite auf **[!UICONTROL Schedule New Update]**.

       ![Aktualisierung planen](./assets/coupon-schedule-new-update.png){width="600" zoomable="yes"}

     - Geben Sie **[!UICONTROL Update Name]** und **[!UICONTROL Description]** ein.

     - Wählen Sie das **Startdatum** und **[!UICONTROL End Date]** aus dem Kalender ( ![Kalendersymbol](../assets/icon-calendar.png) ). Wenn Sie den Datumsbereich leer lassen, läuft die Regel nicht ab.

     - Klicken Sie abschließend auf **[!UICONTROL Save]**.

       ![Warenkorb-Preisregel - Geplante Änderung](./assets/coupon-scheduled-change.png){width="600" zoomable="yes"}

     **Option 2:** Zu einer vorhandenen Aktualisierung zuweisen:

     - **[!UICONTROL Assign to Another Update]** auswählen.

     - Suchen Sie das Update in der Liste und klicken Sie auf **[!UICONTROL Select]**.

1. Füllen Sie die [Warenkorb-Preisregel](price-rules-cart.md) nach Bedarf aus.

### Methode 2: Erzeugen eines Couponbatches

Die Erstellung von Rabattgutscheinen ist ein asynchroner Vorgang, der im Hintergrund ausgeführt wird, damit Sie in der Admin weiterarbeiten können, ohne auf den Abschluss des Vorgangs zu warten. Wenn die Aufgabe abgeschlossen ist, wird eine Meldung angezeigt.

1. Befolgen Sie die Anweisungen zum Erstellen einer [Warenkorb-Preisregel](price-rules-cart.md).

1. Aktivieren Sie unter **[!UICONTROL Coupon Code]** das Kontrollkästchen **[!UICONTROL Use Auto Generation]**.

1. Um zu begrenzen, wie oft jeder Kunde den Coupon verwenden kann, geben Sie die Anzahl von **[!UICONTROL Uses per Customer]** ein.

   ![Warenkorb-Preisregel - Erstellt automatisch nummerierte Gutscheine](./assets/coupon-auto.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >Wird ein Coupon von mehreren Kunden gleichzeitig verwendet, kann es vorkommen, dass die festgelegte Nutzungsbeschränkung aufgrund einer verzögerten Verarbeitung des Coupons überschritten wird.

1. Scrollen Sie nach unten und erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) im Abschnitt **[!UICONTROL Manage Coupon Codes]**. Gehen Sie dann wie folgt vor:

   ![Warenkorb-Preisregel - Couponcodes verwalten](./assets/manage-coupon-codes.png){width="600" zoomable="yes"}

   - Geben Sie für **[!UICONTROL Coupons Qty]** die Anzahl der Coupons ein, die Sie generieren möchten.

   - Geben Sie **[!UICONTROL Code Length]** ein, ohne das Präfix, das Suffix oder die Trennzeichen.

   - Legen Sie **[!UICONTROL Code Format]** auf einen der folgenden Werte fest:

     - `Alphanumeric`
     - `Alphabetical`
     - `Numeric`

   - (Optional) Geben Sie eine **[!UICONTROL Code Prefix]** ein, die am Anfang des Codes hinzugefügt werden soll.

   - (Optional) Geben Sie eine **[!UICONTROL Code Suffix]** ein, die am Ende des Codes hinzugefügt werden soll.

   - (Optional) Geben Sie für **[!UICONTROL Dash Every X Characters]** die Anzahl der Zeichen zwischen den einzelnen Bindestrichen ein. Wenn der Code beispielsweise 12 Zeichen lang ist und alle vier Zeichen ein Bindestrich vorhanden ist, sieht er wie `xxxx-xxxx-xxxx` aus. Bindestriche erleichtern das Lesen und die Eingabe von Codes.

1. Klicken Sie abschließend auf **[!UICONTROL Generate]**.

   Das System zeigt `Message is added to queue, wait to get your coupons soon` an.

   Nach Abschluss des Cron-Auftrags wird die Liste der generierten Codes angezeigt.

   | Feld | Beschreibung |
   |-------------|-------------|
   | [!UICONTROL Coupon Code] | Ein eindeutiger Code von Coupons, der erstellt wurde und für den Empfang spezieller Bedingungen verwendet werden kann. |
   | [!UICONTROL Created] | Das Datum, an dem der Couponcode erstellt wurde. |
   | [!UICONTROL Used] | Gibt an, ob der Coupon verwendet wurde. |
   | [!UICONTROL Times Used] | Gibt an, wie oft der Couponcode verwendet wurde. |

   {style="table-layout:auto"}

Sie können Gutscheincodes in eine CSV- oder Excel-XML-Datei exportieren, indem Sie das Dateiformat auswählen und auf **[!UICONTROL Export]** klicken.

Um Gutscheincodes zu löschen, wählen Sie einen oder mehrere Codes aus der Liste aus. Select `Delete` aus dem **[!UICONTROL Actions]**-Selektor und dann auf **[!UICONTROL Submit]** klicken.

### Methode 3: Benutzerdefinierte Gutscheincodes

[!BADGE Nur SaaS]{type=Positive url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce as a Cloud Service- und Adobe Commerce Optimizer-Projekte (von Adobe verwaltete SaaS-Infrastruktur)."}

Nachdem Sie eine [Warenkorb-Preisregel](price-rules-cart.md) erstellt haben, können Sie der Regel manuell benutzerdefinierte Gutscheincodes hinzufügen.

1. Wechseln Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;und wählen Sie die Regel aus, der Sie benutzerdefinierte Couponcodes hinzufügen möchten.

1. Erweitern Sie den Abschnitt **[!UICONTROL Manage Coupon Codes]** und klicken Sie auf **[!UICONTROL Add Custom Coupon]**.

   Das Raster enthält eine Spalte **[!UICONTROL Expiration]**, die das Ablaufdatum jedes Coupons in der Zeitzone des Stores anzeigt. Sie können das Raster nach dieser Spalte filtern und sortieren.

   ![Benutzerdefinierte Gutscheincodes](./assets/custom-coupon-codes.png){width="600" zoomable="yes"}

1. Geben Sie im Dialogfeld **[!UICONTROL Add Custom Coupon]** den Couponcode ein, den Sie für die Warenkorbpreisregel verwenden möchten.

1. (Optional) Wenn **[!UICONTROL Use individual coupon expiration dates]** für die Regel aktiviert ist, wählen Sie mit dem _Kalender_ (![Kalendersymbol](../assets/icon-calendar.png)) einen **[!UICONTROL Expiration Date]** für den Coupon aus. Datum und Uhrzeit befinden sich in der Zeitzone des Stores. Lassen Sie das Feld leer, um einen Gutschein ohne eigenes Ablaufdatum zu erhalten.

1. Klicken Sie auf **[!UICONTROL Save]**.

   ![Gutscheincodes hinzufügen](./assets/add-custom-coupon.png){width="600" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Save]**, um die Warenkorb-Preisregel zu aktualisieren.

Um benutzerdefinierte Gutscheincodes zu löschen, wählen Sie die zu löschenden Codes im Raster und dann **[!UICONTROL Delete]** aus der Auswahl **[!UICONTROL Actions]** aus.

Um benutzerdefinierte Gutscheincodes zu bearbeiten, ihr Ablaufdatum zu ändern oder Nutzungsdetails anzuzeigen, klicken Sie auf **[!UICONTROL Edit]** in der Spalte **[!UICONTROL Actions]**.

<InlineAlert variant="info" slots="text"/>

Der Haupt-Couponcode, der zur Warenkorbpreisregel gehört, kann nicht bearbeitet oder gelöscht werden.

![Gutscheincodes bearbeiten](./assets/edit-coupon-code.png){width="600" zoomable="yes"}

Beim Exportieren von Gutscheincodes enthält die Datei eine Spalte `Expiration (UTC)` mit dem Ablaufdatum jedes Gutscheins in UTC.

#### Ablaufdaten des Coupons

Standardmäßig laufen alle Couponcodes einer Warenkorb-Preisregel am **[!UICONTROL To]**-Datum der Regel ab. Um einzelne benutzerdefinierte Gutscheincodes zu unterschiedlichen Zeiten zu beenden (z. B. einen Code für eine E-Mail-Kampagne, die vor einem Code für Social Media endet), aktivieren Sie **[!UICONTROL Use individual coupon expiration dates]** in den [Regeleinstellungen](price-rules-cart-create.md#step-1-add-a-rule). Diese Option ist für Regeln verfügbar, bei denen **[!UICONTROL Coupon]** auf `Specific Coupon` gesetzt und **[!UICONTROL Use Auto Generation]** deaktiviert ist.

![Ablaufdaten der einzelnen Gutscheine verwenden](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

Wenn die Option aktiviert ist:

- Jeder benutzerdefinierte Couponcode funktioniert ab seinem eigenen Ablaufdatum oder am **[!UICONTROL To]**-Datum der Regel, je nachdem, was zuerst eintritt. Ein Ablaufdatum, das nach dem **[!UICONTROL To]**-Datum der Regel liegt, hat keine Auswirkungen.
- Ein Couponcode ohne Ablaufdatum folgt den Datumsangaben **[!UICONTROL From]** und **[!UICONTROL To]** der Regel.
- Vergangene Ablaufdaten können nicht gespeichert werden.
- Der Haupt-Couponcode der Regel hat kein eigenes Ablaufdatum.

Wenn die Option deaktiviert ist, werden die Couponablaufdaten gespeichert, aber nicht erzwungen, und alle Couponcodes folgen den Regeldaten.

#### Benutzerdefinierte Gutscheincodes für Massenimport

Wenn Sie über eine Liste vordefinierter Gutscheincodes verfügen, können Sie diese aus einer CSV-Datei an die Warenkorbpreisregel anhängen, anstatt jeden Code einzeln hinzuzufügen. Die CSV-Datei kann aus einer einzelnen Spalte mit den Couponcodes bestehen oder ein optionales Ablaufdatum für jeden Code enthalten.

1. Wechseln Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;und wählen Sie die Regel aus, in die Sie benutzerdefinierte Couponcodes importieren möchten.

1. Erweitern Sie den Abschnitt **[!UICONTROL Manage Coupon Codes]** und klicken Sie auf **[!UICONTROL Import]**.

   >[!NOTE]
   >
   >Die Schaltfläche **[!UICONTROL Import]** ist in gespeicherten Regeln für den Warenkorbpreis verfügbar, wobei **[!UICONTROL Coupon]** auf `Specific Coupon` gesetzt und **[!UICONTROL Use Auto Generation]** deaktiviert ist.

1. Klicken Sie im Dialogfeld **[!UICONTROL Import Coupons]** auf **[!UICONTROL Choose File]** und wählen Sie die CSV-Datei aus, die die Couponcodes enthält, die Sie importieren möchten.

   Die CSV-Datei muss die folgenden Anforderungen erfüllen:

   | Anforderung | Wert |
   |-------------|-------|
   | Maximale Anzahl von Codes pro Datei | 1,000 |
   | Maximale Dateigröße | 512 KB |
   | Maximale Code-Länge | 255 Zeichen pro Code |
   | Code duplizieren | In derselben Datei nicht zulässig |

   {style="table-layout:auto"}

   Um Ablaufdaten festzulegen, fügen Sie eine Kopfzeile mit einer `code` Spalte und einer `expiration_date` Spalte hinzu. Eine Datei mit mehr als einer Spalte muss eine Kopfzeile enthalten. Andere Spalten werden ignoriert.

   | Spalte | Beschreibung |
   |--------|-------------|
   | `code` | Erforderlich. Der Gutscheincode. |
   | `expiration_date` | Optional. Das Ablaufdatum in UTC im Format `YYYY-MM-DD` oder `YYYY-MM-DD HH:MM:SS`. Ein Datum ohne Uhrzeit läuft am Ende dieses Tages ab (`23:59:59` UTC). Lassen Sie den Wert für einen Coupon ohne eigenes Ablaufdatum leer. |

   {style="table-layout:auto"}

   Beispiel:

   ```csv
   code,expiration_date
   NEWSLETTER10,2027-04-15
   INFLUENCER10,2027-04-30 18:00:00
   VIP10,
   ```

   >[!NOTE]
   >
   >Ablaufdaten werden nur erzwungen, wenn **[!UICONTROL Use individual coupon expiration dates]** für die Regel aktiviert ist. Wenn die Option deaktiviert ist, werden die Datumsangaben importiert, aber nicht erzwungen, und das Importergebnis zeigt einen Hinweis an.
   >
   >Zeilen mit einem Datum in der Vergangenheit werden nicht importiert und als ungültig gemeldet. Zeilen mit einem ungültigen Datumsformat werden ebenfalls nicht importiert. Bereits vorhandene Codes werden übersprungen und ihre Ablaufdaten werden nicht aktualisiert.

   Nachdem die Datei ausgewählt wurde, zeigt das Dialogfeld ein **[!UICONTROL Preview]** an, das die Anzahl der Codes, die importiert werden können, sowie ein Beispiel für die ersten Codes aus der Datei anzeigt.

   ![Dialogfeld „Gutscheine importieren“](./assets/import-custom-coupons.png){width="600" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Import]**. Das Dialogfeld zeigt eine Zusammenfassung mit der Anzahl der zum Import in die Warteschlange gestellten Codes und eine Liste aller vorhandenen Codes an, die übersprungen wurden.

   ![Couponergebnis importieren](./assets/import-coupons-result.png){width="600" zoomable="yes"}

Um den Fortschritt und die detaillierten Ergebnisse des Imports zu überwachen, klicken Sie auf **[!UICONTROL View progress in Bulk Actions Log]**, oder wechseln Sie zu **[!UICONTROL System]** > _[!UICONTROL Action Log]_>**[!UICONTROL Bulk Actions]**. Jeder Import wird in der Datei **[!UICONTROL Bulk Actions]**&#x200B;als einzelner Eintrag angezeigt und Sie können einen Eintrag auswählen.

## Bericht zu Coupons

Der Bericht _Coupons_ aggregiert Daten aus jedem Coupon, der während eines bestimmten Datumsbereichs verwendet wird. Da Gutscheine aus dem Warenkorb angewendet werden, enthält der Bericht Daten aus allen eingelösten Gutscheinen, unabhängig vom [Bestellstatus](../stores-purchase/order-status.md). Daher kann der Bericht sowohl die projizierten als auch die tatsächlichen Gesamtwerte enthalten. Der Bericht kann nach einer bestimmten Store-Ansicht, einem bestimmten Zeitraum, einem Bestellstatus und einer Warenkorb-Preisregel gefiltert werden.

Im folgenden Beispiel wurde der Couponcode „H20“ von zwei Kunden verwendet. Eine der Bestellungen wird fakturiert, die andere ist jedoch noch _ausstehend_. Die Spalten Projizierte Umsatzzwischensumme, Verkaufsrabatt und Verkaufssumme zeigen die aggregierten Beträge aus beiden Aufträgen an, aber nur der tatsächlich fakturierte Auftrag wird in den Spalten Zwischensumme, Rabatt und Gesamtsumme angezeigt. Jede Zeile im Bericht stellt eine einzelne Gutscheinaktion dar.

![Bericht zu Coupons](./assets/reports-coupons.png){width="600" zoomable="yes"}

### Bericht ausführen

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Reports]** > _[!UICONTROL Sales]_>**[!UICONTROL Coupons]**.

1. Wenn Sie mehrere Store-Ansichten haben, legen Sie **[!DNL Store View]** in der oberen linken Ecke fest, um den Umfang des Berichts festzulegen.

1. Um die [Verkaufsstatistiken](../getting-started/sales-reports.md#refresh-statistics) für den Tag zu aktualisieren, klicken Sie oben im Arbeitsbereich auf die Nachricht _Zuletzt aktualisiert_.

   Aktivieren Sie anschließend das Kontrollkästchen **[!UICONTROL Coupons]** und klicken Sie auf **[!UICONTROL Refresh]**.

   ![Bericht zu Coupons - Statistiken aktualisieren](./assets/reports-coupons-refresh-statistics.png){width="600" zoomable="yes"}

1. Gehen Sie wie folgt vor, um die Daten zu filtern:

   ![Couponbericht - Filter](./assets/reports-coupons-filters.png){width="600" zoomable="yes"}

   - Legen Sie **[!UICONTROL Date Used]** auf einen der folgenden Werte fest:

     - `Order Created`
     - `Order Updated`

     Der Bericht _Bestellung aktualisiert_ wird in Echtzeit erstellt und erfordert keine Aktualisierung.

   - Um den vom Bericht abgedeckten Zeitraum zu definieren, setzen Sie **[!UICONTROL Period]** auf einen der folgenden Werte:

     - `Day`
     - `Month`
     - `Year`

   - Um den Datumsbereich des Berichts zu definieren, geben Sie die Daten **Von** und **Bis** im M/D/YY-Format ein.

   - Um einen Bericht für einen bestimmten [Bestellstatus](../stores-purchase/order-status.md) zu drucken, legen Sie **[!UICONTROL Order Status]** auf `Specified` fest und wählen Sie den Bestellstatus aus der Liste aus.

   - Um Zeilen ohne Daten aus dem Bericht wegzulassen, setzen Sie **[!UICONTROL Empty Rows]** auf `No`.

   - Um die im Bericht enthaltenen Couponaktivitäten zu definieren, führen Sie einen der folgenden Schritte aus:

     - Um alle Couponaktivitäten aus allen Preisregeln einzubeziehen, setzen Sie **[!UICONTROL Cart Price Rule]** auf `Any`.
     - Um nur Aktivitäten einzubeziehen, die sich auf eine bestimmte Preisregel beziehen, setzen Sie **[!UICONTROL Cart Price Rule]** auf `Specified` und wählen Sie die Warenkorb-Preisregel in der Liste aus.

1. Wenn der Bericht ausgeführt werden soll, klicken Sie auf **[!UICONTROL Show Report]**.

   Der Bericht wird unten auf der Seite angezeigt.

### Filteroptionen

| Feld | Beschreibung |
|--- |--- |
| [!UICONTROL Date Used] | Gibt das Datumsfeld an, das als Grundlage für den Bericht verwendet wird. Optionen:<br/>**[!UICONTROL Order Created]**: Generiert den Bericht basierend auf dem Datum, an dem die Bestellung vom Kunden aufgegeben wurde. Um sicherzustellen, dass die aktuellen Daten enthalten sind, klicken Sie auf den Link in der Nachricht, um die Statistiken zu aktualisieren.<br/>**[!UICONTROL Order Updated]**: Erzeugt den Bericht basierend auf dem Datum der letzten Aktualisierung der Bestellungen. Dieser Bericht verwendet Echtzeitdaten und erfordert keine Aktualisierung von Statistiken. |
| [!UICONTROL Period] | Bestimmt den Typ des Datumsbereichs, der für den Bericht verwendet wird. Optionen: `Day` / `Month` / `Year` |
| [!UICONTROL From] | Gibt das erste Datum im Bereich der Bestelldaten an, die im Bericht enthalten sind. |
| [!UICONTROL To] | Gibt das letzte Datum im Bereich der Bestelldaten an, die im Bericht enthalten sind. |
| [!UICONTROL Order Status] | Filtert den Bericht nach Bestellstatus. Der Bericht kann für alle Bestellungen generiert oder auf einen bestimmten Bestellstatus beschränkt werden. Optionen: <br/>**[!UICONTROL Any]**: Umfasst alle Bestellungen unabhängig vom Status.<br/>**[!UICONTROL Specified]**: Umfasst nur Bestellungen mit dem angegebenen Status. Stornierte Bestellungen sind nicht im Bericht enthalten. |
| [!UICONTROL Empty Rows] | Bestimmt, ob der Bericht Zeilen mit leeren Daten enthält, die möglicherweise abgerufen werden. Optionen: `Yes` / `No` |
| [!UICONTROL Cart Price Rules] | Legt fest, welche Gutscheinaktionen in den Bericht aufgenommen werden. Optionen:<br/>**[!UICONTROL Any]**: Enthält Bestellinformationen für jede Coupon-Promotion, die während des angegebenen Datumsbereichs verwendet wurde.<br/>**[!UICONTROL Specified]**: Enthält nur Bestellinformationen für die ausgewählte Coupon-Promotion während des angegebenen Datumsbereichs. |

{style="table-layout:auto"}

### Berichtsspalten

| Spalte | Beschreibung |
|--- |--- |
| [!UICONTROL Interval] | Gibt den Datumsbereich der Couponnutzung an, die in den Bericht aufgenommen werden soll. Das Intervall kann ein bestimmter Tag, Monat, Jahr oder Datumsbereich sein. Das Intervalldatum wird entsprechend dem in der Einstellung **[!UICONTROL Period]** festgelegten Wert wie in den folgenden Beispielen formatiert:<br/>`Day`: 6/21/19<br/>`Month`: 6/2019<br/>`Year`: 2019 |
| [!UICONTROL Coupon Code] | Der Rabattcode, den Kunden in den Warenkorb eingeben, um den Rabatt zu erhalten. |
| [!UICONTROL Price Rule] | Der Name der Preisregel, die mit dem Coupon verknüpft ist. |
| [!UICONTROL Uses] | Die Häufigkeit, mit der der Coupon im für den Bericht angegebenen Datumsbereich verwendet wurde. |
| [!UICONTROL Sales Subtotal] | Die voraussichtliche Zwischensumme aller Bestellungen, die mit dem Coupon aufgegeben wurden. <br/>Die Zwischensumme für Verkäufe stellt die aggregierte Zwischensumme aller qualifizierten Aufträge dar und umfasst `Pending` Aufträge, die noch nicht fakturiert wurden. |
| [!UICONTROL Sales Discount] | Der voraussichtliche Rabattbetrag aus allen Bestellungen, die mit dem Coupon aufgegeben wurden. <br/>Der Rabatt stellt den aggregierten Rabattbetrag aus allen qualifizierten Aufträgen dar und umfasst `Pending` Aufträge, die noch nicht fakturiert wurden. |
| [!UICONTROL Sales Total] | Die prognostizierte Gesamtsumme aller Bestellungen, die mit dem Coupon aufgegeben wurden. Die Verkaufssumme beinhaltet alle Versand- und Bearbeitungsgebühren abzüglich des Rabattbetrags. <br/>Die Verkaufssumme stellt den aggregierten Gesamtbetrag aller qualifizierten Aufträge dar und umfasst `Pending` Aufträge, die noch nicht fakturiert wurden. Der Wert beinhaltet die Zwischensumme plus Versand und Bearbeitung, abzüglich des Rabatts, plus Steuer. <br/> Berechnet von: `((Subtotal + Shipping & Handling) - Discount) + Tax` |
| [!UICONTROL Subtotal] | Die aggregierte Zwischensumme aller fakturierten Aufträge, die den Coupon verwendet haben. |
| [!UICONTROL Discount] | Der aggregierte Rabatt aller fakturierten Aufträge, die den Coupon verwendet haben. |
| [!UICONTROL Total] | Die aggregierte Bestellsumme aus allen fakturierten Aufträgen, die den Coupon verwendet haben. |

{style="table-layout:auto"}
