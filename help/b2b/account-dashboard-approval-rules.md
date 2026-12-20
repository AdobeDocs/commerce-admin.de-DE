---
title: Genehmigungsregeln für Bestellungen
description: Erfahren Sie mehr über die Genehmigungsregeln für Bestellungen und wie Unternehmensadministratoren sie in der Storefront definieren können.
exl-id: e8d8bbc9-41cf-4024-85cc-92f0b0ce32d6
feature: B2B, Companies, Configuration
role: Admin
TQID: 'https://experienceleague.adobe.com/Mep8kjARPn7loGZozPrDurwWZ2312PNXOqqJNxEEpuE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 25248751a94355dc814e4e554641f8157fcaa6b4
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---
# Genehmigungsregeln für Bestellungen

Die meisten Unternehmen benötigen eine Bestellgenehmigung für Bestellungen. Durch das Hinzufügen von Genehmigungsregeln für ihr Unternehmenskonto können sie steuern, wer Bestellungen erstellen kann und wie viel sie ausgeben können. Beispiel:

* Alle Bestellungen mit einem Wert unter X werden automatisch genehmigt.
* Bestellungen über dem Wert X, aber unter Q müssen von Y genehmigt werden.
* Alle POS über X-Werte müssen von Y und Z genehmigt werden.
* Eine Bestellung, die von einer Person auf der Ebene des Direktors oder höher erstellt wurde, wird automatisch genehmigt.

Je nach Unternehmensrolle und Berechtigungen können Benutzende Genehmigungsregeln erstellen, bearbeiten, löschen oder anzeigen.

>[!IMPORTANT]
>
>Für die Einrichtung der Genehmigungsregel ist eine definierte [Unternehmensstruktur](account-company-structure.md) erforderlich, damit die Genehmigung durch den Manager des Einkäufers festgelegt werden kann.

## Zahlungsmethoden

Genehmigungsflüsse für Bestellungen unterstützen sowohl Online- als auch Offline-Zahlungsmethoden. Alle standardmäßigen Offline-Zahlungsmethoden werden für Bestellgenehmigungen unterstützt. Für Online-Zahlungen werden die folgenden Methoden unterstützt:

* PayPal Express
* Braintree Payments


## Einrichtung der Validierungsregel

Mit den erforderlichen [Berechtigungen für ihre Rolle](account-company-roles-permissions.md) können B2B-Kunden Genehmigungsregeln einrichten, um Unternehmensrichtlinien durchzusetzen, indem sie im linken Bereich auf **[!UICONTROL Approval Rules]** für ihr Kundenkonto klicken.

![Genehmigungsregeln für Unternehmen](./assets/approval-rules.png){width="700" zoomable="yes"}

Um eine Validierungsregel zu erstellen, führt ein Kunde die folgenden Schritte aus:

1. Klicks auf **[!UICONTROL Add New Rule]**, um eine Regel zu erstellen.

1. Ändert bei Bedarf die Regel von **[!UICONTROL Enabled]** in **[!UICONTROL Disabled]**.

   Die Regel ist standardmäßig aktiviert, aber ein Kunde kann die Regel mit einer deaktivierten Einstellung erstellen und sie später aktivieren, wenn er bereit ist, sie durchzusetzen.

1. Für **[!UICONTROL Rule name]** gibt einen kurzen, aber beschreibenden Namen für die Regel ein, z. B. `Orders less than $100`.

   Regelnamen müssen eindeutig sein.

1. Für **[!UICONTROL Description]** gibt eine längere Erklärung der Regel ein.

1. Für **[!UICONTROL Applies to]** wählt eine oder mehrere Unternehmensrollen aus, die zum Anwenden der Regel verwendet werden.

1. Wählt **[!UICONTROL Rule Type]** aus und definiert die Regel.

   Die folgenden Abschnitte enthalten eine detaillierte Erklärung und ein Beispiel für jeden Regeltyp.

   ![Erstellen einer neuen Genehmigungsregel](./assets/approval-rules-create.png){width="700" zoomable="yes"}

