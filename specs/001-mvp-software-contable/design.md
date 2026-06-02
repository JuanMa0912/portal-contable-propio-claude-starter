# Design — MVP Software Contable Propio

## Arquitectura conceptual

```text
Configuración base
  Empresas
  Usuarios
  Roles
  Plan de cuentas
  Terceros
  Productos/servicios

Operación
  Ventas
  Compras
  Gastos
  Bancos
  Inventario inicial

Motor contable
  Asientos preliminares
  Auxiliares
  Cartera
  Cuentas por pagar
  Conciliación
  Auditoría

Salida
  Estados financieros
  Alertas
  Reportes para clientes
  IA asistida
```

## Entidades principales

- Company
- User
- Role
- ThirdParty
- Account
- ProductService
- JournalEntry
- JournalLine
- Sale
- Purchase
- Expense
- BankAccount
- BankMovement
- Receivable
- Payable
- ReconciliationMatch
- TaxResponsibility
- TaxCalendarRule
- TaxAlert
- ImportBatch
- AuditEvent

## Motor contable

El sistema debe soportar registro por partida doble o estructura equivalente que permita reportes confiables.

Cada `JournalEntry` debe tener:
- company_id
- period
- source_type
- source_id
- status
- created_by
- approved_by
- audit trail

Cada `JournalLine` debe tener:
- account_id
- third_party_id opcional
- debit
- credit
- cost_center opcional
- description

## Estados

Movimientos:
- draft
- validated
- approved
- voided

Conciliación:
- unmatched
- suggested
- matched
- manually_matched
- justified
- rejected

IA:
- suggested
- accepted
- rejected
- needs_review

## Seguridad

- RBAC.
- Aislamiento por empresa.
- Auditoría.
- Validación de archivos.
- No exponer datos sensibles en logs.
- Permisos para aprobar/anular separados de permisos para registrar.

## Riesgo principal

Construir demasiado rápido un sistema que parezca contable pero no sea confiable.

## Mitigación

Empezar con contabilidad interna/preliminar, aprobación humana y reportes claros. La emisión electrónica y cumplimiento DIAN avanzado quedan para fase posterior.
