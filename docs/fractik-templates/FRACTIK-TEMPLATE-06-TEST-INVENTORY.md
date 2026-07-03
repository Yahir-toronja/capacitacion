# Fractik: Template 06 - Test Inventory

> **Fecha:** 2026-04-01
> **Nivel:** 06 de 08 en el framework de producto
> **Propósito:** Inventario maestro de todos los tests del proyecto, alineados a specs, clasificados por tipo.

---

## Template

```markdown
# Test Inventory: {Nombre del Producto}

> **ID:** TESTS-{slug}
> **Versión:** {n}
> **Fecha:** {YYYY-MM-DD}
> **Spec Inventory padre:** SPECS-{slug}

---

## Tipos de Test

| Tipo | Prefijo | Cuándo usar | Velocidad |
|---|---|---|---|
| Unit | U- | Lógica aislada, una function, un validator | ms |
| Integration | I- | Flujo que cruza capas (UI → backend → DB) | segundos |
| E2E | E- | Flujo completo en browser real | segundos-minutos |
| Manual | M- | Validación visual, UX subjetiva, cross-browser | minutos |

## Convención de IDs

```
T-{specId}-{tipo}{seq}

Donde:
  specId = ID del spec padre (ej: BE007, FE009, DA004)
  tipo   = U (unit), I (integration), E (e2e), M (manual)
  seq    = secuencia dentro del tipo (01, 02, 03...)

Ejemplos:
  T-BE007-U01  → primer unit test del spec BE-007
  T-FE009-I01  → primer integration test del spec FE-009
  T-DA004-U01  → primer unit test del spec DA-004
  T-NF002-M01  → primer manual test del spec NF-002
```

## Matriz de trazabilidad

| Test ID | Título | Tipo | Spec | Categoría | Status |
|---|---|---|---|---|---|
| {id} | {título} | U/I/E/M | {spec ID} | happy/error/edge | defined/passing/failing/skipped/blocked |

## Cobertura por Spec

{Para cada spec, mostrar qué tests lo cubren y qué categorías
están cubiertas. Un spec sin tests es un gap.}

### {Spec ID}: {título}

| Test | Categoría | Status |
|---|---|---|
| {test ID} | happy path | ✅ passing / ⬜ defined |

**Cobertura:** ✅ Happy path | ✅/⬜ Error cases | ✅/⬜ Edge cases

## Resumen

| Tipo | Total | Defined | Passing | Failing | Skipped | Blocked |
|---|---|---|---|---|---|---|
| Unit | {n} | {n} | {n} | {n} | {n} | {n} |
| Integration | {n} | {n} | {n} | {n} | {n} | {n} |
| E2E | {n} | {n} | {n} | {n} | {n} | {n} |
| Manual | {n} | {n} | {n} | {n} | {n} | {n} |
| **Total** | **{n}** | **{n}** | **{n}** | **{n}** | **{n}** | **{n}** |
```

---

## Checklist de completitud

- [ ] Cada spec del Spec Inventory tiene al menos 1 test
- [ ] Cada spec tiene al menos 1 happy path test
- [ ] Specs críticos (auth, data integrity) tienen error y edge cases
- [ ] Cada test tiene tipo, categoría y status
- [ ] Cobertura por spec documentada
- [ ] Resumen cuantitativo actualizado

---

## Ejemplo: Fractik (parcial)

```markdown
# Test Inventory: Fractik

> **ID:** TESTS-fractik
> **Versión:** 1
> **Fecha:** 2026-04-01
> **Spec Inventory padre:** SPECS-fractik

---

## Matriz de trazabilidad

| Test ID | Título | Tipo | Spec | Categoría | Status |
|---|---|---|---|---|---|
| T-NF001-I01 | Login con Clerk redirect | I | NF-001 | happy | defined |
| T-NF001-I02 | Ruta protegida sin session | I | NF-001 | error | defined |
| T-NF002-U01 | Cross-org query retorna Not found | U | NF-002 | edge | defined |
| T-NF002-U02 | Cross-org mutation bloqueada | U | NF-002 | edge | defined |
| T-DA004-U01 | Schema acepta campos válidos | U | DA-004 | happy | defined |
| T-DA004-U02 | Rechaza title vacío | U | DA-004 | error | defined |
| T-BE007-I01 | Crear spec con campos válidos | I | BE-007 | happy | defined |
| T-BE007-I02 | Cambiar status de spec | I | BE-007 | happy | defined |
| T-BE007-I03 | Crear spec sin título | I | BE-007 | error | defined |
| T-BE007-I04 | Eliminar spec con cascade | I | BE-007 | happy | defined |
| T-BE007-U01 | Cross-org denegado en mutations | U | BE-007 | edge | defined |
| T-FE009-I01 | Toggle edit/preview | I | FE-009 | happy | defined |
| T-FE009-M01 | Syntax highlighting en code blocks | M | FE-009 | happy | defined |
| T-FE009-M02 | Tablas markdown renderizadas | M | FE-009 | happy | defined |

## Cobertura por Spec (ejemplo)

### BE-007: CRUD mutations specs

| Test | Categoría | Status |
|---|---|---|
| T-BE007-I01 | happy path (crear) | ⬜ defined |
| T-BE007-I02 | happy path (status) | ⬜ defined |
| T-BE007-I03 | error (sin título) | ⬜ defined |
| T-BE007-I04 | happy path (delete cascade) | ⬜ defined |
| T-BE007-U01 | edge (cross-org) | ⬜ defined |

**Cobertura:** ✅ Happy path | ✅ Error cases | ✅ Edge cases

### FE-009: Spec editor

| Test | Categoría | Status |
|---|---|---|
| T-FE009-I01 | happy path (toggle) | ⬜ defined |
| T-FE009-M01 | happy path (highlighting) | ⬜ defined |
| T-FE009-M02 | happy path (tables) | ⬜ defined |

**Cobertura:** ✅ Happy path | ⬜ Error cases | ⬜ Edge cases

## Resumen

| Tipo | Total | Defined | Passing | Failing | Skipped | Blocked |
|---|---|---|---|---|---|---|
| Unit | 4 | 4 | 0 | 0 | 0 | 0 |
| Integration | 8 | 8 | 0 | 0 | 0 | 0 |
| E2E | 0 | 0 | 0 | 0 | 0 | 0 |
| Manual | 2 | 2 | 0 | 0 | 0 | 0 |
| **Total** | **14** | **14** | **0** | **0** | **0** | **0** |
```
