# Requirements — MVP Software Contable Propio

> Formato: cada requisito tiene enunciado EARS + **Criterios de aceptación** verificables.
> Regla SDD: cada tarea de `tasks.md` debe referenciar uno de estos IDs.
> Las reglas tributarias citan **Fuente** y nunca se queman en código (ver ADR-010).

## Supuestos del MVP

- Moneda única: **COP** (ADR-007).
- SaaS multi-cliente; aislamiento por empresa obligatorio (ADR-008).
- NO incluye: facturación electrónica DIAN, nómina electrónica, documento soporte, POS, exógena (ver diagnóstico). Solo se dejan campos preparados donde aplique.

---

## R1 — Multiempresa

WHEN un administrador registra una empresa
THE SYSTEM SHALL almacenar datos básicos, responsabilidades configurables, régimen, NIT, dígito de verificación, ciudad, actividad y estado.

**Criterios de aceptación:**
- AC1.1 No se puede guardar una empresa sin NIT y razón social.
- AC1.2 El sistema calcula y valida el dígito de verificación del NIT según el algoritmo oficial DIAN; rechaza un DV inconsistente. *(Fuente: algoritmo DV DIAN, pendiente de citar URL vigente.)*
- AC1.3 Una empresa puede tener N responsabilidades tributarias asociadas (R13).
- AC1.4 El estado de la empresa (activa/inactiva) controla si admite nuevos movimientos.

## R2 — Terceros

WHEN un usuario registra un tercero
THE SYSTEM SHALL clasificarlo como cliente, proveedor, empleado, banco u otro, asociado a una empresa.

**Criterios de aceptación:**
- AC2.1 Un tercero pertenece a exactamente una empresa (`company_id`) y no es visible desde otra (ADR-008).
- AC2.2 Un tercero puede tener uno o varios roles simultáneos (p. ej. cliente y proveedor).
- AC2.3 Tipo y número de documento son obligatorios; no se permiten duplicados de documento dentro de la misma empresa.

## R3 — Plan de cuentas

WHEN una empresa inicia configuración
THE SYSTEM SHALL permitir cargar un plan de cuentas base y personalizarlo por empresa.

**Criterios de aceptación:**
- AC3.1 Al crear una empresa se puede sembrar el plan de cuentas base (`schemas/catalogo_cuentas_base.yaml`) sin afectar el de otras empresas.
- AC3.2 Cada cuenta tiene código, nombre, naturaleza (débito/crédito), tipo (activo/pasivo/patrimonio/ingreso/costo/gasto) y si admite movimiento (cuenta de detalle vs cuenta mayor).
- AC3.3 No se puede registrar un asiento contra una cuenta mayor (solo de detalle).
- AC3.4 No se puede eliminar una cuenta con movimientos; solo inactivar.

## R4 — Productos y servicios

WHEN un usuario registra un producto o servicio
THE SYSTEM SHALL asociarlo con categoría, tipo, costo, precio, impuesto aplicable configurable y cuenta contable sugerida.

**Criterios de aceptación:**
- AC4.1 Distingue producto (inventariable) de servicio (no inventariable).
- AC4.2 El impuesto aplicable es configurable (no quemado); puede ser exento/excluido/gravado a tarifa parametrizada (R13).
- AC4.3 Permite sugerir cuenta de ingreso, cuenta de costo y cuenta de inventario (si aplica).

## R5 — Ventas

WHEN un usuario registra una venta
THE SYSTEM SHALL guardar tercero, productos/servicios, medio de pago, impuestos configurados, estado de pago y asiento contable preliminar.

**Criterios de aceptación:**
- AC5.1 El total de la venta = suma de líneas + impuestos − descuentos, calculado con `Decimal` y reglas de redondeo definidas en `design.md`.
- AC5.2 Genera un `JournalEntry` preliminar en estado `draft` que cumple partida doble (R17 motor).
- AC5.3 Si el estado de pago es a crédito, crea una cuenta por cobrar (R10).
- AC5.4 No permite registrar una venta en un periodo cerrado (R15).

## R6 — Compras

