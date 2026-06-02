# SDD — Spec-Driven Development para Software Contable Propio

## Idea central

No se programa por ocurrencia. Se especifica primero y se implementa después.

## Flujo obligatorio

1. Constitución del proyecto: `CLAUDE.md`.
2. Requisitos: `requirements.md`.
3. Diseño: `design.md`.
4. Tareas: `tasks.md`.
5. Implementación.
6. Pruebas.
7. Revisión contable.
8. Auditoría de cambios.

## Plantilla EARS

Usar:

```text
WHEN [evento]
THE SYSTEM SHALL [comportamiento observable]
```

Ejemplo:

```text
WHEN un usuario registra una venta a crédito
THE SYSTEM SHALL crear una cuenta por cobrar asociada al tercero, la empresa, la factura o comprobante interno y el vencimiento.
```

## Reglas

- Cada tarea debe estar asociada a un requisito.
- Cada requisito debe tener criterio de aceptación.
- Cada regla tributaria debe tener fuente.
- Cada dato financiero debe tener empresa, periodo, fuente y auditoría.
