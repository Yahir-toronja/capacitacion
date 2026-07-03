# Fractik: Template 04 - Spec Inventory

> **Fecha:** 2026-04-01
> **Nivel:** 04 de 08 en el framework de producto
> **Propósito:** Inventario maestro de todos los specs del proyecto, alineados a los requerimientos (capabilities, features, ACs), clasificados por tipo.

---

## Template

```markdown
# Spec Inventory: {Nombre del Producto}

> **ID:** SPECS-{slug}
> **Versión:** {n}
> **Fecha:** {YYYY-MM-DD}
> **Requirements padre:** REQ-{slug}
> **Architecture padre:** ARCH-{slug}

---

## Tipos de Spec

| Tipo | Prefijo | Qué define | Template |
|---|---|---|---|
| Non-functional | NF- | Performance, seguridad, accesibilidad, infraestructura. Alineado al Architecture. | Template NF |
| Backend | BE- | Schema, API functions, lógica de negocio, validaciones server-side. | Template BE |
| Frontend | FE- | Componentes UI, rutas, interacciones, layout, responsive. | Template FE |
| Data | DA- | Modelo de datos, migraciones, índices, seeds, integridad referencial. | Template DA |

## Matriz de trazabilidad

{Tabla maestra que alinea cada spec con su feature, tipo, status
y los ACs que cubre.}

| Spec ID | Título | Tipo | Feature | ACs cubiertos | Status |
|---|---|---|---|---|---|
| {tipo}-{n} | {título} | NF/BE/FE/DA | F-{n}.{m} | AC1, AC3, AC5 | draft/reviewed/approved/implemented |

## Cobertura por Feature

{Para cada feature, mostrar qué specs lo cubren y qué ACs
quedan sin spec. Un AC sin spec es un gap.}

### F-{n}.{m}: {nombre}

| AC | Spec(s) | Cubierto |
|---|---|---|
| AC1: {texto} | {spec ID} | ✅ / ⬜ |
| AC2: {texto} | {spec ID} | ✅ / ⬜ |

## Resumen

| Tipo | Total | Draft | Reviewed | Approved | Implemented |
|---|---|---|---|---|---|
| Non-functional | {n} | {n} | {n} | {n} | {n} |
| Backend | {n} | {n} | {n} | {n} | {n} |
| Frontend | {n} | {n} | {n} | {n} | {n} |
| Data | {n} | {n} | {n} | {n} | {n} |
| **Total** | **{n}** | **{n}** | **{n}** | **{n}** | **{n}** |
```

---

## Checklist de completitud

- [ ] Cada feature del Product Requirements tiene al menos 1 spec
- [ ] Cada AC de cada feature está cubierto por al menos 1 spec
- [ ] No hay ACs sin spec (gaps de cobertura = 0)
- [ ] Cada spec tiene tipo asignado (NF/BE/FE/DA)
- [ ] Cada spec tiene status
- [ ] Matriz de trazabilidad completa
- [ ] Resumen cuantitativo por tipo y status

---

## Ejemplo: Fractik (Fase 1, parcial)

