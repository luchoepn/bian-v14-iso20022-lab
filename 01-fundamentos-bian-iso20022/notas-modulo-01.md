# Módulo 01: Fundamentos de BIAN v14 e ISO 20022

## 1. Jerarquía del Service Landscape (Ejemplo Aplicado: Pagos)
* **Nivel 1 (Business Area):** Operations & Execution
* **Nivel 2 (Business Domain):** Payments
* **Nivel 3 (Service Domains identificados):**
  1. `Payment Initiation`: Valida y captura la intención de pago del cliente.
  2. `Payment Order`: Orquesta las validaciones previas a la ejecución (fondos, límites, cumplimiento).
  3. `Payment Execution`: Ejecuta el movimiento contable / liquidación.

## 2. Relación BIAN + ISO 20022
* **BIAN** aporta la frontera del servicio (API REST/Event-Driven, responsabilidades y estados).
* **ISO 20022** aporta el diccionario de datos canónico (ej. `Debtor`, `Creditor`, `InstructedAmount`, `EndToEndIdentification`).
