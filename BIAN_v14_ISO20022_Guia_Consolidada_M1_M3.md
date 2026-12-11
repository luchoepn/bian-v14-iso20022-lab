# Guía Consolidada de Estudio y Laboratorio: BIAN v14 & ISO 20022

**Repositorio:** `luchoepn/bian-v14-iso20022-lab`  
**Dominio de Enfoque Práctico:** `Accounts` (`Current Account`, `Savings Account`, `Position Keeping`)  
**Estándares:** BIAN v14.0, ISO 20022 (`pain`, `pacs`, `camt`), OpenAPI 3.0  

---

## Índice de Contenidos
1. [Estructura Recomendada del Repositorio](#1-estructura-recomendada-del-repositorio)
2. [Módulo 01: Fundamentos de BIAN v14 e ISO 20022](#2-módulo-01-fundamentos-de-bian-v14-e-iso-20022)
3. [Módulo 02: Artefactos BIAN y Diseño de APIs (Dominio Accounts)](#3-módulo-02-artefactos-bian-y-diseño-de-apis-dominio-accounts)
4. [Módulo 03: Mensajes, Contratos OpenAPI 3.0 e ISO 20022](#4-módulo-03-mensajes-contratos-openapi-30-e-iso-20022)
5. [Referencias Oficiales de Consulta](#5-referencias-oficiales-de-consulta)
6. [Hoja de Ruta: Módulos 04 y 05](#6-hoja-de-ruta-módulos-04-y-05)

---

## 1. Estructura Recomendada del Repositorio

```text
bian-v14-iso20022-lab/
├── README.md
├── 01-fundamentos-bian-iso20022/
│   └── notas-modulo-01.md
├── 02-artefactos-y-diseno-api/
│   └── notas-modulo-02-accounts.md
├── 03-mensajes-contratos-openapi/
│   ├── notas-modulo-03-contratos.md
│   ├── current-account-v14.yaml
│   └── ejemplo-notificacion-camt054.json
├── 04-diagramas-y-mapping/
└── 05-gobierno-y-proyecto-final/
```

---

## 2. Módulo 01: Fundamentos de BIAN v14 e ISO 20022

### 2.1 Propósito de BIAN en la Arquitectura Bancaria
Los bancos tradicionales suelen crecer mediante integraciones punto a punto alrededor de sistemas *core* monolíticos, generando alto acoplamiento y duplicidad funcional. **BIAN (Banking Industry Architecture Network)** define una arquitectura de referencia basada en **capacidades de negocio estandarizadas y desacopladas**, independientes de la tecnología subyacente.

### 2.2 Jerarquía del BIAN Service Landscape (3 Niveles)
1. **Nivel 1 – Business Area (Área de Negocio):** Agrupaciones macro del banco (*Operations & Execution*, *Sales & Service*, *Reference Data*, *Risk & Compliance*, *Business Support*).
2. **Nivel 2 – Business Domain (Dominio de Negocio):** Subgrupos funcionales dentro de un área (ej. dentro de *Operations & Execution* se encuentran *Accounts*, *Payments* y *Loans & Deposits*).
3. **Nivel 3 – Service Domain (Dominio de Servicio):** Unidad atómica y no superpuesta de BIAN. Funciona como un microservicio conceptual con su propio ciclo de vida y almacenamiento de estado (ej. `Current Account`, `Savings Account`, `Payment Initiation`, `Payment Execution`).

### 2.3 Visión General de ISO 20022 y su Relación con BIAN
* **BIAN** define **la frontera del servicio** (quién hace qué, operaciones REST/Event-Driven y ciclo de vida).
* **ISO 20022** define **el diccionario semántico de los datos financieros** que viajan dentro de los mensajes.

#### Familias Críticas de Mensajes ISO 20022
* **`pain` (Payments Initiation):** Mensajes entre cliente y banco para iniciar pagos (`pain.001` transferencia de crédito, `pain.002` reporte de estado).
* **`pacs` (Payments Clearing and Settlement):** Mensajes interbancarios de compensación y liquidación (`pacs.008` transferencia interbancaria, `pacs.002` confirmación).
* **`camt` (Cash Management):** Gestión de efectivo, extractos y notificaciones de cuenta (`camt.053` estado de cuenta, `camt.054` notificación de débito/crédito).

---

## 3. Módulo 02: Artefactos BIAN y Diseño de APIs (Dominio Accounts)

### 3.1 Anatomía Interna de un Service Domain (Los 4 Artefactos Clave)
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

### 3.2 Descomposición Aplicada al Dominio Accounts
*(Business Area: Operations & Execution > Business Domain: Accounts)*

| Service Domain (Nivel 3) | Control Record (CR) | Behavior Qualifiers (BQ) Clave | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Current Account** | `CurrentAccountFacility` | `Payments`, `DepositsandWithdrawals`, `ServiceFees`, `Interest` | Administra el contrato, condiciones y operaciones de cuentas corrientes / a la vista. |
| **Savings Account** | `SavingsAccountFacility` | `DepositsandWithdrawals`, `Interest`, `AccountLien` | Gestiona cuentas de ahorro, reglas de disponibilidad y capitalización de intereses. |
| **Position Keeping** | `FinancialPositionLog` | `PositionPosting`, `PositionConsolidation` | Lleva el registro contable en tiempo real de saldos y movimientos financieros por cuenta. |

### 3.3 Regla de Nombrado y Endpoints REST (BIAN v14)
Patrón estándar: `/{service-domain}/{control-record}/{id}/{behavior-qualifier}/{action-term}`

* **Basepath:** `/bian-v14/current-account/v1`
* **Operaciones principales:**
  1. `POST /current-account-facility/initiate` -> Apertura de cuenta corriente (`Initiate`)
  2. `GET /current-account-facility/{cr-id}/retrieve` -> Consulta de condiciones y saldos (`Retrieve`)
  3. `PUT /current-account-facility/{cr-id}/update` -> Actualización de parámetros de cuenta (`Update`)
  4. `POST /current-account-facility/{cr-id}/depositsandwithdrawals/execute` -> Ejecución de depósito o retiro (`Execute`)
  5. `GET /current-account-facility/{cr-id}/payments/retrieve` -> Consulta de movimientos de pago (`Retrieve`)

---

## 4. Módulo 03: Mensajes, Contratos OpenAPI 3.0 e ISO 20022

### 4.1 Estructura de Request y Response en APIs BIAN
* **Headers Estándar:**
  * `Authorization`: Token Bearer (OAuth 2.0 / OIDC).
  * `x-correlation-id`: UUID para trazabilidad distribuida entre microservicios y core.
  * `Idempotency-Key`: Clave única obligatoria en operaciones `POST` (`Initiate` / `Execute`) para evitar duplicidad de transacciones ante reintentos.
* **Payload (Body):** Estructura JSON semántica centrada en el *Control Record* (`CurrentAccountFacility`) y alineada con el diccionario de datos de ISO 20022.

### 4.2 Alineación de Current Account con ISO 20022 (`camt.053` / `camt.054`)

| Concepto Bancario | Atributo JSON en API BIAN | Elemento Estándar ISO 20022 (`camt`) |
| :--- | :--- | :--- |
| Identificador de Cuenta | `AccountIdentification` | `Account.Identification.Other.Identification` / `IBAN` |
| Moneda de la Cuenta | `AccountCurrency` | `Account.Currency` (ISO 4217, ej. `USD`) |
| Tipo de Movimiento | `CreditDebitIndicator` | `Entry.CreditDebitIndicator` (`CRDT` o `DBIT`) |
| Monto de Transacción | `TransactionAmount` | `Entry.Amount` |
| Identificador End-to-End | `EndToEndIdentification` | `EntryDetails.TransactionDetails.References.EndToEndIdentification` |

### 4.3 Contrato OpenAPI 3.0 Completo (`current-account-v14.yaml`)
Este contrato incluye las operaciones `Initiate` y `Retrieve` sobre `CurrentAccountFacility`, además del Behavior Qualifier `DepositsandWithdrawals` (`Execute`) con alineación semántica ISO 20022:

```yaml
openapi: 3.0.3
info:
  title: BIAN v14 - Current Account Service Domain (ISO 20022 Aligned)
  version: 14.0.0
  description: Contrato OpenAPI 3.0 de referencia para el Service Domain Current Account alineado con estándares semánticos BIAN v14 e ISO 20022.
servers:
  - url: https://api.banco-ejemplo.ec/bian-v14/current-account/v1
paths:
  /current-account-facility/initiate:
    post:
      summary: Initiate - Apertura de una nueva Cuenta Corriente
      operationId: initiateCurrentAccountFacility
      parameters:
        - name: x-correlation-id
          in: header
          required: true
          schema:
            type: string
            format: uuid
        - name: Idempotency-Key
          in: header
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/InitiateCurrentAccountRequest'
      responses:
        '201':
          description: Cuenta corriente iniciada exitosamente
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/InitiateCurrentAccountResponse'
  /current-account-facility/{cr-id}/retrieve:
    get:
      summary: Retrieve - Consulta de detalles y saldo de Cuenta Corriente
      operationId: retrieveCurrentAccountFacility
      parameters:
        - name: cr-id
          in: path
          required: true
          description: Identificador único del Control Record (CurrentAccountFacility)
          schema:
            type: string
        - name: x-correlation-id
          in: header
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Información recuperada exitosamente
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RetrieveCurrentAccountResponse'
  /current-account-facility/{cr-id}/depositsandwithdrawals/execute:
    post:
      summary: Execute - Ejecución de depósito o retiro en Cuenta Corriente
      operationId: executeDepositsAndWithdrawals
      parameters:
        - name: cr-id
          in: path
          required: true
          schema:
            type: string
        - name: x-correlation-id
          in: header
          required: true
          schema:
            type: string
            format: uuid
        - name: Idempotency-Key
          in: header
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ExecuteDepositWithdrawalRequest'
      responses:
        '200':
          description: Movimiento ejecutado exitosamente
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ExecuteDepositWithdrawalResponse'
components:
  schemas:
    InitiateCurrentAccountRequest:
      type: object
      required:
        - CurrentAccountFacility
      properties:
        CurrentAccountFacility:
          type: object
          required:
            - ProductInstanceReference
            - CustomerReference
            - AccountCurrency
          properties:
            ProductInstanceReference:
              type: string
              example: "PROD-CA-CORP-001"
            CustomerReference:
              type: string
              example: "CUST-EC-1710029384"
            AccountCurrency:
              type: string
              description: Código de moneda ISO 4217
              example: "USD"
            AccountType:
              type: string
              description: Código de tipo de cuenta ISO 20022 (CACC = Current Account)
              example: "CACC"
    InitiateCurrentAccountResponse:
      type: object
      properties:
        CurrentAccountFacility:
          type: object
          properties:
            CurrentAccountFacilityReference:
              type: string
              example: "CAF-2026-0009812"
            AccountIdentification:
              type: string
              example: "2200458912"
            FacilityStatus:
              type: string
              example: "Active"
    RetrieveCurrentAccountResponse:
      type: object
      properties:
        CurrentAccountFacility:
          type: object
          properties:
            CurrentAccountFacilityReference:
              type: string
              example: "CAF-2026-0009812"
            AccountIdentification:
              type: string
              example: "2200458912"
            AccountCurrency:
              type: string
              example: "USD"
            AvailableBalance:
              type: number
              format: double
              example: 15420.50
            BookedBalance:
              type: number
              format: double
              example: 15420.50
    ExecuteDepositWithdrawalRequest:
      type: object
      required:
        - DepositsandWithdrawals
      properties:
        DepositsandWithdrawals:
          type: object
          required:
            - CreditDebitIndicator
            - TransactionAmount
            - AccountCurrency
            - EndToEndIdentification
          properties:
            CreditDebitIndicator:
              type: string
              enum: [CRDT, DBIT]
              description: Indicador ISO 20022 (CRDT = Crédito/Depósito, DBIT = Débito/Retiro)
              example: "CRDT"
            TransactionAmount:
              type: number
              format: double
              example: 1250.00
            AccountCurrency:
              type: string
              example: "USD"
            EndToEndIdentification:
              type: string
              example: "E2E-PAY-2026-88412"
            RemittanceInformation:
              type: string
              example: "Abono por servicios profesionales"
    ExecuteDepositWithdrawalResponse:
      type: object
      properties:
        DepositsandWithdrawals:
          type: object
          properties:
            TransactionReference:
              type: string
              example: "TXN-20261210-99123"
            BookingStatus:
              type: string
              description: Código de estado ISO 20022 (BOOK = Booked)
              example: "BOOK"
            NewAvailableBalance:
              type: number
              format: double
              example: 16670.50
```

### 4.4 Ejemplo de Notificación ISO 20022 (`camt.054` en JSON)

```json
{
  "BankToCustomerDebitCreditNotification": {
    "GroupHeader": {
      "MessageIdentification": "MSG-20261210-001",
      "CreationDateTime": "2026-12-10T18:00:00-05:00"
    },
    "Notification": {
      "Identification": "NOTIF-CAF-2026-0009812",
      "Account": {
        "Identification": {
          "Other": {
            "Identification": "2200458912"
          }
        },
        "Type": {
          "Code": "CACC"
        },
        "Currency": "USD"
      },
      "Entry": [
        {
          "Amount": {
            "Value": 1250.00,
            "Currency": "USD"
          },
          "CreditDebitIndicator": "CRDT",
          "Status": {
            "Code": "BOOK"
          },
          "BookingDate": {
            "Date": "2026-12-10"
          },
          "EntryDetails": {
            "TransactionDetails": {
              "References": {
                "EndToEndIdentification": "E2E-PAY-2026-88412"
              },
              "RemittanceInformation": {
                "Unstructured": "Pago de factura servicios arquitectura"
              }
            }
          }
        }
      ]
    }
  }
}
```

---

## 5. Referencias Oficiales de Consulta

* **Portal Interactivo BIAN Service Landscape v14.0:** https://bian.org/servicelandscape-14-0-0/
* **Vista Matricial y Cadena de Valor BIAN v14.0:** https://bian.org/servicelandscape-14-0-0/views/view_54081.html
* **Notas de Lanzamiento BIAN v14.0 (PDF Oficial):** https://bian.org/wp-content/uploads/2026/02/BIAN-v14.0-Release-Notes-v1.0_-Final-Version.pdf
* **Repositorio Oficial OpenAPI 3.0 / AsyncAPI 3.0 BIAN v14:** https://github.com/bian-official/public
* **Artefactos BIAN en Excel (BOM, CR, BQ, AT):** https://github.com/bian-official/artefacts
* **Repositorio de Pruebas de Concepto (POC) BIAN:** https://github.com/bian-official/POC
* **Catálogo Oficial de Mensajes ISO 20022:** https://www.iso20022.org/iso-20022-message-definitions
* **Swagger Editor (Validador OpenAPI):** https://editor.swagger.io/
* **Diagramación Gratuita (draw.io):** https://app.diagrams.net/

---

## 6. Hoja de Ruta: Módulos 04 y 05 (Siguientes Pasos en VS Code / Antigravity)

* **Módulo 04 – Documentación y Herramientas:**
  * Crear diagrama de secuencia (`canal -> API Gateway -> Current Account Service Domain -> Core Bancario`) en formato `.drawio`.
  * Construir matriz de mapping técnico en Excel/CSV (`Campo Origen Core` <-> `Atributo BIAN JSON` <-> `Tag ISO 20022 camt.054`).
* **Módulo 05 – Ciclo de Vida y Gobierno:**
  * Definir estándares de versionamiento semántico de APIs BIAN, políticas de seguridad (OAuth2/FAPI, mTLS) y flujo de aprobación de contratos en banca.
