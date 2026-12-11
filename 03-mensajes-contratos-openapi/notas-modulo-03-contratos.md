# Módulo 03: Mensajes, Contratos OpenAPI 3.0 e ISO 20022

## 1. Estructura de Request y Response en APIs BIAN
* **Headers Estándar:**
  * `Authorization`: Token Bearer (OAuth 2.0 / OIDC).
  * `x-correlation-id`: UUID para trazabilidad distribuida entre microservicios y core.
  * `Idempotency-Key`: Clave única obligatoria en operaciones `POST` (`Initiate` / `Execute`) para evitar duplicidad de transacciones ante reintentos.
* **Payload (Body):** Estructura JSON semántica centrada en el *Control Record* (`CurrentAccountFacility`) y alineada con el diccionario de datos de ISO 20022.

## 2. Alineación de Current Account con ISO 20022 (`camt.053` / `camt.054`)

| Concepto Bancario | Atributo JSON en API BIAN | Elemento Estándar ISO 20022 (`camt`) |
| :--- | :--- | :--- |
| Identificador de Cuenta | `AccountIdentification` | `Account.Identification.Other.Identification` / `IBAN` |
| Moneda de la Cuenta | `AccountCurrency` | `Account.Currency` (ISO 4217, ej. `USD`) |
| Tipo de Movimiento | `CreditDebitIndicator` | `Entry.CreditDebitIndicator` (`CRDT` o `DBIT`) |
| Monto de Transacción | `TransactionAmount` | `Entry.Amount` |
| Identificador End-to-End | `EndToEndIdentification` | `EntryDetails.TransactionDetails.References.EndToEndIdentification` |

## 3. Artefactos del Módulo
* **Contrato OpenAPI 3.0.3 (`Current Account`):** [current-account-v14.yaml](./current-account-v14.yaml)
  * Incluye las operaciones `Initiate` (`POST /current-account-facility/initiate`), `Retrieve` (`GET /current-account-facility/{cr-id}/retrieve`) y `Execute` sobre el Behavior Qualifier `DepositsandWithdrawals` (`POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute`).
* **Ejemplo de Notificación ISO 20022 (`camt.054` en JSON):** [ejemplo-notificacion-camt054.json](./ejemplo-notificacion-camt054.json)
  * Representa una notificación `BankToCustomerDebitCreditNotification` alineada con los atributos de `CurrentAccountFacility` y `DepositsandWithdrawals`.
