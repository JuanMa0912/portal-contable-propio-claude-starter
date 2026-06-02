# Software Contable Propio

Plataforma contable propia, multiempresa, para que un despacho contable (Gloria/Juan) lleve la
contabilidad de varias personas o empresas — inicialmente del sector motos: talleres, venta de
repuestos y servicios técnicos.

Inspirada **funcionalmente** en Siigo, Alegra y Dataico, pero **sin depender de ellos**. Esos
sistemas se usan solo como _benchmark_, nunca como integración (ver
[docs/REFERENTES_FUNCIONALES_OFICIALES.md](docs/REFERENTES_FUNCIONALES_OFICIALES.md)).

> ⚠️ La facturación electrónica DIAN, la nómina electrónica y el documento soporte **no entran en el
> MVP**. El MVP construye el **núcleo contable interno** (ver [ADR-002](docs/DECISIONES_ARQUITECTURA.md)).

---

## Qué resuelve

Que la contadora cargue o registre la información de un cliente y obtenga, por periodo:

- Ingresos, costos, gastos y utilidad
- Cuentas por cobrar y por pagar
- Movimientos bancarios conciliados y pendientes
- Alertas tributarias
- Reporte ejecutivo para el dueño

---

## Stack

| Capa | Tecnología | Despliegue |
|------|-----------|-----------|
| Frontend | Next.js | Vercel |
| Backend / motor contable | Python + FastAPI | Railway / Fly.io / Cloud Run |
| Datos · Auth · Storage | Supabase (PostgreSQL + RLS + Auth + Storage) | Supabase Cloud |

Detalle y justificación en [ADR-006 a ADR-010](docs/DECISIONES_ARQUITECTURA.md).

**Reglas de arquitectura que no cambian:**
- El **backend FastAPI es el único** autorizado a escribir el libro contable (asientos, cierre,
  anulación). El frontend nunca escribe asientos directo contra Supabase.
- **Aislamiento multiempresa** en dos capas: RLS en PostgreSQL + `company_id` forzado en backend.
- **Dinero** siempre `Decimal` / `NUMERIC`, nunca `float`. Moneda única del MVP: COP.

---

## Estructura del repositorio

```text
.
├── CLAUDE.md                     # Constitución del proyecto (reglas no negociables)
├── docs/
│   ├── SDD.md                    # Metodología Spec-Driven Development
│   ├── DECISIONES_ARQUITECTURA.md# ADRs (ADR-001 a ADR-010)
│   └── REFERENTES_FUNCIONALES_OFICIALES.md
├── specs/
│   └── 001-mvp-software-contable/
│       ├── requirements.md       # Requisitos EARS + criterios de aceptación
│       ├── design.md             # Diseño y modelo de datos
│       └── tasks.md              # Tareas trazadas a requisitos
├── schemas/
│   └── catalogo_cuentas_base.yaml# Plan de cuentas base (validar con contadora)
├── data_contracts/
│   └── movimiento_contable.schema.json
├── .stitch/DESIGN.md             # Guía de diseño UI
├── .env.example                  # Plantilla de variables (sin secretos)
└── .claude/                      # Agentes y skills de apoyo
```

---

## Desarrollo dirigido por especificación (SDD)

No se programa por ocurrencia. El flujo obligatorio (ver [docs/SDD.md](docs/SDD.md)):

```text
CLAUDE.md → requirements.md → design.md → tasks.md → implementación → pruebas → revisión contable → auditoría
```

- Cada tarea referencia un requisito.
- Cada requisito tiene criterio de aceptación.
- Cada regla tributaria cita fuente oficial (nunca se quema en código).
- Cada dato financiero lleva empresa, periodo, fuente y auditoría.

---

## Estado actual

- [x] Constitución, ADRs (stack incluido) y referentes
- [x] Requisitos del MVP con criterios de aceptación (R1–R18 + R-Motor)
- [ ] Diseño / modelo de datos detallado (`design.md`)
- [ ] Tareas trazadas a requisitos (`tasks.md`)
- [ ] Implementación (no iniciada)

**Próximos módulos del MVP (en orden):** multiempresa + usuarios → auditoría → terceros →
plan de cuentas → productos/servicios → motor contable → ventas/compras/gastos → bancos →
cartera/CxP → conciliación → reportes → importación → alertas tributarias.

---

## Reglas no negociables (resumen)

- Multiempresa desde el día 1; nunca mezclar datos entre empresas.
- No inventar normas tributarias; toda regla DIAN viene de fuente oficial vigente.
- No guardar secretos, claves DIAN, tokens ni datos bancarios en el repositorio.
- Toda operación contable deja auditoría; toda corrección retroactiva, justificación.
- La IA **asiste** (sugiere, explica, alerta); **no aprueba** contabilizaciones ni declaraciones.

Lista completa en [CLAUDE.md](CLAUDE.md).
