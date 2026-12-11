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

### Diagramas Oficiales del Metamodelo BIAN v14
![BIAN v14 Service Domain Components](../resources/diagrams/BIAN_v14_Service_Domain_Components.svg)

![BIAN v14 Service Operation Action Terms](../resources/diagrams/BIAN_v14_Service_Operation_Action_Terms.svg)

<details>
<summary>Ver mapa completo de vistas del Metamodelo BIAN v14.0</summary>

![BIAN v14 MetaModel Overview](../resources/diagrams/BIAN_v14_MetaModel_Overview.svg)

</details>

## 2. Descomposición de Service Domains (Business Area: Operations & Execution > Accounts)

| Service Domain (Nivel 3) | Control Record (CR) | Behavior Qualifiers (BQ) Clave | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Current Account** | `CurrentAccountFacility` | `Payments`, `DepositsandWithdrawals`, `ServiceFees`, `Interest` | Administra el contrato, condiciones y operaciones de cuentas corrientes / a la vista. |
| **Savings Account** | `SavingsAccountFacility` | `DepositsandWithdrawals`, `Interest`, `AccountLien` | Gestiona cuentas de ahorro, reglas de disponibilidad y capitalización de intereses. |
| **Position Keeping** | `FinancialPositionLog` | `PositionPosting`, `PositionConsolidation` | Lleva el registro contable en tiempo real de saldos y movimientos financieros por cuenta. |

### Control Record: Current Account (`CurrentAccountFacility`)
![Current Account Control Record Diagram](../resources/diagrams/BIAN_v14_Current_Account_Control_Record.svg)

### Control Record: Savings Account (`SavingsAccountFacility`)
![Savings Account Control Record Diagram](../resources/diagrams/BIAN_v14_Savings_Account_Control_Record.svg)

### Control Record: Position Keeping (`FinancialPositionLog`)
![Position Keeping Control Record Diagram](../resources/diagrams/BIAN_v14_Position_Keeping_Control_Record.svg)

## 3. Regla de Nombrado y Operaciones REST (Estándar BIAN v14)
Patrón estándar: `/{service-domain}/{control-record}/{id}/{behavior-qualifier}/{action-term}`

```mermaid
flowchart LR
    SD["Service Domain<br/>current-account"] --> CR["Control Record<br/>current-account-facility"]
    CR --> ID["Instancia CR<br/>{cr-id}"]
    ID --> BQ["Behavior Qualifier<br/>depositsandwithdrawals / payments"]
    BQ --> AT["Action Term<br/>initiate | retrieve | update | execute"]
```

* **Basepath:** `/bian-v14/current-account/v1`
* **Operaciones principales:**
  1. `POST /current-account-facility/initiate` -> **Action Term:** `Initiate` (Apertura de cuenta corriente)
  2. `GET /current-account-facility/{cr-id}/retrieve` -> **Action Term:** `Retrieve` (Consulta de condiciones y saldos)
  3. `PUT /current-account-facility/{cr-id}/update` -> **Action Term:** `Update` (Actualización de parámetros de cuenta)
  4. `POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute` -> **Action Term:** `Execute` (Ejecución de depósito o retiro)
  5. `GET /current-account-facility/{cr-id}/payments/retrieve` -> **Action Term:** `Retrieve` (Consulta de movimientos de pago)
