---
title: Versionshinweise zur KI-Produktsuche
description: Lesen Sie die Versionshinweise zur KI-Produkterkennung für Funktionen zur Katalog- und PDP-Anreicherung, Fehlerbehebungen, Upgrade-Anleitungen, unterstützte Commerce-Versionen und bekannte Probleme.
feature: Release Notes
source-git-commit: 35b6eb0dd9e986bb61c5399873d7e0582f177b67
workflow-type: tm+mt
source-wordcount: '890'
ht-degree: 0%
---
# Versionshinweise zur KI-Produkterkennung

In diesen Versionshinweisen werden Aktualisierungen der Kataloganreicherung und der PDP-Anreicherung beschrieben, einschließlich neuer Funktionen, Fehlerbehebungen, Upgrade-Anforderungen und bekannter Probleme. Jeder Versionseintrag identifiziert die betroffene Erweiterung oder den betroffenen Workflow.

![Neue](../assets/new.svg) neue Funktionen
![Problem behoben](../assets/fix.svg) Fehlerbehebungen und Verbesserungen
![Bekanntes Problem](../assets/bug.svg) Bekannte Probleme

## Version 2.1.4 {#release-2-1-4}

*8. Dezember 2026*

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} [!DNL Adobe Commerce] 2.4.9, 2.4.8 und 2.4.7 in PHP 8.3 bis 8.5.

In Version 2.1.4 wird die Anmeldung mit einer Adobe ID behoben, wenn der Administrator von einem anderen Host oder Port als der Store-Basis-URL bedient wird.

### Fehlerbehebungen und Verbesserungen {#fixes-2-1-4}

![Problem behoben &#x200B;](../assets/fix.svg)**Adobe ID-Anmeldung bei einer benutzerdefinierten Admin-URL**. Sie können sich jetzt mit Ihrer Adobe ID anmelden, wenn die Admin-URL einen anderen Host oder Port verwendet als die Basis-URL des Stores. Zuvor ist die Anmeldung mit dem Fehler `This page must be opened by the catalog-enrichment component.` fehlgeschlagen. Es sind keine Konfigurationsänderungen erforderlich.

>[!IMPORTANT]
>
>Wenn Ihr Design die `app.phtml`-Vorlage der Kataloganreicherungserweiterung überschreibt, aktualisieren Sie Ihr Design, um die Anfrage an `CommerceServicesConfig::getCommerceBaseUrl()` zu übergeben, wie es die Erweiterungsvorlage tut. Ohne diese Änderung kann die Seite zur Kataloganreicherung nach dem Upgrade nicht geladen werden.

## Version 2.1.3 {#release-2-1-3}

*26. November 2026*

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} [!DNL Adobe Commerce] 2.4.9, 2.4.8 und 2.4.7 in PHP 8.3 bis 8.5. [!DNL Adobe Commerce as a Cloud Service]

In Version 2.1.3 wird die Anreicherung von Produktdetailseiten mit der Kataloganreicherung zu einem neuen Admin-Menüelement mit dem Namen **KI-Produkterkennung** kombiniert. Darüber hinaus umfasst die Unterstützung [!DNL Adobe Commerce as a Cloud Service].

### Neue Funktionen {#new-features-2-1-3}

![Neu](../assets/new.svg) **Die Anreicherung der Produktdetailseite ist allgemein verfügbar**.

### Fehlerbehebungen und Verbesserungen {#fixes-2-1-3}

![Problem behoben](../assets/fix.svg) **[!DNL Adobe Brand Visibility]Benennung** - Auf der Seite zur Produktbearbeitung lautet das Kontrollkästchen unter einem angereicherten Attribut jetzt **[!UICONTROL Override Adobe Brand Visibility provided]**.

## Version 2.1.2 {#release-2-1-2}

*22. Oktober 2026*

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} [!DNL Adobe Commerce] 2.4.9, 2.4.8 und 2.4.7 in PHP 8.3 bis 8.5.

Version 2.1.2 macht die Kataloganreicherung zu einer eigenständigen Erweiterung. Sie enthält jetzt alles, was zuvor von der separaten [!DNL Adobe Brand Visibility]-Erweiterung (`magento/llm-optimizer`) bereitgestellt wurde: Anwenden genehmigter Vorschläge auf den Katalog, Zurücksetzen dieser Vorschläge und Schützen der eigenen Bearbeitungen vor Überschreibungen.

### Upgrade von früheren Versionen {#upgrade-from-earlier-versions}

>[!IMPORTANT]
>
>Version 2.1.2 kann nicht zusammen mit der Erweiterung [!DNL Adobe Brand Visibility] installiert werden. Wenn Sie es installiert haben, entfernen Sie es als Teil des Upgrades.

1. Entfernen Sie die Erweiterung [!DNL Adobe Brand Visibility], falls sie installiert ist:

   ```bash
   composer remove magento/llm-optimizer
   ```

   Wenn die Erweiterung durch Kopieren oder Symlinking von `Magento/LlmoCatalog` in `app/code` installiert wurde, löschen Sie dieses Verzeichnis. Deaktivieren Sie nicht nur das Modul . Ein deaktiviertes Modul, das sich noch auf der Festplatte befindet, kann dazu führen, dass `setup:upgrade` die Tabelle löscht, in der die Originalwerte von angereicherten Produkten gespeichert sind.

1. Aktualisieren Sie die Kataloganreicherung und wenden Sie die Änderungen an:

   ```bash
   composer require magento/module-catalog-enrichment:^2.1
   bin/magento setup:upgrade
   bin/magento cache:flush
   ```

   Leeren Sie den Cache nach dem Upgrade. Bei einem Upgrade werden bestehende Zugriffsberechtigungen auf neue Berechtigungsressourcen verschoben, und diese Berechtigungen werden erst wirksam, wenn der Cache gelöscht wird.

