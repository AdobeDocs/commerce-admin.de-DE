---
title: Anwendungsfälle und Workflows für Angebotsvorlagen
description: Erstellen Sie eine Angebotsvorlage aus einem vorhandenen Angebot, um die Angebotsaushandlung für wiederkehrende Bestellungen zu optimieren.
feature: B2B, Quotes
exl-id: 7d1e7a3d-6c50-416a-b490-0a083e1c06b4
TQID: 'https://experienceleague.adobe.com/-eAzkqLT6fhPLp-JeQH3-oap4AuIZ8MXcQx5EPb78uU'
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
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '1241'
ht-degree: 0%
---
# Anwendungsfall und Workflows für Angebotsvorlagen

Mit der Funktion „Angebotsvorlage“ können Käufer und Verkäufer den Angebotsprozess optimieren, indem sie wiederverwendbare und anpassbare Angebotsvorlagen erstellen.

- **Anpassbare Angebote**: Käufer können verknüpfte Angebote aus einer vorab genehmigten Vorlage generieren, sodass sie innerhalb bestimmter Parameter wie Positionsmengen und -auswahlen angepasst werden können.
- **Bestellschwellen**: Verkäufer können Mindest- und Höchstauftragsverpflichtungen festlegen, um sicherzustellen, dass Käufer die vereinbarten Kaufmengen einhalten. Nachdem der Käufer die Angebotsvorlage akzeptiert hat, erhöht sich die Anzahl des Bestellschwellenwerts jedes Mal, wenn ein verknüpftes Angebot generiert wird. Wenn das verknüpfte Angebot geschlossen wird, ohne in eine Bestellung umgewandelt zu werden, wird die Bestellung von der Schwellenwertanzahl abgezogen. Wenn der maximale Bestellschwellenwert erreicht ist, läuft die Angebotsvorlage ab.
- **Ablaufdaten**: Vorlagen können Gültigkeitszeiträume (*[!UICONTROL Valid Until]*) haben, sodass die Bedingungen nur innerhalb eines bestimmten Zeitraums anwendbar sind. Bei Ablauf wird die Vorlage geschlossen und alle zugehörigen verknüpften Anführungszeichen werden geschlossen.
- **Rabatte und Preise**- Verkäufer können dieselben Rabattfunktionen für Zeileneinträge, Angebotsebenen und Versandkosten verwenden, die auch für Angebote verfügbar sind, um Rabatte für wiederkehrende Bestellungen festzulegen und so den Verhandlungsprozess zu vereinfachen.
- **Tracking und Reporting**: Das System verfolgt die Anzahl der verknüpften Angebote, die aus der Vorlage generiert und erfolgreich abgeschlossen wurden, um Einblicke in die Erfüllung der vereinbarten Bestellquoten zu erhalten.
- **Dokumentverknüpfungen referenzieren**: Sowohl Käufer als auch Verkäufer können externe Dokumentverknüpfungen (wie DocuSign, Adobe Sign oder andere Online-Services) zur Angebotsvorlage hinzufügen, bearbeiten und verwalten. Dies ermöglicht einen einfachen Zugriff auf zugehörige Verträge und Vereinbarungen während des Angebotsvorlagenprozesses.

## Anwendungsfall

Ein Unternehmenskäufer kann mithilfe einer Angebotsvorlage einen bestimmten Satz von Produkten über einen bestimmten Zeitraum bestellen. Der Käufer konfiguriert die folgenden Angebotsvorlagenoptionen, um den Angebotsprozess effizienter und konsistenter zu gestalten und mit strategischen Kaufvereinbarungen abzustimmen.

- Auftrags-Schwellenwert zur Angabe der Mindest- und Höchstanzahl der Aufträge, die für ausgehandelte Preise infrage kommen. Dies kann verwendet werden, um in Vertragsvereinbarungen angegebene Auftragskontingente anzuwenden und zu verfolgen.

- Mengenschwellen (Mindest-/Höchstmengen) Die Vorlage legt eine Mengenschwelle fest, um die Mindest- und Höchstmenge festzulegen, die für jede Bestellung gekauft werden kann, um sicherzustellen, dass der Verkäufer die Lagerbestände effektiv verwalten kann, während der Käufer die Flexibilität hat, die Mengen nach Bedarf anzupassen.

