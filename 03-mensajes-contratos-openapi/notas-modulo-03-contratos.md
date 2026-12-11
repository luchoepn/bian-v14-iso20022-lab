# Módulo 03: Mensajes, Contratos OpenAPI 3.0 e ISO 20022

## 1. Visión del Service Domain y Business Object Model (Current Account)

### Service Domain Overview (`Current Account`)
![Current Account Service Domain Overview](../resources/diagrams/BIAN_v14_Current_Account_SD_Overview.svg)

### Business Object Model (`Current Account BOM`)
![Current Account Business Object Model Diagram](../resources/diagrams/BIAN_v14_Current_Account_BOM.svg)

## 2. Estructura de Request y Response en APIs BIAN
* **Headers Estándar:**
  * `Authorization`: Token Bearer (OAuth 2.0 / OIDC).
  * `x-correlation-id`: UUID para trazabilidad distribuida entre microservicios y core.
  * `Idempotency-Key`: Clave única obligatoria en operaciones `POST` (`Initiate` / `Execute`) para evitar duplicidad de transacciones ante reintentos.
* **Payload (Body):** Estructura JSON semántica centrada en el *Control Record* (`CurrentAccountFacility`) y alineada con el diccionario de datos de ISO 20022.

### Flujo de Interacción OpenAPI 3.0 y Notificación `camt.054`
```mermaid
sequenceDiagram
    autonumber
    participant Client as Canal / Consumidor
    participant API as Current Account API (BIAN v14)
    participant Notif as Bus de Eventos (ISO 20022)

    Client->>API: POST /current-account-facility/initiate<br/>(x-correlation-id, Idempotency-Key)
    API-->>Client: 201 Created (CurrentAccountFacilityReference)

    Client->>API: GET /current-account-facility/{cr-id}/retrieve
    API-->>Client: 200 OK (AvailableBalance, BookedBalance)

    Client->>API: POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute<br/>(CreditDebitIndicator: CRDT/DBIT, EndToEndIdentification)
    API->>Notif: Publica BankToCustomerDebitCreditNotification (camt.054)
    API-->>Client: 200 OK (TransactionReference, BookingStatus: BOOK)
```

## 3. Alineación de Current Account con ISO 20022 (`camt.053` / `camt.054`)

| Concepto Bancario | Atributo JSON en API BIAN | Elemento Estándar ISO 20022 (`camt`) |
| :--- | :--- | :--- |
| Identificador de Cuenta | `AccountIdentification` | `Account.Identification.Other.Identification` / `IBAN` |
| Moneda de la Cuenta | `AccountCurrency` | `Account.Currency` (ISO 4217, ej. `USD`) |
| Tipo de Movimiento | `CreditDebitIndicator` | `Entry.CreditDebitIndicator` (`CRDT` o `DBIT`) |
| Monto de Transacción | `TransactionAmount` | `Entry.Amount` |
| Identificador End-to-End | `EndToEndIdentification` | `EntryDetails.TransactionDetails.References.EndToEndIdentification` |

## 4. Artefactos del Módulo
* **Contrato OpenAPI 3.0.3 (`Current Account`):** [current-account-v14.yaml](./current-account-v14.yaml)
  * Incluye las operaciones `Initiate` (`POST /current-account-facility/initiate`), `Retrieve` (`GET /current-account-facility/{cr-id}/retrieve`) y `Execute` sobre el Behavior Qualifier `DepositsandWithdrawals` (`POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute`).
* **Ejemplo de Notificación ISO 20022 (`camt.054` en JSON):** [ejemplo-notificacion-camt054.json](./ejemplo-notificacion-camt054.json)
  * Representa una notificación `BankToCustomerDebitCreditNotification` alineada con los atributos de `CurrentAccountFacility` y `DepositsandWithdrawals`.
