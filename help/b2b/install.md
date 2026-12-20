---
title: Installieren der Erweiterung [!DNL Adobe Commerce B2B]
description: Erfahren Sie, wie Sie das Metapaket [!DNL Adobe Commerce B2B] installieren.
feature: B2B, Install
role: Admin, Developer
exl-id: a6947212-1708-40ae-9e81-874467eba5e1
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
TQID: 'https://experienceleague.adobe.com/3Pm-OhN99lY-zrCWWbGn8O-et4mDpWk-nJJ2axnFzEo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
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
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '1322'
ht-degree: 0%
---
# Installieren der Erweiterung [!DNL Adobe Commerce B2B]

Die Adobe Commerce B2B-Erweiterung `magento/extension-b2b` ist für alle unterstützten Versionen von Adobe Commerce verfügbar. Sie wird nach der Installation von Adobe Commerce installiert.


## Anforderungen

- [Adobe Commerce](https://business.adobe.com/de/products/magento/magento-commerce.html), alle unterstützten Versionen
- PHP 8.1, 8.2 und 8.3 (erfordert B2B 1.5.0)
- [!DNL Composer]

>[!IMPORTANT]
>
>Adobe Commerce B2B ab Version 1.4.2 ist nicht mit PHP 8.3 kompatibel. Wenn Sie die Commerce-Instanz auf Commerce Version 2.4.7+ aktualisieren, stellen Sie sicher, dass die auf der Instanz installierte PHP-Version PHP 8.2 ist, um die Kompatibilität mit B2B 1.4.2+ beizubehalten.

## Unterstützte Plattformen

- Adobe Commerce auf Cloud-Infrastruktur (ECE)
- Adobe Commerce On-Premises (EE)

## Installationsschritte

>[!BEGINSHADEBOX]

**Voraussetzungen**

- Zugriff auf [repo.magento.com](https://repo.magento.com/) zum Herunterladen der Erweiterung. Informationen zum Generieren von Schlüsseln und zum Abrufen der erforderlichen Berechtigungen finden Sie unter [Abrufen Ihrer Authentifizierungsschlüssel](https://experienceleague.adobe.com/de/docs/commerce-operations/installation-guide/prerequisites/authentication-keys).

  Speichern Sie Authentifizierungsschlüssel für die Installation, indem Sie sie global in Ihrem [COMPOSER_HOME](https://getcomposer.org/doc/03-cli.md#composer-home)-Verzeichnis definieren. Oder speichern Sie sie in einer Datei [auth.json](https://developer.adobe.com/commerce/contributor/guides/install/clone-repository#authentication-file) im Stammverzeichnis der Adobe Commerce-Anwendung.

- [Unterstützte Version der B2B-Erweiterung](https://experienceleague.adobe.com/de/docs/commerce-operations/release/product-availability)- Ermitteln Sie die neueste Version der B2B-Erweiterung, die von der bereitgestellten Adobe Commerce-Version unterstützt wird.

- In den Versionshinweisen finden Sie die neuesten Informationen zur Versionskompatibilität, zu Updates oder Änderungen, die sich auf Installations- oder Upgrade-Anforderungen auswirken können.

  - [B2B-Versionshinweise](release-notes.md)
  - [Versionshinweise zu Adobe Commerce](https://experienceleague.adobe.com/de/docs/commerce-operations/release/versions)

>[!ENDSHADEBOX]

Installieren Sie die B2B-Erweiterung (`magento/extension-b2b`) mithilfe von Composer. Die -Erweiterung ist ein Composer-Metapaket, das die Auflistung von -Modulen enthält, die die B2B-Funktionen für eine Adobe Commerce-Instanz aktivieren. Eine Liste der enthaltenen Module finden Sie unter [B2B-Pakete](packages.md).

>[!BEGINTABS]

>[!TAB Cloud-Infrastruktur]

>[!TIP]
>
>Bei der Installation von Adobe Commerce B2B auf einer Cloud-Infrastruktur empfiehlt Adobe, Ihre Adobe Commerce-Anwendung in einer Integrations- oder Staging-Umgebung bereitzustellen, bevor Sie beginnen.

Adobe empfiehlt, in einer Entwicklungsverzweigung zu arbeiten, wenn Sie Ihrem Projekt die B2B-Erweiterung hinzufügen. Wenn Sie keine Verzweigung haben, lesen Sie [Erstellen einer Verzweigung für die Entwicklung](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/cli-branches). Bei der Installation der B2B-Erweiterung wird der Name der Erweiterung `Magento_B2b` automatisch in die Datei `app/etc/config.php` eingefügt. Es ist nicht erforderlich, die Datei direkt zu bearbeiten.

**Installation der B2B-Erweiterung**:

1. Wechseln Sie auf Ihrer lokalen Workstation in Ihr Projektverzeichnis.

1. Erstellen oder Auschecken einer Entwicklungsverzweigung.

1. Fügen Sie die B2B-Erweiterung zum Abschnitt `require` der Datei `composer.json` hinzu.

   ```bash
   composer require magento/extension-b2b --no-update
   ```

1. Aktualisieren Sie die Projektabhängigkeiten.

   ```bash
   composer update
   ```

1. Code-Änderungen hinzufügen, übertragen und per Push übertragen.

   ```bash
   git add -A
   ```

   ```bash
   git commit -m "Install the B2B extension."
   ```

   ```bash
   git push origin <branch-name>
   ```

   >[!NOTE]
   >
   >Durch das Pushen von Aktualisierungen an die Cloud-Umgebung wird der Commerce-Cloud-Bereitstellungsprozess gestartet, um die Änderungen anzuwenden. Überprüfen Sie den Bereitstellungsstatus im [Bereitstellungsprotokoll](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/deploy/process). Wenn Bereitstellungsfehler auftreten, finden Sie weitere Informationen unter [Nach Komponentenfehler wiederherstellen](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/deploy/recover-failed-deployment).

1. Nachdem der Build und die Bereitstellung abgeschlossen sind, verwenden Sie SSH, um sich bei der Remote-Umgebung anzumelden und sicherzustellen, dass die B2B-Erweiterung installiert und aktiviert ist.

   ```bash
   bin/magento module:status Magento_B2b
   ```

   Der Name einer Erweiterung hat folgendes Format: `<VendorName>_<ComponentName>`.

   Beispielantwort:

   ```
   Magento_B2b : Module is enabled
   ```

>[!TAB On-Premise]

1. Aktualisieren Sie im Stammverzeichnis der Adobe Commerce-Anwendung die Datei `composer.json`, um die Abhängigkeiten für die B2B-Erweiterung hinzuzufügen:

   ```bash
   composer require magento/extension-b2b:<version>
   ```

   Wenn ein Fehler auftritt, zum Beispiel:

   ```
   [InvalidArgumentException] Could not find a matching version of package magento/extension-b2b.
   ```

   Überprüfen Sie die Schreibweise des Pakets, Ihre Versionsbeschränkung und, ob das Paket verfügbar ist und Ihren Mindestanforderungen an die Stabilität (stabil) entspricht.

1. Geben Sie bei Aufforderung Ihre [Authentifizierungsschlüssel](https://experienceleague.adobe.com/de/docs/commerce-operations/installation-guide/prerequisites/authentication-keys) ein.

   Ihr _öffentlicher Schlüssel_ ist Ihr Benutzername; Ihr _privater Schlüssel_ ist Ihr Kennwort. Wenn Sie Ihre öffentlichen und privaten Schlüssel in `auth.json` gespeichert haben, werden Sie nicht zur Authentifizierung aufgefordert.

1. Führen Sie die folgenden Befehle aus, nachdem Composer die Aktualisierung der Module abgeschlossen hat:

   ```bash
   bin/magento setup:upgrade
   ```

   ```bash
   bin/magento setup:di:compile
   ```

   ```bash
   bin/magento setup:static-content:deploy -f
   ```

   ```bash
   bin/magento cache:clean
   ```

   >[!NOTE]
   >
   >Im Produktionsmodus erhalten Sie möglicherweise eine Nachricht an `Please rerun Magento compile command`. Geben Sie die Befehle ein, um die Installation abzuschließen. Adobe Commerce fordert Sie nicht auf, den Kompilierungsbefehl im Entwicklermodus auszuführen.

>[!ENDTABS]

Konfigurieren und starten Sie nach Abschluss der Installation Message Consumer.

## Nachrichtenkonsumenten

Die Adobe Commerce B2B-Erweiterung verwendet MySQL für die Verwaltung von Nachrichtenwarteschlangen. In der folgenden Tabelle sind die Nachrichtenkonsumenten aufgeführt, die B2B-Funktionen unterstützen. Starten Sie nach der Installation der Erweiterung die Nachricht Consumer für die B2B-Funktionen, die für Ihre Commerce-Storefront erforderlich sind.

| Verbraucher | Beschreibung |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `sharedCatalogUpdatePrice` | Aktualisiert den Preis für jedes Produkt in einem freigegebenen Katalog. Erforderlich, wenn die Option [**[!UICONTROL Shared Catalogs]**](catalog-shared.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `sharedCatalogUpdateCategoryPermissions` | Aktualisiert Kategorien, die einer freigegebenen Katalogkategorie zugewiesen sind. Erforderlich, wenn die Option [**[!UICONTROL Shared Catalogs]**](catalog-shared.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `negotiableQuotePriceUpdate` | Aktualisiert Preise für verhandelbare Angebote. Erforderlich, wenn die Option [**[!UICONTROL Quotes]**](quotes.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `purchaseorder.toorder` | Wandelt eine Bestellung in eine Bestellung um. Erforderlich, wenn die Option [**[!UICONTROL Purchase Orders]**](purchase-order-flow.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `purchaseorder.transactional.email` | Senden Sie E-Mails zu Bestellungen. Erforderlich, wenn die Option [**[!UICONTROL Purchase Orders]**](purchase-order-flow.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `purchaseorder.validation` | Validiert eine Bestellung anhand der relevanten [Validierungsregeln](account-dashboard-approval-rules.md). Erforderlich, wenn die Option [**[!UICONTROL Purchase Orders]**](purchase-order-flow.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `quoteItemCleaner` | Löscht ungültige oder inaktive Preisangebote, wenn ein Produkt aus dem Katalog gelöscht oder aus dem Warenkorb entfernt wird. Erforderlich, wenn die Option [**[!UICONTROL Quotes]**](quotes.md) in den Konfigurationseinstellungen des Admin-Systems aktiviert ist. |
| `inventoryQtyCounter` | Korrigiert asynchron den Aktienindex, nachdem eine Bestellung aufgegeben oder ein Produkt entfernt wurde. Erforderlich, wenn die Option [**[!UICONTROL Use deferred stock update]**](../configuration-reference/catalog/inventory.md#product-stock-options) für Inventory management in den Admin-Konfigurationseinstellungen aktiviert ist. Siehe [Best Practices für die Leistung](https://experienceleague.adobe.com/de/docs/commerce-operations/performance-best-practices/configuration#deferred-stock-update). |
| `async.operations.all` | Erstellt Nachrichten für jede einzelne Aufgabe eines [Massenvorgangs](https://developer.adobe.com/commerce/php/development/components/message-queues/bulk-operations), z. B. zum Importieren oder Exportieren von Artikeln, Ändern von Preisen in großem Maßstab und Zuweisen von Produkten zu einem Lager. Erforderlich, wenn die Option [**Massenvorgänge von Administratoren**](../configuration-reference/catalog/inventory.md#admin-bulk-operations) für [!DNL Inventory Management] in den Konfigurationseinstellungen des Admin-Systems auf **Asynchron ausführen** festgelegt ist. |

{style="table-layout:auto"}

>[!NOTE]
>
>Eine Liste aller Adobe Commerce-Nachrichtenkonsumenten finden Sie unter [Nachrichtenwarteschlangen-Konsumenten](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/message-queues/consumers) im _Konfigurationshandbuch_.

### Konfigurieren von Nachrichtenkonsumenten

Vermeiden Sie mögliche Verarbeitungsprobleme oder -verzögerungen, indem Sie die folgenden Parameter hinzufügen, wenn Sie [die Nachrichten-Consumer](#start-message-consumers) für B2B-Funktionen starten.

- `--max-messages <value>`- Gibt die maximale Anzahl von Nachrichten an, die jeder Verbraucher vor dem Beenden verarbeiten muss (Standard = 10000). Obwohl Adobe dies nicht empfiehlt, können Sie 0 verwenden, um zu verhindern, dass der Verbraucher beendet. Die Best Practice für eine PHP-Anwendung besteht darin, langwierige Prozesse neu zu starten, um mögliche Speicherlecks zu vermeiden.

- `--batch-size <value>`- Ermöglicht es Ihnen, die von den Verbrauchern verbrauchten Systemressourcen (CPU, Speicher) zu begrenzen. Die Verwendung kleinerer Batches reduziert die Ressourcennutzung und führt daher zu einer langsameren Verarbeitung.  Wenn angegeben, werden Nachrichten in einer Warteschlange in Batches von jeweils `<value>` verbraucht. Diese Option gilt nur für den Batch-Verbraucher. Wenn `--batch-size` nicht definiert ist, erhält der Batch-Benutzer alle verfügbaren Nachrichten in einer Warteschlange.

Weitere Informationen zu zusätzlichen Konfigurationsoptionen finden Sie unter [Specific-configuration](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/message-queues/manage-message-queues#specific-configuration).

### Nachrichtenkonsumenten starten

Um asynchrone Vorgänge für B2B-Funktionen zu aktivieren, müssen Sie mehrere Nachrichten-Consumer starten.

1. Auflisten der verfügbaren Nachrichtenbenutzer:

   ```bash
   bin/magento queue:consumers:list
   ```

   Der Befehl gibt verfügbare Nachrichtenverbraucher zurück, einschließlich aller [B2B-Nachrichtenverbraucher](#message-consumers).

1. Jeden Verbraucher separat starten:

   ```bash
   bin/magento queue:consumers:start [--max-messages=<value>] [--batch-size=<value>] <consumer_name>
   ```

   Beispiel:

   ```bash
   bin/magento queue:consumers:start quoteItemCleaner
   ```

>[!TIP]
>
>Um sie im Hintergrund auszuführen, hängen Sie `&` an den Befehl an, kehren Sie zu einer Eingabeaufforderung zurück und führen Sie die Befehle weiter aus. Beispiel: `bin/magento queue:consumers:start sharedCatalogUpdatePrice &`.

Weitere Informationen finden Sie unter [Verwalten von Nachrichtenwarteschlangen](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/message-queues/manage-message-queues) im _Konfigurationshandbuch_.

### Hinzufügen von Nachrichtenkonsumenten zu Cron

Sie können den Ausführungsplan für die Nachrichtenkonsumenten `SharedCatalogUpdateCategoryPermissions` und `SharedCatalogUpdatePrice` automatisieren, indem Sie den Zeitplan zur Cron-Konfigurationsdatei [/app/code/Magento/MessageQueue/etc/crontab.xml](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/message-queues/manage-message-queues#process-management) hinzufügen.

```
* * * * * ps ax | grep [s]haredCatalogUpdateCategoryPermissions >>/dev/null 2>&1 || nohup php /var/www/html/magento2/bin/magento queue:consumers:start sharedCatalogUpdateCategoryPermissions &
* * * * * ps ax | grep [s]haredCatalogUpdatePrice >>/dev/null 2>&1 || nohup php /var/www/html/magento2/bin/magento queue:consumers:start sharedCatalogUpdatePrice &
```

Sie können Zeitpläne für Nachrichtenbenutzer auch über die [Store-Konfigurationseinstellungen](../systems/cron.md) im Admin-Bereich konfigurieren.

## Aktivieren von B2B-Funktionen in Admin

Nach der Installation der Adobe Commerce B2B-Erweiterung und dem Start der Nachrichtenkonsumenten müssen Sie auch [B-Funktionen in Admin aktivieren](enable-basic-features.md).