- Referenzdokument-Links zur Pflege von Verbindungen zu externen Verträgen und Vereinbarungen, die den Zugriff auf zugehörige Dokumentationen während des Angebotsprozesses erleichtern.

## Angebotsvorlagen-Workflow

Angebotsvorlagen können vom Käufer oder Verkäufer initiiert werden.

**Schritt 1: Erstellung einer Angebotsvorlage (neu)**

- **Käufer erstellt die Angebotsvorlage**

  Bei der Überprüfung eines bestehenden Angebots entscheidet der Käufer, dass das Unternehmen im Laufe des nächsten Jahres mehrere Bestellungen einreichen muss und zusätzliche Rabatte auf der Grundlage des Wiederholungsgeschäfts anfordern möchte. Sie erstellen eine Angebotsvorlage mithilfe der Aktion *[!UICONTROL Create quote template]* für das Angebot. Der Käufer kann mithilfe des Steuerelements *[!UICONTROL Add]* im Abschnitt „Referenzdokumente“ Referenzdokument-Links zu externen Verträgen oder Vereinbarungen hinzufügen. Anschließend leiten sie die Verhandlung ein, indem sie die Angebotsvorlage zur Überprüfung an den Verkäufer senden.

  Käufer können auch eine Angebotsvorlage anfordern, indem sie Produkte, die sie regelmäßig kaufen möchten, zum Warenkorb hinzufügen. Fordern Sie dann ein Angebot an und geben Sie in den Kommentaren an, wie oft sie den Kauf wiederholen möchten.

- **Vertriebsmitarbeiter** - Ein Vertriebsmitarbeiter kann eine Angebotsvorlage vom Administrator im Namen eines bestimmten Einkäufers des Unternehmens erstellen. Der Vertriebsmitarbeiter kann die Angebotsvorlage im Administrator aus einem vorhandenen Angebot oder aus dem Raster [!UICONTROL Quote Templates] erstellen und als `draft` speichern oder an den Käufer senden, um die Verhandlung zu starten. Im Entwurfsstatus ist das Angebot nur für den Verkäufer sichtbar. Nach dem Versand des Angebots lautet der Status `Submitted`. Sie kann vom Verkäufer erst geändert werden, wenn der Käufer sie zurücksendet.

  ![Verkäufer, der ein Käuferangebot über das Angebotsraster in der Admin initiiert](./assets/quote-template-create-from-grid.png){width="700" zoomable="yes"}

  Wenn der Verkäufer die Angebotsvorlage erstellt, beträgt das Ablaufdatum (*[!UICONTROL Valid until]* Datumsfeld) standardmäßig 180 Tage. Wenn der Käufer die Vorlage erstellt hat, ist das Ablaufdatum leer. Der Käufer muss das Ablaufdatum festlegen, bevor er die Vorlage zur Überprüfung an den Verkäufer zurücksendet.

**Schritt 2: Angebotsüberprüfung und -verhandlung (Überprüfung)**

Das Überprüfen oder Verhandeln einer Angebotsvorlage kann das Ändern von Mengen, das Entfernen von Artikeln, das Hinzufügen von Positionskommentaren, das Anwenden von Positionsrabatten oder Angebotsrabatten (Verkäufer), das Hinzufügen einer Lieferadresse (Käufer) und das Verwalten von Referenzdokumentverknüpfungen umfassen.

- **Verkäufer zeigt Anfrage an und sendet Antwort** - Im Administrator zeigt der Verkäufer die Angebotsvorlage aus dem Raster *[!UICONTROL Quote Templates]** an oder öffnet sie über den Link in der E-Mail-Benachrichtigung. In der Storefront ändert sich der Status des Angebots in `Pending`, und der Käufer kann keine Änderungen vornehmen. Nach demselben Prozess für die [Angebotsaushandlung](quote-price-negotiation.md) antwortet der Verkäufer, indem er Preisnachlässe anbietet und Mengen und Artikel nach Bedarf anpasst, gibt einen Kommentar ein und sendet die Angebotsvorlage zurück an den Käufer. Der Verkäufer kann während dieses Vorgangs auch Links zu Referenzdokumenten hinzufügen, bearbeiten oder entfernen. Der Käufer und der Vertriebsmitarbeiter werden per E-Mail benachrichtigt, dass der Verkäufer geantwortet hat.