### Anforderungen

![Neu](../assets/new.svg) **PHP 8.3 und [!DNL Adobe Commerce] 2.4.7 oder höher**—PHP 8.1 ist das Ende des Lebenszyklus, und PHP 8.2 erreicht am 31. Dezember 2026 das Ende des Lebenszyklus, sodass keines von beiden unterstützt wird. [!DNL Adobe Commerce] 2.4.6 und früher werden nicht unterstützt.

### Neue Funktionen

![Neu](../assets/new.svg) **[!UICONTROL AI Product Discovery]Menü**: Die Seiten zur Kataloganreicherung haben jetzt einen eigenen Abschnitt in der Admin-Seitenleiste. Navigieren Sie zu **[!UICONTROL AI Product Discovery]** > **[!UICONTROL Catalog Enrichment]**. Zuvor war die Seite unter **[!UICONTROL Catalog]**.

![Neu](../assets/new.svg) [!BADGE Beta]{type=Informative tooltip="Noch nicht allgemein verfügbar"} **[!UICONTROL Product Details Page Enrichment (Beta)]** - Eine neue Seite unter **[!UICONTROL AI Product Discovery]**, um Anreicherungsvorschläge für Produktdetailseiten zu überprüfen. Die Anreicherung der Produktdetailseite befindet sich in der Beta-Phase und ist noch nicht allgemein verfügbar.

![Neu](../assets/new.svg) **Genehmigte Vorschläge anwenden und zurücksetzen**—Von dieser Erweiterung werden genehmigte Namens- und Beschreibungsaktualisierungen in den Katalog geschrieben. Commerce zeichnet den ursprünglichen Wert jedes angereicherten Attributs auf, wenn es sich zum ersten Mal ändert. Daher wird bei einem Rollback immer der Wert wiederhergestellt, den Sie vor der Anreicherung hatten, auch nachdem mehrere Vorschläge auf dasselbe Attribut angewendet wurden.

![Neu](../assets/new.svg) **Ihre Änderungen werden beachtet**. Wenn Sie einen angereicherten Namen oder eine Beschreibung im Admin-Produktformular mit **[!UICONTROL Update Attributes]** ändern oder einen Import durchführen, wird Ihr Wert beibehalten und der zugehörige Vorschlag wird als *Veraltet* markiert. Eine Änderung am Standardbereich betrifft nur Store-Ansichten, die den Wert erben.

![Neu](../assets/new.svg) **Schreibgeschützter Katalogzugriff für Vorschläge**—[!DNL Commerce Catalog Agent] kann Produkt-, Kategorie-, Attributsatz- und Produkttypdaten lesen, um Produkte für die Analyse auszuwählen. Der Lesevorgang gibt nur Attribute zurück, die mit **[!UICONTROL Used in Product Listing]** gekennzeichnet sind, sowie die Attribute, die angereichert werden können. Katalogdaten können nicht geändert werden.

### Fehlerbehebungen und Verbesserungen

![Problem behoben](../assets/fix.svg) **Berichte erfolgreich erneut angewendet haben**: Wenn eine Anwendungsanfrage erneut versucht wird, nachdem sie bereits abgeschlossen wurde, meldet der Wiederholungsversuch jetzt die Änderungen als angewendet, anstatt keine Änderungen zu melden. Nichts wird zweimal geschrieben.

![Problem behoben](../assets/fix.svg) **Nur genehmigte Services können den Katalog ändern**—Apply und Rollback akzeptieren nur Anfragen von [!DNL Commerce Catalog Agent]. Zuvor wurde jedes gültige Adobe IMS-Token akzeptiert. Dieselbe Prüfung gilt jetzt auch für SOAP-Anfragen.

![Problem behoben](../assets/fix.svg) **Bessere Fehler**: Ein Adobe IMS-Ausfall gibt jetzt `401` statt `500` zurück, sodass die Anfrage für den Katalog nicht erneut versucht wird und eine nicht erkannte Adobe IMS-Umgebung abgelehnt wird, anstatt als Staging behandelt zu werden.

![Problem behoben](../assets/fix.svg) **Adobe IMS-Umgebung**: Die Kataloganreicherung meldet sich jetzt standardmäßig bei der Adobe IMS-Produktionsumgebung an, einschließlich der Instanzen, die mit einem produktionsfremden [!DNL Commerce Services]-Datenbereich verbunden sind. Zuvor wurden diese Instanzen an die Staging-Umgebung gesendet.

![Problem behoben](../assets/fix.svg) **Anmelden nach der [!DNL Adobe Brand Visibility]-Domain-Änderung**. Die Kataloganreicherungsseite wird jetzt von `abv.adobe.com` geladen, was eine Anmeldungsschleife behebt, nachdem die vorherige Domain mit der Umleitung begonnen hat.

### Bekannte Probleme

![Bekanntes Problem](../assets/bug.svg) **Rollen mit vollem [!UICONTROL Catalog]-Zugriff**—Eine Benutzerrolle, die vor dieser Version gespeichert wurde und der alle **[!UICONTROL Catalog]** Zugriff gewährt haben, behält den Zugriff auf die Ressource **[!UICONTROL Catalog Enrichment Service API]**. Überprüfen Sie diese Rollen in **[!UICONTROL System]** > **[!UICONTROL Permissions]** > **[!UICONTROL User Roles]** und löschen Sie die Ressource, wo sie nicht benötigt wird.

## Version 1.0.2 {#release-1-0-2}

Erste Version der Admin-Seite für die Kataloganreicherung. Erfordert, dass die Erweiterung [!DNL Adobe Brand Visibility] Vorschläge auf den Katalog anwendet.
