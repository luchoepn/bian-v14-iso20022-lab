# BIAN v14 & ISO 20022 - Laboratorio de Arquitectura Semántica

Repositorio técnico de estudio y referencia práctica sobre la aplicación del estándar **BIAN (Banking Industry Architecture Network) v14.0** alineado con mensajes financieros **ISO 20022** y especificaciones **OpenAPI 3.0**, con foco práctico en el dominio `Accounts` (`Current Account`, `Savings Account`, `Position Keeping`).

## Modelo de Referencia BIAN v14.0

![BIAN Banking Industry Architecture Reference Model v14.0](./resources/diagrams/BIAN%20Banking%20Industry%20Architecture%20Reference%20Model%20version%2014.0.png)

## Estructura del Laboratorio

| Módulo | Carpeta | Enfoque Técnico | Estado |
| :--- | :--- | :--- | :--- |
| **01** | `01-fundamentos-bian-iso20022/` | Jerarquía Service Landscape (Niveles 1-3) y fundamentos ISO 20022 (`pain`, `pacs`, `camt`) | Completado |
| **02** | `02-artefactos-y-diseno-api/` | BOM, Control Record (CR), Behavior Qualifiers (BQ) y Action Terms (AT) | Completado |
| **03** | `03-mensajes-contratos-openapi/` | Contratos OpenAPI 3.0 (`current-account-v14.yaml`) y payloads `pain`, `pacs`, `camt` | Completado |
| **04** | `04-diagramas-y-mapping/` | Diagramas de secuencia/componentes (`.drawio`) y matrices de mapping técnico | En curso |
| **05** | `05-gobierno-y-proyecto-final/` | Gobierno de APIs semánticas y caso práctico end-to-end | Pendiente |

```mermaid
flowchart LR
    M1["01. Fundamentos<br/>Service Landscape + ISO 20022"] --> M2["02. Artefactos y APIs<br/>BOM, CR, BQ, AT"]
    M2 --> M3["03. Contratos OpenAPI 3.0<br/>Current Account + camt.054"]
    M3 --> M4["04. Diagramas y Mapping<br/>.drawio + Matriz Core-BIAN-ISO"]
    M4 --> M5["05. Gobierno y Proyecto Final<br/>Versionamiento, FAPI, End-to-End"]
```

## Documentación Consolidada y Recursos
* **Guía consolidada (Módulos 01–03):** [BIAN_v14_ISO20022_Guia_Consolidada_M1_M3.md](./BIAN_v14_ISO20022_Guia_Consolidada_M1_M3.md)
* **Catálogo de diagramas oficiales (`resources/diagrams/`):** [resources/diagrams/README.md](./resources/diagrams/README.md)

## Referencias Oficiales Base
* **Portal Interactivo BIAN Service Landscape v14.0:** https://bian.org/servicelandscape-14-0-0/
* **Vista Matricial y Cadena de Valor BIAN v14.0:** https://bian.org/servicelandscape-14-0-0/views/view_54081.html
* **Notas de Lanzamiento BIAN v14.0 (PDF Oficial):** https://bian.org/wp-content/uploads/2026/02/BIAN-v14.0-Release-Notes-v1.0_-Final-Version.pdf
* **Repositorio Oficial OpenAPI 3.0 / AsyncAPI 3.0 BIAN v14:** https://github.com/bian-official/public
* **Artefactos BIAN en Excel (BOM, CR, BQ, AT):** https://github.com/bian-official/artefacts
* **Repositorio de Pruebas de Concepto (POC) BIAN:** https://github.com/bian-official/POC
* **Catálogo Oficial de Mensajes ISO 20022:** https://www.iso20022.org/iso-20022-message-definitions
* **Swagger Editor (Validador OpenAPI):** https://editor.swagger.io/
* **Diagramación Gratuita (draw.io):** https://app.diagrams.net/