- **Der Käufer zeigt die Angebotsvorlage vom Verkäufer an und sendet eine Antwort**: Er klickt auf den Link in der E-Mail-Benachrichtigung, um die Angebotsvorlage zu öffnen, oder öffnet sie auf der Seite _Meine Angebotsvorlagen_ im Konto-Dashboard. Der Einkäufer kann dem Verkäufer Notizen auf der Positionsartikel- oder Angebotsebene hinterlassen, Mengen ändern, Artikel entfernen und Referenzdokumentverknüpfungen verwalten.

Der Käufer und der Verkäufer setzen den Verhandlungsprozess fort, bis eine Vereinbarung getroffen wird, oder der Verkäufer lehnt die Angebotsvorlage ab. Wenn der Käufer Änderungen an der Angebotsvorlage vornimmt - Hinzufügen oder Entfernen von Produkten, Ändern der Produktmengen oder Ändern der Links zu Referenzdokumenten -, muss er diese zur Überprüfung an den Verkäufer zurücksenden.

- **Käufer fügt eine Versandadresse hinzu** - Der Käufer muss der Angebotsvorlage eine Versandadresse hinzufügen, wenn sie keine hat. Nachdem der Käufer die Adresse hinzugefügt hat, kann der Verkäufer Versand- und Lieferoptionen bereitstellen. Die angezeigten Versandmethoden hängen von der Storefront-Konfiguration ab.

Wenn der Käufer eine Lieferadresse hinzufügt, muss die Verhandlungsvereinbarung überprüft werden, und der Verkäufer kann den Verhandlungsprozess fortsetzen, bis eine Vereinbarung erzielt wird, oder der Verkäufer lehnt die Angebotsvorlage ab.

**Schritt 3: Käufer akzeptiert Angebotsvorlage**

Der Käufer akzeptiert die ausgehandelten Bedingungen in der Vorlage. Nachdem die Angebotsvorlage akzeptiert wurde, kann der Käufer sie verwenden, um [vorab genehmigte, verknüpfte Angebote](account-dashboard-my-quote-templates.md#generate-a-linked-quote) zu generieren, die ohne weitere Verhandlung zur Übermittlung von Bestellungen verwendet werden können.

Versandoptionen sind beim Checkout gesperrt.

Angebotsvorlagen bleiben aktiv, bis sie ablaufen, storniert oder geschlossen werden oder der Käufer die maximale Bestellschwelle nicht mehr erreicht hat.

### Angebotsvorlage anzeigen

1. Klicken Sie in der Spalte **[!UICONTROL Actions]** für einen Datensatz auf **[!UICONTROL View]**.

1. Um auf die Kundenanfrage zu antworten, befolgen Sie die Anweisungen und beginnen Sie mit demselben [Preisaushandlungs](quote-price-negotiation.md)-Prozess, der zum Aushandeln von Angeboten verwendet wird.

### Angebotsvorlagenaktivität anzeigen

Zeigen Sie die Aktivität Verhandlungs-Zeitleiste, Kommunikation und andere Angebotsvorlagen aus den Aktivitäten [!UICONTROL Comments] und [!UICONTROL History Log] an - zu den Informationen gehören Statusänderungen, Aktualisierungen an Kunden- und Versandinformationen, Artikel- und Preisaktualisierungen und andere wichtige Informationen.

1. Öffnen Sie eine Angebotsvorlage.

1. Sehen Sie sich Kommentare und den Verlauf der Angebotverhandlungen an, indem Sie zu **[!UICONTROL Negotiation]** scrollen und **[!UICONTROL Comments]** und **[!UICONTROL History Log]** auswählen.

   ![Verlauf anzeigen](./assets/quote-view-history.png){width="400" zoomable="yes"}

1. Der Verlauf wird auch auf Zeileneingangsebene verfolgt.

   ![Positionsverlauf anzeigen](./assets/quote-view-line-item-history.png){width="400" zoomable="yes"}

### Angebotsvorlage ablehnen

Nur Angebotsvorlagen mit dem Status `In Review` können abgelehnt werden.

1. Öffnen Sie im Raster *[!UICONTROL Quote Templates]* die Angebotsvorlage, die Sie ablehnen möchten.

1. Klicken Sie in der Angebotsvorlage auf **[!UICONTROL Decline]**.

1. Geben Sie bei Aufforderung den Grund für die Ablehnung des Angebots ein und klicken Sie auf **[!UICONTROL Confirm]**.