1. Für **[!UICONTROL Requires approval from]** wählt je nach Genehmigungstyp eine oder mehrere erforderliche genehmigende Personen aus.

   >[!NOTE]
   >
   >* Stellen Sie beim Zuweisen einer Rolle als genehmigende Person sicher, dass mindestens ein Benutzer in dieser Rolle vorhanden ist.
   >* Wenn es zwei oder mehr Benutzer mit derselben genehmigenden Rolle gibt, kann der Ersteller der Bestellung diese nicht genehmigen. In diesem Fall ist eine manuelle Genehmigung durch jeden anderen Benutzer mit dieser Genehmigerrolle erforderlich. Wenn jedoch die Option `Auto-approve POs created within this role` in den [Rollenberechtigungen](account-company-roles-permissions.md) festgelegt ist, wird die Bestellung automatisch genehmigt.
   >* Wenn nur ein Benutzer mit der Rolle des Genehmigers vorhanden ist und dieser Benutzer der Ersteller ist, wird die Bestellung immer automatisch genehmigt. Die Berechtigungseinstellung `Auto-approve POs created within this role` wird ignoriert.

1. Klicken Sie auf **[!UICONTROL Save]**.

### [!UICONTROL Order Total]

Dieser Regeltyp wird verwendet, um eine Bestellgenehmigung basierend auf der Bestellsumme einschließlich Steuer zu verlangen.

1. Wählt eine **[!UICONTROL Order Total amount]**-Option aus:

   * `is more than`
   * `is less than`
   * `is more than or equal to`
   * `is less than or equal to`

1. Wählt den Währungstyp aus und gibt den Betrag ein.

![Genehmigungsregel für Bestellungen gesamt](./assets/approval-rules-order-total.png){width="600" zoomable="yes"}

### [!UICONTROL Shipping Cost]

Dieser Regeltyp wird verwendet, um eine auf den Versandkosten basierende Bestellgenehmigung erforderlich zu machen. Dies ist für viele Unternehmen erforderlich.

1. Legt **[!UICONTROL Shipping cost value]** fest:

   * `is more than`
   * `is less than`
   * `is more than or equal to`
   * `is less than or equal to`

1. Legt den gewünschten Versandbetrag fest.

![Genehmigungsregel für Versandkosten](./assets/approval-rules-shipping-cost.png){width="600" zoomable="yes"}

### [!UICONTROL Number of SKUs]

Dieser Regeltyp wird verwendet, um eine Bestellgenehmigung basierend auf der Anzahl der SKUs oder der eindeutigen Produkte in der Bestellung zu verlangen. Sie steuert die Anzahl der unterschiedlichen Elementtypen, nicht die Anzahl der bestellten Elemente. Eine Bestellung könnte beispielsweise Folgendes umfassen:

* Zwei große weiße Hemden
* Drei mittelweiße Hemden

In diesem Beispiel werden fünf Elemente, aber zwei verschiedene SKUs angegeben.

1. Legt den Wert **[!UICONTROL Number of SKUs]** fest:

   * `is more than`
   * `is less than`
   * `is more than or equal to`
   * `is less than or equal to`

1. Legt die Anzahl der SKUs fest.

![Anzahl der SKUs: Genehmigungsregel](./assets/approval-rules-number-skus.png){width="600" zoomable="yes"}

## Genehmigungsregeln bearbeiten

Um eine vorhandene Genehmigungsregel zu ändern, kann ein Kunde die folgenden Schritte ausführen:

1. In der Seitenleiste seines Kontos wählt der Kunde **[!UICONTROL Approval Rules]** aus.

1. Sucht den Eintrag für die Genehmigungsregel, der bearbeitet werden soll.

1. Klicks **[!UICONTROL Edit]**.

1. Führt alle erforderlichen Änderungen durch und klickt **[!UICONTROL Save]**.

## Genehmigungsregeln löschen

Um eine vorhandene Genehmigungsregel zu entfernen, kann ein Kunde die folgenden Schritte ausführen:

1. Wählt in der Seitenleiste seines Kontos **[!UICONTROL Approval Rules]** aus.

1. Sucht den zu löschenden Genehmigungsregeleintrag.

1. Klicks **[!UICONTROL Delete]**.

1. Um die Aktion zu bestätigen, klickt auf **[!UICONTROL OK]**.

## Demo zu Bestellgenehmigungen

In diesem Video erfahren Sie mehr über Bestellgenehmigungen:

>[!VIDEO](https://video.tv.adobe.com/v/3411353?captions=ger&quality=12&learn=on)
