# Requirements — MVP Software Contable Propio

## R1 — Multiempresa

WHEN un administrador registra una empresa
THE SYSTEM SHALL almacenar datos básicos, responsabilidades configurables, régimen, NIT, dígito de verificación, ciudad, actividad y estado.

## R2 — Terceros

WHEN un usuario registra un tercero
THE SYSTEM SHALL clasificarlo como cliente, proveedor, empleado, banco u otro, asociado a una empresa.

## R3 — Plan de cuentas

WHEN una empresa inicia configuración
THE SYSTEM SHALL permitir cargar un plan de cuentas base y personalizarlo por empresa.

## R4 — Productos y servicios

WHEN un usuario registra un producto o servicio
THE SYSTEM SHALL asociarlo con categoría, tipo, costo, precio, impuesto aplicable configurable y cuenta contable sugerida.

## R5 — Ventas

WHEN un usuario registra una venta
THE SYSTEM SHALL guardar tercero, productos/servicios, medio de pago, impuestos configurados, estado de pago y asiento contable preliminar.

## R6 — Compras

WHEN un usuario registra una compra
THE SYSTEM SHALL guardar proveedor, productos/servicios, costo, impuestos, estado de pago y afectación de inventario si aplica.

## R7 — Gastos

WHEN un usuario registra un gasto
THE SYSTEM SHALL clasificarlo por concepto, tercero, cuenta, medio de pago, soporte y periodo.

## R8 — Bancos

WHEN un usuario registra o importa movimientos bancarios
THE SYSTEM SHALL normalizar fecha, descripción, referencia, valor, banco, cuenta y tipo de movimiento.

## R9 — Conciliación

WHEN existen ventas, compras, gastos y bancos en un periodo
THE SYSTEM SHALL proponer cruces exactos, probables y pendientes, sin aprobar diferencias automáticamente.

## R10 — Cartera

WHEN una venta queda a crédito
THE SYSTEM SHALL crear cuenta por cobrar con vencimiento, saldo y estado.

## R11 — Cuentas por pagar

WHEN una compra o gasto queda pendiente
THE SYSTEM SHALL crear cuenta por pagar con vencimiento, saldo y estado.

## R12 — Reportes financieros

WHEN un periodo tiene movimientos validados
THE SYSTEM SHALL generar estado de resultados, flujo de caja, cartera, cuentas por pagar y balance preliminar.

## R13 — Alertas tributarias

WHEN una empresa tenga responsabilidades configuradas
THE SYSTEM SHALL generar alertas por periodo, vencimiento y umbral, siempre marcando fuente y estado de validación.

## R14 — Auditoría

WHEN cualquier usuario crea, modifica, anula o aprueba información
THE SYSTEM SHALL registrar evento de auditoría.
