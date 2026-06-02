# CLAUDE.md — Software Contable Propio para Gloria/Juan

## Propósito real del proyecto

Construir un software contable propio, inspirado funcionalmente en sistemas como Siigo, Alegra y Dataico, pero sin depender de integrarlos en la primera versión.

El sistema debe permitir que Gloria/Juan lleven la contabilidad de varias personas o empresas, inicialmente clientes del sector motos, talleres, venta de repuestos y servicios técnicos.

## Aclaración crítica

- NO asumir que vamos a integrar Siigo, Dataico o Alegra.
- NO diseñar el sistema como simple capa encima de esos proveedores.
- SÍ investigarlos como referentes funcionales oficiales para entender qué módulos debe tener un software contable competitivo.
- SÍ dejar arquitectura abierta para exportar, importar o interoperar en el futuro, pero no como requisito del MVP.

## Objetivo del MVP

Crear una plataforma propia para:

1. Registrar empresas/clientes.
2. Registrar terceros.
3. Registrar productos, servicios y repuestos.
4. Registrar ventas.
5. Registrar compras.
6. Registrar gastos.
7. Registrar pagos y movimientos bancarios.
8. Llevar cuentas por cobrar y por pagar.
9. Generar comprobantes internos.
10. Clasificar movimientos por cuentas contables.
11. Generar estado de resultados preliminar.
12. Generar balance/estado de situación financiera preliminar.
13. Generar flujo de caja.
14. Alertar obligaciones y vencimientos tributarios configurados.
15. Soportar carga masiva desde Excel/CSV.
16. Mantener auditoría completa.

## Módulos de referencia observados en sistemas del mercado

Usar como benchmark, no como integración:

- Facturación electrónica.
- Contabilidad.
- Inventario.
- Compras.
- Gastos.
- Cartera.
- Bancos y conciliación.
- Cotizaciones.
- Nómina electrónica.
- Documento soporte.
- POS.
- Reportes contables.
- Importaciones masivas.
- Automatización e inteligencia artificial.

## Reglas no negociables

- No inventar normas tributarias colombianas.
- Toda regla DIAN debe venir de fuente oficial vigente.
- No quemar topes tributarios en código sin versionamiento.
- No permitir que la IA apruebe contabilizaciones automáticamente.
- No mezclar datos entre empresas.
- No guardar secretos, claves DIAN, tokens o datos bancarios en el repositorio.
- Toda operación contable debe dejar auditoría.
- Toda corrección retroactiva debe tener justificación.
- Todo archivo importado debe guardar hash, lote, usuario y resultado de validación.
- El sistema debe ser multiempresa desde el primer día.

## Arquitectura funcional

```text
Empresas / Terceros / Productos
        ↓
Ventas / Compras / Gastos / Bancos / Nómina futura
        ↓
Motor contable propio
        ↓
Libros auxiliares / Cartera / Inventario / Conciliación
        ↓
Estados financieros / Alertas / Reportes / IA asistida
```

## Rol de la IA

La IA puede:

- Sugerir clasificación contable.
- Detectar anomalías.
- Explicar descuadres.
- Generar resumen ejecutivo.
- Proponer acciones.
- Ayudar a parametrizar cuentas.

La IA no puede:

- Aprobar declaraciones.
- Cambiar libros oficiales sin autorización.
- Crear reglas tributarias sin fuente.
- Decidir obligaciones del contribuyente sin validación humana.

## Desarrollo con SDD

Cada módulo debe tener:

```text
specs/<numero>-<modulo>/
├── requirements.md
├── design.md
└── tasks.md
```

Antes de programar, Claude debe:

1. Leer este `CLAUDE.md`.
2. Leer `docs/SDD.md`.
3. Identificar huecos primero.
4. Crear o actualizar especificación.
5. Diseñar modelo de datos.
6. Crear tareas verificables.
7. Implementar solo tareas con criterios de aceptación.

## Primeros módulos del MVP

1. Multiempresa y usuarios.
2. Terceros.
3. Productos/servicios.
4. Plan de cuentas configurable.
5. Ventas.
6. Compras.
7. Gastos.
8. Bancos.
9. Conciliación.
10. Reportes financieros.
11. Alertas tributarias parametrizables.
12. Importación Excel/CSV.
13. Auditoría.

## Criterio de éxito

El sistema debe permitir que Gloria registre o cargue la información de un cliente y obtenga, por periodo:

- Ingresos.
- Costos.
- Gastos.
- Utilidad.
- Cuentas por cobrar.
- Cuentas por pagar.
- Movimientos bancarios conciliados y pendientes.
- Alertas tributarias.
- Reporte ejecutivo para el dueño.