```markdown
# Spec Inventory: Fractik

> **ID:** SPECS-fractik
> **Versión:** 1
> **Fecha:** 2026-04-01
> **Requirements padre:** REQ-fractik
> **Architecture padre:** ARCH-fractik

---

## Tipos de Spec

| Tipo | Prefijo | Qué define | Template |
|---|---|---|---|
| Non-functional | NF- | Auth patterns, multi-tenancy rules, rate limiting, accesibilidad | Template NF |
| Backend | BE- | Convex schema, queries, mutations, HTTP Actions | Template BE |
| Frontend | FE- | Componentes React, rutas App Router, layout, responsive | Template FE |
| Data | DA- | Tablas Convex, índices, relaciones, reglas de integridad | Template DA |

## Matriz de trazabilidad

| Spec ID | Título | Tipo | Feature | ACs cubiertos | Status |
|---|---|---|---|---|---|
| NF-001 | Auth pattern con Clerk | NF | F-10.1 | AC1-AC6 | approved |
| NF-002 | Multi-tenancy por orgId | NF | F-10.2 | AC1-AC5 | approved |
| NF-003 | Rate limiting en HTTP Actions | NF | F-8.1 | AC6 | draft |
| DA-001 | Schema de projects | DA | F-1.1 | AC1-AC4 | approved |
| DA-002 | Schema de capabilities | DA | F-2.1 | AC1-AC3, AC7 | approved |
| DA-003 | Schema de features | DA | F-2.2 | AC1-AC3, AC6 | approved |
| DA-004 | Schema de specs | DA | F-2.4 | AC1-AC3 | approved |
| DA-005 | Schema de tests | DA | F-2.5 | AC1-AC4 | approved |
| DA-006 | Schema de userStories | DA | F-2.3 | AC1-AC3 | approved |
| DA-007 | Schema de visionVersions | DA | F-1.3 | AC2-AC4 | approved |
| DA-008 | Schema de apiKeys | DA | F-8.10 | AC1-AC3 | approved |
| BE-001 | CRUD mutations projects | BE | F-1.1 | AC1, AC2, AC5, AC6 | approved |
| BE-002 | Query dashboard metrics | BE | F-1.2 | AC1-AC4 | draft |
| BE-003 | Vision versioning mutations | BE | F-1.3 | AC2-AC6 | draft |
| BE-004 | CRUD mutations capabilities | BE | F-2.1 | AC1-AC7 | approved |
| BE-005 | CRUD mutations features | BE | F-2.2 | AC1-AC7 | approved |
| BE-006 | CRUD mutations userStories | BE | F-2.3 | AC1-AC4 | approved |
| BE-007 | CRUD mutations specs | BE | F-2.4 | AC1-AC3, AC8, AC9 | approved |
| BE-008 | CRUD mutations tests | BE | F-2.5 | AC1-AC6 | approved |
| BE-009 | Gap detection queries | BE | F-3.1 | AC1-AC7 | draft |
| BE-010 | Coverage aggregation query | BE | F-3.2 | AC1-AC5 | draft |
| BE-011 | Readiness computation query | BE | F-3.3 | AC1-AC4 | draft |
| BE-012 | HTTP Actions read endpoints | BE | F-8.1 | AC1-AC5, AC7 | draft |
| BE-013 | API key management | BE | F-8.10 | AC1-AC6 | draft |
| FE-001 | Navigation shell | FE | F-10.3 | AC1-AC6 | approved |
| FE-002 | Layout base + theming | FE | F-10.4 | AC1-AC6 | approved |
| FE-003 | Project creation flow | FE | F-1.1 | AC3-AC6 | draft |
| FE-004 | Dashboard project cards | FE | F-1.2 | AC1-AC5 | draft |
| FE-005 | Vision editor + version timeline | FE | F-1.3 | AC1, AC4-AC6 | draft |
| FE-006 | Capability list + inline edit | FE | F-2.1 | AC4-AC6 | draft |
| FE-007 | Feature detail view | FE | F-2.2 | AC3-AC5 | draft |
| FE-008 | User story form | FE | F-2.3 | AC1-AC4 | draft |
| FE-009 | Spec editor (markdown + preview) | FE | F-2.4 | AC4-AC7 | draft |
| FE-010 | Test form (steps editor) | FE | F-2.5 | AC2, AC3, AC5 | draft |
| FE-011 | Tree view navigation | FE | F-2.6 | AC1-AC7 | draft |
| FE-012 | Drag & drop reorder | FE | F-2.7 | AC1-AC5 | draft |
| FE-013 | Gaps panel | FE | F-3.1 | AC5-AC7 | draft |
| FE-014 | Coverage dashboard bars | FE | F-3.2 | AC1-AC5 | draft |
| FE-015 | Readiness checklist UI | FE | F-3.3 | AC1-AC3 | draft |
| FE-016 | API key management page | FE | F-8.10 | AC3, AC4 | draft |

## Cobertura por Feature (ejemplo F-2.4)

### F-2.4: CRUD de Specs

| AC | Spec(s) | Cubierto |
|---|---|---|
| AC1: Crear con título y contenido markdown | DA-004, BE-007 | ✅ |
| AC2: Notas técnicas, constraints, dependencias | DA-004, BE-007 | ✅ |
| AC3: Status inicial "draft" | DA-004, BE-007 | ✅ |
| AC4: Editar inline | FE-009 | ✅ |
| AC5: Toggle edit/preview | FE-009 | ✅ |
| AC6: Code blocks con syntax highlighting | FE-009 | ✅ |
| AC7: Status badge de color | FE-009 | ✅ |
| AC8: Eliminar con cascade + confirmación | BE-007 | ✅ |
| AC9: Un feature puede tener múltiples specs | DA-004, BE-007 | ✅ |

## Resumen

| Tipo | Total | Draft | Reviewed | Approved | Implemented |
|---|---|---|---|---|---|
| Non-functional | 3 | 1 | 0 | 2 | 0 |
| Data | 8 | 0 | 0 | 8 | 0 |
| Backend | 13 | 7 | 0 | 6 | 0 |
| Frontend | 16 | 14 | 0 | 2 | 0 |
| **Total** | **40** | **22** | **0** | **18** | **0** |
```
