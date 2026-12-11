# Módulo 02: Artefactos BIAN v14 y Diseño de APIs (Dominio Accounts)

## 1. Anatomía Interna de un Service Domain (Los 4 Artefactos Clave)
Todo *Service Domain* en BIAN sigue un patrón uniforme de diseño:
1. **BOM (*Business Object Model*):** Modelo conceptual de datos de negocio (entidades, atributos y relaciones).
2. **CR (*Control Record*):** Artefacto central que gobierna el ciclo de vida de cada instancia del *Service Domain* (ej. para `Current Account`, su CR es `CurrentAccountFacility`).
3. **BQ (*Behavior Qualifiers*):** Sub-recursos o comportamientos especializados que pertenecen al *Control Record* (ej. `Payments`, `DepositsandWithdrawals`, `ServiceFees`, `Interest`).
4. **AT (*Action Terms*):** Verbos estándar de BIAN mapeados directamente a métodos HTTP REST:
   * `Initiate` (`POST`): Crea/abre una instancia del *Control Record*.
   * `Update` (`PUT` / `PATCH`): Modifica atributos del registro.
   * `Execute` (`POST`): Ejecuta una acción transaccional sobre un BQ.
   * `Request` (`POST` / `PATCH`): Solicita una revisión o aprobación.
   * `Retrieve` (`GET`): Consulta el estado del CR o de un BQ.

## 2. Descomposición de Service Domains (Business Area: Operations & Execution > Accounts)

| Service Domain (Nivel 3) | Control Record (CR) | Behavior Qualifiers (BQ) Clave | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Current Account** | `CurrentAccountFacility` | `Payments`, `DepositsandWithdrawals`, `ServiceFees`, `Interest` | Administra el contrato, condiciones y operaciones de cuentas corrientes / a la vista. |
| **Savings Account** | `SavingsAccountFacility` | `DepositsandWithdrawals`, `Interest`, `AccountLien` | Gestiona cuentas de ahorro, reglas de disponibilidad y capitalización de intereses. |
| **Position Keeping** | `FinancialPositionLog` | `PositionPosting`, `PositionConsolidation` | Lleva el registro contable en tiempo real de saldos y movimientos financieros por cuenta. |

## 3. Regla de Nombrado y Operaciones REST (Estándar BIAN v14)
Patrón estándar: `/{service-domain}/{control-record}/{id}/{behavior-qualifier}/{action-term}`

* **Basepath:** `/bian-v14/current-account/v1`
* **Operaciones principales:**
  1. `POST /current-account-facility/initiate` -> **Action Term:** `Initiate` (Apertura de cuenta corriente)
  2. `GET /current-account-facility/{cr-id}/retrieve` -> **Action Term:** `Retrieve` (Consulta de condiciones y saldos)
  3. `PUT /current-account-facility/{cr-id}/update` -> **Action Term:** `Update` (Actualización de parámetros de cuenta)
  4. `POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute` -> **Action Term:** `Execute` (Ejecución de depósito o retiro)
  5. `GET /current-account-facility/{cr-id}/payments/retrieve` -> **Action Term:** `Retrieve` (Consulta de movimientos de pago)
