# Decisiones de arquitectura

## ADR-001 — Construir software contable propio

**Decisión:** el sistema será una plataforma contable propia, no una integración inicial con Siigo/Dataico/Alegra.

**Razón:** Gloria/Juan necesitan prestar servicio contable a varias personas/empresas, con control de datos, metodología propia, IA y reportes estratégicos.

**Consecuencia:** debemos construir motor contable, plan de cuentas, terceros, comprobantes, reportes y auditoría.

---

## ADR-002 — Facturación electrónica DIAN no entra como primer módulo

**Decisión:** en el MVP no se implementa emisión directa de factura electrónica DIAN.

**Razón:** es un módulo regulado, sensible y técnico. Primero se construye el núcleo contable.

**Mitigación:** dejar modelo preparado para almacenar CUFE, prefijos, numeraciones, estados y documentos electrónicos en una fase posterior.

---

## ADR-003 — Multiempresa obligatorio

Toda tabla transaccional debe tener `company_id`. Ninguna consulta financiera puede mezclar empresas por accidente.

---

## ADR-004 — Motor contable con auditoría

Todo movimiento que afecte reportes financieros debe tener:
- fuente
- usuario
- empresa
- fecha
- periodo
- comprobante
- cuenta
- tercero
- valor débito/crédito o naturaleza equivalente
- auditoría

---

## ADR-005 — IA asistida, no autónoma

La IA sugiere clasificación y explica diferencias. La aprobación queda en usuario humano.

---

## ADR-006 — Stack tecnológico del MVP

**Decisión:** el sistema se construye como SaaS multi-cliente con:

- **Frontend:** Next.js, desplegado en **Vercel**.
- **Backend del motor contable:** **Python + FastAPI**, desplegado como contenedor en Railway / Fly.io / Cloud Run.
- **Datos, autenticación y almacenamiento:** **Supabase** (PostgreSQL gestionado + Auth + Row-Level Security + Storage).

**Razón:**
- PostgreSQL ofrece `NUMERIC` exacto para dinero y RLS para aislamiento multiempresa fuerte.
- Python/FastAPI es productivo para reglas contables, importación de Excel/CSV (`openpyxl`/`pandas`) y reportes.
- Vercel es adecuado para el frontend; el motor contable NO va en serverless porque tiene transacciones largas, cierre de periodo, importaciones por lote y reportes.
- Supabase aporta Auth, Storage (soportes, archivos importados) y RLS sin construirlos desde cero.

**Consecuencia / regla:** el **backend FastAPI es el único autorizado a escribir el libro contable** (asientos, cierre, anulaciones). El frontend NO escribe asientos directamente contra la API automática de Supabase. RLS es la red de seguridad, no la única defensa.

---

## ADR-007 — Manejo de dinero

**Decisión:**
- Toda cifra monetaria se almacena en PostgreSQL como `NUMERIC` (precisión exacta) y se maneja en Python con `Decimal`. Nunca `float`.
- En contratos de datos JSON el dinero viaja como **string decimal** (ya aplicado en `data_contracts/movimiento_contable.schema.json`).
- Moneda única del MVP: **COP**. Se deja `currency` en el modelo para futuro, pero el MVP asume COP.
- Reglas de redondeo (IVA, retenciones, totales) deben definirse explícitamente en `design.md` y aplicarse en un único lugar del motor.

**Razón:** evitar errores de centavos y descuadres no auditables.

---

## ADR-008 — Aislamiento multiempresa (multitenant)

**Decisión:** el aislamiento entre empresas se garantiza en **dos capas**:

1. **Base de datos:** RLS de PostgreSQL/Supabase. Toda tabla transaccional lleva `company_id` y una policy que filtra por la empresa activa del usuario autenticado.
2. **Aplicación:** el backend FastAPI fuerza el `company_id` en cada consulta y escritura; nunca lo recibe como dato libre del cliente sin validar pertenencia.

**Criterio de aceptación transversal:** debe existir una prueba automatizada que demuestre que un usuario de la empresa A no puede leer ni escribir datos de la empresa B, incluso ante un bug en el código de aplicación.

**Razón:** la fuga de datos entre clientes es el riesgo #1 de un contable multiempresa.

---

## ADR-009 — Cierre y bloqueo de periodo

**Decisión:**
- Cada empresa maneja periodos contables con estado: `abierto` / `cerrado`.
- Un periodo `cerrado` **bloquea** creación, edición y anulación de movimientos con fecha en ese periodo.
- Toda corrección sobre un periodo cerrado exige **reapertura justificada** (motivo, usuario, fecha) y queda en auditoría.

**Razón:** sin bloqueo, editar un mes ya reportado descuadra históricos. Lo exige CLAUDE.md (toda corrección retroactiva con justificación).

---

## ADR-010 — Parámetros tributarios versionados por vigencia

**Decisión:**
- Ningún tope, base, tarifa, UVT o fecha del calendario DIAN se quema en código.
- Se almacenan en tablas **versionadas por vigencia** (`vigente_desde`, `vigente_hasta`, `fuente`, `estado_validacion`).
- Toda regla tributaria debe tener fuente oficial y marca de validación humana antes de usarse en producción.

**Razón:** CLAUDE.md prohíbe quemar topes y exige fuente para toda regla DIAN; los valores (UVT, calendario por último dígito de NIT, IVA bimestral/cuatrimestral) cambian por vigencia.