WHEN un usuario registra una compra
THE SYSTEM SHALL guardar proveedor, productos/servicios, costo, impuestos, estado de pago y afectación de inventario si aplica.

**Criterios de aceptación:**
- AC6.1 Genera asiento preliminar `draft` balanceado.
- AC6.2 Si el producto es inventariable, afecta inventario según método de costeo definido en `design.md` (promedio para el MVP, salvo decisión contraria de la contadora).
- AC6.3 Si queda pendiente de pago, crea cuenta por pagar (R11).
- AC6.4 Registra retenciones aplicables como líneas del asiento, con tarifa parametrizada (R13).

## R7 — Gastos

WHEN un usuario registra un gasto
THE SYSTEM SHALL clasificarlo por concepto, tercero, cuenta, medio de pago, soporte y periodo.

**Criterios de aceptación:**
- AC7.1 Genera asiento preliminar `draft` balanceado.
- AC7.2 Permite adjuntar soporte (archivo en Storage) y guarda su referencia.
- AC7.3 Si queda pendiente de pago, crea cuenta por pagar (R11).

## R8 — Bancos

WHEN un usuario registra o importa movimientos bancarios
THE SYSTEM SHALL normalizar fecha, descripción, referencia, valor, banco, cuenta y tipo de movimiento.

**Criterios de aceptación:**
- AC8.1 Cada movimiento pertenece a una cuenta bancaria de una empresa.
- AC8.2 La importación normaliza fecha y signo (ingreso/egreso) y deja el movimiento en estado conciliable.
- AC8.3 La importación cumple R16 (hash, lote, usuario, resultado de validación).

## R9 — Conciliación

WHEN existen ventas, compras, gastos y bancos en un periodo
THE SYSTEM SHALL proponer cruces exactos, probables y pendientes, sin aprobar diferencias automáticamente.

**Criterios de aceptación:**
- AC9.1 Cruce **exacto**: coincide monto + fecha (dentro de tolerancia definida) + referencia → estado `suggested`.
- AC9.2 El usuario confirma manualmente; el sistema nunca pasa a `matched` automáticamente una diferencia.
- AC9.3 Reporte de pendientes lista movimientos bancarios sin cruzar y documentos sin pago asociado.
- AC9.4 Estados: `unmatched`, `suggested`, `matched`, `manually_matched`, `justified`, `rejected`.

## R10 — Cartera (cuentas por cobrar)

WHEN una venta queda a crédito
THE SYSTEM SHALL crear cuenta por cobrar con vencimiento, saldo y estado.

**Criterios de aceptación:**
- AC10.1 La CxC nace con saldo = total a crédito y estado `pendiente`.
- AC10.2 Admite **abonos parciales** (R18); el saldo se recalcula y el estado pasa a `parcial` o `pagada`.
- AC10.3 Reporte de cartera por edades (corriente, 1-30, 31-60, 61-90, +90).

## R11 — Cuentas por pagar

WHEN una compra o gasto queda pendiente
THE SYSTEM SHALL crear cuenta por pagar con vencimiento, saldo y estado.

**Criterios de aceptación:**
- AC11.1 La CxP nace con saldo = total pendiente y estado `pendiente`.
- AC11.2 Admite abonos parciales (R18); recalcula saldo y estado.
- AC11.3 Reporte de CxP por vencimiento.

## R12 — Reportes financieros

WHEN un periodo tiene movimientos validados
THE SYSTEM SHALL generar estado de resultados, flujo de caja, cartera, cuentas por pagar y balance preliminar.

**Criterios de aceptación:**
- AC12.1 Los reportes se calculan solo sobre asientos en estado `validated`/`approved` (no `draft` ni `voided`).
- AC12.2 El balance preliminar cuadra: Σactivos = Σpasivos + Σpatrimonio.
- AC12.3 Cada reporte indica empresa, periodo y fecha de generación.
- AC12.4 Reporte ejecutivo para el dueño: ingresos, costos, gastos, utilidad, CxC, CxP, caja.

## R13 — Alertas tributarias

