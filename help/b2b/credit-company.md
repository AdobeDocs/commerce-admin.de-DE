---
title: Firmenkredite verwalten
description: Erfahren Sie mehr über Firmenkreditlinien, das Festlegen von Parametern und die Verarbeitung von Zahlungen auf Konto.
exl-id: 62ff2a36-053d-4ba0-9969-0f05701afbff
feature: B2B, Companies, Payments
role: Admin
TQID: 'https://experienceleague.adobe.com/JKyFAE5sOsIyOsM-L73i8fMt8nEeoY2-ZcE321jXjSc'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 0%
---
# Firmenkredite verwalten

Firmenkredite ermöglichen B2B-Unternehmen, Käufe gegen eine vorab genehmigte Kreditlinie zu tätigen, anstatt eine sofortige Zahlung zu verlangen. Wenn [Zahlung auf Konto](../b2b/enable-basic-features.md#configure-payment-on-account) aktiviert ist, können Unternehmen bis zu ihrem Kreditlimit einkaufen und ihren Kreditstatus über das Konto-Dashboard einsehen.

![Unternehmenskredit](./assets/company-create-credit-admin.png){width="700" zoomable="yes"}

Firmenkredite bieten Ihnen folgende Möglichkeiten:

* **Kreditbedingungen verlängern**—Erlauben Sie vertrauenswürdigen Geschäftskunden, auf Rechnung mit aufgeschobener Zahlung zu kaufen
* **Kreditlimits festlegen** - Kontrollieren Sie finanzielle Risiken, indem Sie Kreditlimits für jedes Unternehmen festlegen
* **Kreditaktivität verfolgen**- Überwachen Sie alle Kredittransaktionen, Zahlungen und ausstehenden Salden in Echtzeit
* **B2B-Transaktionen optimieren**: Vereinfachen Sie den Einkaufsprozess für Unternehmen mit etablierten Kreditbeziehungen
* **Komplexe Workflows unterstützen**—Integration mit Bestellungen, Angeboten und Genehmigungsprozessen

## Voraussetzungen

Stellen Sie vor der Einrichtung des Firmenkredits Folgendes sicher:

* B2B-Funktionen sind in Ihrer Adobe Commerce-Installation aktiviert
* [Zahlung auf Konto](../b2b/enable-basic-features.md#configure-payment-on-account) ist konfiguriert und aktiviert
* Die Unternehmenskonten sind ordnungsgemäß mit den erforderlichen Geschäftsinformationen eingerichtet.
* Sie verfügen über Administratorrechte zur Verwaltung der Einstellungen für Firmenkredite.
* Währungseinstellungen werden konfiguriert, wenn in mehreren Währungen gearbeitet wird

## Anwendungsszenarien

Firmenkredite sind ideal für:

* **Etablierte B2B-Beziehungen** - Langfristige Geschäftskunden mit nachgewiesener Zahlungsgeschichte
* **Großkunden**: Unternehmen, die umfangreiche, regelmäßige Käufe tätigen, für die verlängerte Zahlungsfristen erforderlich sind
* **Saisonale Unternehmen**: Unternehmen mit zyklischem Cashflow, die flexible Zahlungszeitpläne benötigen
* **Unternehmensbeschaffung**—Organisationen mit zentralisiertem Einkauf, aber verteilter Zahlungsverarbeitung
* **Supply chain-Partner** - Distributoren, Wiederverkäufer und Channel-Partner, die Kreditfazilitäten benötigen

## Grundlegendes zu Einstellungen für Firmenkredite

Für jedes Unternehmensprofil können die folgenden kreditbezogenen Parameter konfiguriert werden:

* **Kreditwährung** - Währung für alle Kredittransaktionen und -salden
* **Kreditlimit**- Höchstbetrag, den das Unternehmen jederzeit schulden kann
* **Überschreiten des Kreditlimits zulassen**— Ob Unternehmen Bestellungen aufgeben können, die das verfügbare Guthaben überschreiten
* **Änderungsgrund**: Feld „Dokumentation“ für die Aufzeichnung von Änderungen der Krediteinstellung

Weitere Informationen zu diesen Einstellungen und zum Konfigurieren des Firmenprofils finden Sie unter [Erstellen eines Firmenkontos](account-company-create.md).

>[!NOTE]
>
>Wenn ein Unternehmen einen offenen Saldo hat, wird dem Filialadministrator bei der Anzeige im Admin oben in den Kundenaufträgen ein Hinweis angezeigt. Dadurch wird sichergestellt, dass der Status der Gutschrift bei der Auftragsverarbeitung bekannt ist.

## Firmenkreditaktivität

Im Abschnitt [!UICONTROL Company Credit] des Firmenprofils wird ein vollständiger Verlauf aller Kredittransaktionen, Saldenänderungen und Zahlungsaktivitäten in einem Rasterformat angezeigt.

![Firmenkreditaktivität](./assets/company-credit-reimbursements-grid.png){width="700" zoomable="yes"}

Das Raster zeigt die folgenden Informationen für jede Transaktion an:

| Spalte | Beschreibung |
|--- |--- |
| [!UICONTROL Date] | Das Datum der Transaktion. Um Datum und Uhrzeit anzuzeigen, bewegen Sie den Mauszeiger über das Datum. |
| [!UICONTROL Operation] | Der Aktivitätstyp, der mit der Transaktion verbunden ist. Werte: <br/>**[!UICONTROL Allocated]**- Dem Unternehmen zugewiesene Gutschrift.<br/>**[!UICONTROL Updated]** - Eine Änderung wurde auf eines der folgenden Felder angewendet: [!UICONTROL Credit limit] / [!UICONTROL Credit currency] / [!UICONTROL Allow to exceed credit limit] <br/>**[!UICONTROL Purchased]**- Eine Bestellung wurde aufgegeben.<br/>**[!UICONTROL Reimbursed]** - Der ausstehende Betrag wurde zurückgezahlt. <br/>**[!UICONTROL Refunded]**- Eine Gutschrift wurde zurückerstattet.<br/>**[!UICONTROL Reverted]** - Die Bestellung wurde storniert und der Betrag wurde auf das Guthaben zurückgeführt. |
| [!UICONTROL Amount] | Der Betrag der Transaktion, der den folgenden Transaktionstypen zugeordnet ist: `Purchased` / `Reimbursed` / `Refunded` / `Reverted` <br/>Bei Kaufbeträgen wird der Betrag in der Anzeigewährung des Geschäfts und im Format der Einstellung der Kreditwährung angezeigt, gefolgt vom aktuellen Umrechnungskurs (falls zutreffend). Beispiel: <br/>20.000,00 EUR ($22.400,00) <br/>USD/0,8928 EUR |
| [!UICONTROL Outstanding Balance] | Der erstattete Betrag abzüglich des fälligen Gesamtbetrags aller Bestellungen, die mit der Zahlungsmethode „Auf Konto“ aufgegeben wurden. Der Betrag kann als positiver oder negativer Wert erscheinen. <br/>**[!UICONTROL Positive value]**- Eine Vorauszahlung wird als positiver Wert dargestellt.<br/>**[!UICONTROL Negative value]** - Ein fälliger Betrag wird als negativer Wert dargestellt. |
| [!UICONTROL Available Credit] | Die Summe aus _[!UICONTROL Credit Limit]_&#x200B;und&#x200B;_[!UICONTROL Outstanding Balance]_. Wenn das Unternehmen das Kreditlimit überschritten hat, erscheint der Betrag als negativer Wert. |
| [!UICONTROL Credit Limit] | Der dem Unternehmen gewährte Kreditbetrag. |
| [!UICONTROL Updated By] | Der Name der Person, die den Vorgang initiiert hat. |
| [!UICONTROL Custom Reference Number] | Die benutzerdefinierte Referenznummer, die mit der Transaktion verknüpft ist. |
| [!UICONTROL Comment] | Eine Kompilierung der Werte aus dem Feld `Reason for Change`, abhängig vom Vorgangstyp. <br/>**[!UICONTROL Purchased]**- Enthält Kommentare zum Kauf sowie die Bestellnummer und den Link zur Bestellung.<br/>**[!UICONTROL Reimbursed]** - Enthält Kommentare aus der zurückgezahlten Transaktion. |
| [!UICONTROL Action] | Nur für `Reimbursed` Vorgänge. **[!UICONTROL Edit]** - Ermöglicht die Aktualisierung des Erstattungsbetrags. |

{style="table-layout:auto"}

## Aktualisieren der Kreditdaten

Wenn Kunden Zahlungen vornehmen, aktualisieren Administratoren die Kreditdaten im Administrator.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **Kunden > Firmen**.

1. Suchen Sie die Firma im Raster und öffnen Sie sie im Modus _Bearbeiten_.

1. Erweitern Sie den Abschnitt **Firmenkredite**.

1. Geben Sie für **Kreditlimit** den neuen Wert ein.

1. Ändern Sie die anderen Werte nach Bedarf.

1. Klicken Sie nach Abschluss der Aktualisierungen auf **[!UICONTROL Save]**.

## Zahlungen empfangen

Ein erstatteter Saldo ist eine Offline-Zahlung, die von einem Unternehmen auf den Saldo seines Kontos geleistet wird. Der Store-Administrator gibt den Betrag manuell im Firmenprofil ein, indem er die Schaltfläche _Rückerstattungsbetrag_ verwendet. Wenn der Betrag übermittelt wird, berechnet das System den ausstehenden Saldo und die verfügbare Unternehmensgutschrift neu und erfasst die Aktion in der Kredithistorie des Unternehmens. Der erstattete Betrag wird in der Kreditwährung angegeben, wie in der Konfiguration angegeben.

### Zahlung auf ein Firmenkonto anwenden

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Customers]** > **[!UICONTROL Companies]**.

1. Suchen Sie den Firmendatensatz in der Liste und öffnen Sie ihn im Modus **[!UICONTROL Edit]**.

1. Klicken Sie oben auf der Seite auf **Restbetrag zurückerstatten**.

1. Fügen Sie im Dialogfeld die Zahlungsinformationen hinzu:

   ![Restbetrag rückerstattet](./assets/company-reimburse-balance.png){width="500"}

   * Geben Sie den **Betrag** der Zahlung ein.

     Der Betrag kann als positiver oder negativer Wert eingegeben werden.

   * Geben Sie gegebenenfalls die **benutzerdefinierte Referenznummer** als Referenz ein.

     Pro Kostenerstattung kann nur eine individuelle Referenznummer eingegeben werden. Um die Zahlung auf mehrere Bestellungen anzuwenden, erstellen Sie für jede Bestellung eine separate Kostenerstattung.

   * Geben Sie bei Bedarf einen **Kommentar** ein, um die Kostenerstattung zu beschreiben.

1. Klicken Sie auf **Rückerstattung**.

   Das System aktualisiert die Salden und den Kreditverlauf automatisch, um die Rückzahlung widerzuspiegeln.

### Bearbeiten einer Kostenerstattung

1. Öffnen Sie das Unternehmensprofil im Modus **[!UICONTROL Edit]**.

1. Erweitern Sie ![Erweiterungsauswahl](../assets/icon-display-expand.png) den Abschnitt **Firmengutschrift**.

1. Suchen Sie die Rückerstattungstransaktion im Raster und klicken Sie auf **[!UICONTROL Edit]**.

1. Nehmen Sie die erforderlichen Änderungen an der **benutzerdefinierten Referenznummer** und dem **Kommentar** vor.

   Der Erstattungsbetrag kann nicht geändert werden.

1. Klicken Sie auf **[!UICONTROL Save]**.

## Storefront-Kreditinformationen

Firmenadministratoren können ihre Kreditdaten im Konto-Dashboard anzeigen, einschließlich ausstehender Salden, verfügbarer Gutschriften, Kreditlimits und ausstehender Rechnungen. Wenn Aufträge storniert werden, werden die Beträge an den Firmensaldo zurückgegeben und im Feld „Kreditzuordnungshistorie“ angezeigt.

![Unternehmenskredit](./assets/company-credit.png){width="700" zoomable="yes"}

## Firmenkreditdemo

In diesem Demovideo erfahren Sie mehr über die Verwaltung von Firmenkrediten:

>[!VIDEO](https://video.tv.adobe.com/v/3411352?captions=ger&quality=12&learn=on)

## Sicherheitsüberlegungen

Implementieren Sie bei der Verwaltung von Unternehmenskrediten robuste Sicherheitsmaßnahmen, um sensible Finanzdaten zu schützen:

* **Zugriffskontrolle**: Schränkt die Kreditverwaltungsberechtigungen auf autorisiertes Personal ein.
* **Audit-Trails**: Führen Sie umfassende Protokolle über alle Kredittransaktionen und -änderungen
* **Datenschutz**: Verschlüsseln sensibler Finanzinformationen sowohl während der Übertragung als auch im Ruhezustand
* **Genehmigungs-Workflows**: Implementieren von mehrstufigen Genehmigungsprozessen für signifikante Kreditanpassungen
* **Regelmäßige Überprüfungen**: Führen Sie regelmäßige Prüfungen des Benutzerzugriffs und der Kreditbeziehungen durch

## Best Practices

* **Kreditrichtlinien-Management**: Legen Sie bei der Verwaltung von Firmenkrediten klare Richtlinien für die Festlegung von Kreditlimits auf der Grundlage des Zahlungsverlaufs und der Geschäftsbeziehungen des Kunden fest. Überprüfen Sie die ausstehenden Salden und Zahlungsmuster regelmäßig, um das Risiko zu bewerten, und dokumentieren Sie Änderungen der Krediteinstellungen immer mit detaillierten Gründen für Prüfungszwecke.

Verarbeiten Sie Zahlungen umgehend, um genaue Salden zu halten, und stellen Sie sicher, dass die Einstellungen für die Kreditwährung mit den primären Geschäftsvorgängen jedes Unternehmens übereinstimmen.

* **Compliance und Sicherheit** - Beschränken Sie die Berechtigungen für die Kreditverwaltung auf autorisiertes Personal, implementieren Sie Genehmigungs-Workflows für umfangreiche Kreditanpassungen und schützen Sie sensible Finanzinformationen gemäß den Sicherheitsrichtlinien Ihres Unternehmens. Regelmäßige Überprüfungen des Benutzerzugriffs und der Kreditbeziehungen tragen dazu bei, eine angemessene Aufsicht und Compliance aufrechtzuerhalten.

>[!MORELIKETHIS]
>
>* [B2B-Funktionen aktivieren](enable-basic-features.md) * Zahlung auf Konto und andere B2B-Funktionen konfigurieren
>* [Unternehmenskonto erstellen](account-company-create.md) * Unternehmenskonten mit Kreditfunktionen einrichten
>* [Unternehmen verwalten](manage-companies.md) * Übersicht über die Funktionen zur Unternehmensverwaltung
>* [Unternehmensrollen und -berechtigungen](account-company-roles-permissions.md) * Konfigurieren des Benutzerzugriffs für die Kreditverwaltung
>* [Workflow für Bestellungen](purchase-order-flow.md) * Erfahren Sie, wie sich Gutschriften in Bestellungen integrieren lassen
>* [B2B-Konfigurationsreferenz](../configuration-reference/general/b2b-features.md) - Detaillierte Konfigurationseinstellungen für B2B-Funktionen
