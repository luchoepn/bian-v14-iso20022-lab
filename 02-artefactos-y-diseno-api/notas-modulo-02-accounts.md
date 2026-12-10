# Módulo 02: Artefactos BIAN v14 y Diseño de APIs (Dominio Accounts)

## 1. Descomposición de Service Domains (Business Area: Operations & Execution > Accounts)

| Service Domain (Nivel 3) | Control Record (CR) | Behavior Qualifiers (BQ) Clave | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Current Account** | `CurrentAccountFacility` | `Payments`, `DepositsandWithdrawals`, `ServiceFees`, `Interest` | Administra el contrato, condiciones y operaciones de cuentas corrientes / a la vista. |
| **Savings Account** | `SavingsAccountFacility` | `DepositsandWithdrawals`, `Interest`, `AccountLien` | Gestiona cuentas de ahorro, reglas de disponibilidad y capitalización de intereses. |
| **Position Keeping** | `FinancialPositionLog` | `PositionPosting`, `PositionConsolidation` | Lleva el registro contable en tiempo real de saldos y movimientos financieros por cuenta. |

## 2. Diseño de Basepath y Operaciones REST (Estándar BIAN v14)

* **Basepath:** `/bian-v14/current-account/v1`
* **Operaciones principales:**
  1. `POST /current-account-facility/initiate` -> **Action Term:** `Initiate` (Apertura de cuenta)
  2. `GET /current-account-facility/{cr-id}/retrieve` -> **Action Term:** `Retrieve` (Consulta general de cuenta)
  3. `PUT /current-account-facility/{cr-id}/update` -> **Action Term:** `Update` (Actualización de condiciones)
  4. `POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute` -> **Action Term:** `Execute` (Ejecución de depósito/retiro)
  5. `GET /current-account-facility/{cr-id}/payments/retrieve` -> **Action Term:** `Retrieve` (Consulta de movimientos)