WHEN una empresa tenga responsabilidades configuradas
THE SYSTEM SHALL generar alertas por periodo, vencimiento y umbral, siempre marcando fuente y estado de validación.

**Criterios de aceptación:**
- AC13.1 Topes, tarifas, UVT y fechas provienen de tablas versionadas por vigencia (ADR-010), nunca quemadas.
- AC13.2 Cada alerta muestra `fuente` y `estado_validacion`; una regla sin validación humana se marca como tal y no se presenta como obligación confirmada.
- AC13.3 El vencimiento del calendario DIAN se resuelve por último dígito del NIT y responsabilidad. *(Fuente: calendario tributario DIAN vigente, pendiente de citar.)*

## R14 — Auditoría

WHEN cualquier usuario crea, modifica, anula o aprueba información
THE SYSTEM SHALL registrar evento de auditoría.

**Criterios de aceptación:**
- AC14.1 Cada evento guarda: empresa, usuario, acción, entidad, id, valores antes/después, fecha/hora, origen.
- AC14.2 El log de auditoría es **inmutable** (sin update/delete desde la aplicación).
- AC14.3 Toda corrección retroactiva registra justificación (R15).

## R15 — Cierre y bloqueo de periodo *(nuevo)*

WHEN un periodo contable se marca como cerrado
THE SYSTEM SHALL impedir crear, editar o anular movimientos con fecha en ese periodo, salvo reapertura justificada.

**Criterios de aceptación:**
- AC15.1 Un periodo tiene estado `abierto`/`cerrado` por empresa.
- AC15.2 Intentar registrar/editar/anular en periodo cerrado retorna error y no modifica datos.
- AC15.3 La reapertura exige motivo y queda en auditoría (R14).

## R16 — Usuarios, roles y permisos (RBAC) *(nuevo)*

WHEN se asigna un usuario a una empresa
THE SYSTEM SHALL controlar sus acciones según roles, separando registrar de aprobar/anular.

**Criterios de aceptación:**
- AC16.1 Un usuario puede tener acceso a una o varias empresas, con rol por empresa.
- AC16.2 El permiso de aprobar/anular es distinto del de registrar (control interno, design.md).
- AC16.3 Roles mínimos del MVP: administrador, contador, asistente, solo-lectura.

## R17 — Importación masiva Excel/CSV *(nuevo)*

WHEN un usuario importa un archivo Excel/CSV
THE SYSTEM SHALL validar, registrar lote y resultado, y no cargar datos de una empresa en otra.

**Criterios de aceptación:**
- AC17.1 Cada importación guarda hash del archivo, lote, usuario, fecha y resultado de validación (CLAUDE.md).
- AC17.2 Filas inválidas se rechazan con motivo; las válidas se cargan; el resultado es consultable.
- AC17.3 El destino siempre lleva el `company_id` activo; nunca se infiere del archivo sin validar.

## R18 — Pagos y abonos *(nuevo)*

WHEN un usuario registra un pago sobre una CxC o CxP
THE SYSTEM SHALL aplicar el valor al saldo, permitir abonos parciales y generar su asiento.

**Criterios de aceptación:**
- AC18.1 Un pago puede ser total o parcial; el saldo nunca queda negativo.
- AC18.2 Un pago genera asiento balanceado y, si aplica, afecta el movimiento bancario asociado (R9).
- AC18.3 El historial de abonos de cada CxC/CxP es consultable.

---

## R-Motor (transversal a R5–R7, R18) — Partida doble

WHEN se genera o valida cualquier asiento contable
THE SYSTEM SHALL garantizar partida doble antes de pasar de `draft` a `validated`.

**Criterios de aceptación:**
- ACM.1 Σdébitos = Σcréditos exactos (con `Decimal`); de lo contrario el asiento no puede validarse.
- ACM.2 Cada línea tiene débito o crédito (no ambos > 0) y cuenta de detalle válida.
- ACM.3 El asiento referencia su origen (`source_type`, `source_id`) y periodo.
- ACM.4 Estados: `draft` → `validated` → `approved`; `voided` solo por usuario con permiso (R16) y con auditoría (R14).
