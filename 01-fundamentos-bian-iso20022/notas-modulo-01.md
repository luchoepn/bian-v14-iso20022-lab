# Módulo 01: Fundamentos de BIAN v14 e ISO 20022

## 1. Propósito de BIAN en la Arquitectura Bancaria
Los bancos tradicionales suelen crecer mediante integraciones punto a punto alrededor de sistemas *core* monolíticos, generando alto acoplamiento y duplicidad funcional. **BIAN (Banking Industry Architecture Network)** define una arquitectura de referencia basada en **capacidades de negocio estandarizadas y desacopladas**, independientes de la tecnología subyacente.

## 2. Jerarquía del BIAN Service Landscape (3 Niveles)
1. **Nivel 1 – Business Area (Área de Negocio):** Agrupaciones macro del banco (*Operations & Execution*, *Sales & Service*, *Reference Data*, *Risk & Compliance*, *Business Support*).
2. **Nivel 2 – Business Domain (Dominio de Negocio):** Subgrupos funcionales dentro de un área (ej. dentro de *Operations & Execution* se encuentran *Accounts*, *Payments* y *Loans & Deposits*).
3. **Nivel 3 – Service Domain (Dominio de Servicio):** Unidad atómica y no superpuesta de BIAN. Funciona como un microservicio conceptual con su propio ciclo de vida y almacenamiento de estado (ej. `Current Account`, `Savings Account`, `Payment Initiation`, `Payment Execution`).

### Ejemplo Aplicado: Dominio de Pagos
* **Nivel 1 (Business Area):** Operations & Execution
* **Nivel 2 (Business Domain):** Payments
* **Nivel 3 (Service Domains identificados):**
  1. `Payment Initiation`: Valida y captura la intención de pago del cliente.
  2. `Payment Order`: Orquesta las validaciones previas a la ejecución (fondos, límites, cumplimiento).
  3. `Payment Execution`: Ejecuta el movimiento contable / liquidación.

## 3. Visión General de ISO 20022 y su Relación con BIAN
* **BIAN** aporta la frontera del servicio (quién hace qué, API REST/Event-Driven, responsabilidades y ciclo de vida / estados).
* **ISO 20022** aporta el diccionario de datos canónico y semántico que viaja dentro de los mensajes (ej. `Debtor`, `Creditor`, `InstructedAmount`, `EndToEndIdentification`).

### Familias Críticas de Mensajes ISO 20022
* **`pain` (Payments Initiation):** Mensajes entre cliente y banco para iniciar pagos (`pain.001` transferencia de crédito, `pain.002` reporte de estado).
* **`pacs` (Payments Clearing and Settlement):** Mensajes interbancarios de compensación y liquidación (`pacs.008` transferencia interbancaria, `pacs.002` confirmación).
* **`camt` (Cash Management):** Gestión de efectivo, extractos y notificaciones de cuenta (`camt.053` estado de cuenta, `camt.054` notificación de débito/crédito).
