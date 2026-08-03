# Fractik: Template 08 - Implementation Plan-Log

> **Fecha:** 2026-04-01
> **Nivel:** 08 de 08 en el framework de producto
> **Propósito:** Documento vivo que planifica cómo se implementan los specs y trackea progreso, defectos y status a nivel de spec y test.

---

## Template

```markdown
# Implementation Plan-Log: {Nombre del Producto}

> **ID:** IMPL-{slug}
> **Versión:** {n}
> **Fecha inicio:** {YYYY-MM-DD}
> **Spec Inventory:** SPECS-{slug}
> **Test Inventory:** TESTS-{slug}

---

## Sprints

### Sprint {n}: {Nombre}

> **Objetivo:** {qué se puede demostrar al terminar}
> **Fechas:** {inicio} → {fin}
> **Status:** planning | active | completed

#### Specs planificados

| Spec | Tipo | Feature | Status | Asignado a | Notas |
|---|---|---|---|---|---|
| {id} | NF/BE/FE/DA | F-{n}.{m} | ⬜ pending / 🔄 in progress / ✅ done / ⚠️ partial / ❌ blocked | {agente/persona} | {notas} |

#### Tests planificados

| Test | Tipo | Spec | Status | Notas |
|---|---|---|---|---|
| {id} | U/I/E/M | {spec} | ⬜ pending / ✅ passing / ❌ failing / ⏭️ skipped | {notas} |

#### Dependencias

{Qué specs deben completarse antes de otros dentro de este sprint.
Diagrama ASCII de orden.}

#### Tracks paralelos

{Si hay specs independientes que pueden ejecutarse simultáneamente.}

---

## Log de implementación

{Registro cronológico de lo que pasó. Se actualiza conforme avanza
la implementación. No es un plan, es un historial.}

### {YYYY-MM-DD}

- ✅ {spec ID}: {qué se completó}
- 🔄 {spec ID}: {qué está en progreso, % estimado}
- ❌ {spec ID}: {qué falló y por qué}
- 🐛 DEF-{nnn}: {defecto descubierto} → {spec afectado}

---

## Defectos

| ID | Título | Spec afectado | Severidad | Status | Sprint |
|---|---|---|---|---|---|
| DEF-{nnn} | {descripción corta} | {spec ID} | critical/high/medium/low | open/fixed/wontfix | {sprint donde se descubrió} |

### DEF-{nnn}: {Título}

> **Severidad:** {critical | high | medium | low}
> **Spec afectado:** {ID}
> **Descubierto en:** Sprint {n}
> **Status:** open | in progress | fixed | verified | wontfix

**Descripción:** {qué falla}
**Pasos para reproducir:** {cómo reproducir}
**Resultado esperado:** {qué debería pasar}
**Resultado actual:** {qué pasa}
**Fix:** {cómo se resolvió, o por qué wontfix}

---

## Dashboard de progreso

### Por Spec

| Status | Count | % |
|---|---|---|
| ⬜ Pending | {n} | {%} |
| 🔄 In progress | {n} | {%} |
| ✅ Done | {n} | {%} |
| ⚠️ Partial | {n} | {%} |
| ❌ Blocked | {n} | {%} |
| **Total** | **{n}** | **100%** |

### Por Test

| Status | Count | % |
|---|---|---|
| ⬜ Pending | {n} | {%} |
| ✅ Passing | {n} | {%} |
| ❌ Failing | {n} | {%} |
| ⏭️ Skipped | {n} | {%} |
| **Total** | **{n}** | **100%** |

### Por Defecto

| Status | Count |
|---|---|
| 🔴 Open | {n} |
| 🟡 In progress | {n} |
| 🟢 Fixed | {n} |
| ✅ Verified | {n} |
| ⚪ Wontfix | {n} |
```

---

## Checklist de completitud

- [ ] Sprints definidos con objetivo demostrable
- [ ] Cada sprint tiene specs y tests asignados
- [ ] Dependencias entre specs del sprint identificadas
- [ ] Tracks paralelos identificados
- [ ] Log de implementación actualizado diariamente (o por sesión)
- [ ] Defectos registrados con severidad y spec afectado
- [ ] Dashboard de progreso actualizado
- [ ] Specs parciales tienen nota de qué falta

---

## Ejemplo: Fractik Fase 1

```markdown
# Implementation Plan-Log: Fractik

> **ID:** IMPL-fractik
> **Versión:** 1
> **Fecha inicio:** 2026-04-01
> **Spec Inventory:** SPECS-fractik
> **Test Inventory:** TESTS-fractik

---

## Sprints

### Sprint 1: Foundation

> **Objetivo:** App deployada con auth, org switcher, sidebar y dark mode
> **Fechas:** 2026-04-01 → 2026-04-02
> **Status:** completed

#### Specs planificados

| Spec | Tipo | Feature | Status | Asignado a | Notas |
|---|---|---|---|---|---|
| NF-001 | NF | F-10.1 | ✅ done | Claude Code | |
| NF-002 | NF | F-10.2 | ✅ done | Claude Code | |
| FE-001 | FE | F-10.3 | ✅ done | Claude Code | |
| FE-002 | FE | F-10.4 | ✅ done | Claude Code | |

#### Tests planificados

| Test | Tipo | Spec | Status | Notas |
|---|---|---|---|---|
| T-NF001-I01 | I | NF-001 | ✅ passing | |
| T-NF001-I02 | I | NF-001 | ✅ passing | |
| T-NF002-U01 | U | NF-002 | ✅ passing | |

### Sprint 2: Data Model + CRUD

> **Objetivo:** Crear proyectos, capabilities, features, specs y tests con datos persistentes
> **Fechas:** 2026-04-03 → 2026-04-07
> **Status:** active

#### Specs planificados

| Spec | Tipo | Feature | Status | Asignado a | Notas |
|---|---|---|---|---|---|
| DA-001 | DA | F-1.1 | ✅ done | Claude Code | |
| DA-002 | DA | F-2.1 | ✅ done | Claude Code | |
| DA-003 | DA | F-2.2 | ✅ done | Claude Code | |
| DA-004 | DA | F-2.4 | 🔄 in progress | Claude Code | Schema listo, falta index optimization |
| DA-005 | DA | F-2.5 | ⬜ pending | | Depende de DA-004 |
| DA-006 | DA | F-2.3 | ⬜ pending | | Paralelo con DA-004 |
| BE-001 | BE | F-1.1 | ✅ done | Claude Code | |
| BE-004 | BE | F-2.1 | ✅ done | Claude Code | |
| BE-005 | BE | F-2.2 | 🔄 in progress | Claude Code | |
| BE-007 | BE | F-2.4 | ⬜ pending | | Depende de DA-004 |
| FE-003 | FE | F-1.1 | ⬜ pending | | Depende de BE-001 |
| FE-006 | FE | F-2.1 | ⬜ pending | | Depende de BE-004 |

#### Dependencias

```
DA-001 → BE-001 → FE-003
DA-002 → BE-004 → FE-006
DA-003 → BE-005
DA-004 → BE-007          DA-006 (paralelo)
DA-005 (después de DA-004)
```

#### Tracks paralelos

- Track A: DA-001 → BE-001 → FE-003 (projects)
- Track B: DA-002 → BE-004 → FE-006 (capabilities)
- Track C: DA-003 → BE-005 (features)
- Track D: DA-004 → BE-007 (specs) || DA-006 (stories)
- Track E: DA-005 (test cases, después de DA-004)

---

## Log de implementación

### 2026-04-01

- ✅ NF-001: Auth con Clerk configurado y funcionando
- ✅ NF-002: Multi-tenancy pattern implementado con getAuthUser()
- ✅ FE-001: Sidebar con collapse/expand y org switcher
- ✅ FE-002: Layout con dark/light mode y Shadcn base
- Sprint 1 completado

### 2026-04-03

- ✅ DA-001: Schema projects con validators e índices
- ✅ DA-002: Schema capabilities
- ✅ BE-001: CRUD mutations para projects
- 🔄 DA-003: Schema features (80%, falta acceptance criteria validator)

### 2026-04-04

- ✅ DA-003: Schema features completado
- ✅ BE-004: CRUD mutations capabilities
- 🔄 BE-005: Features mutations (60%, move entre capabilities pendiente)
- 🔄 DA-004: Schema specs (90%, revisando índices)
- 🐛 DEF-001: Slug duplicado no se maneja → BE-001 afectado

---

## Defectos

| ID | Título | Spec afectado | Severidad | Status | Sprint |
|---|---|---|---|---|---|
| DEF-001 | Slug duplicado permite crear proyectos con mismo slug en misma org | BE-001 | high | open | 2 |

### DEF-001: Slug duplicado

> **Severidad:** high
> **Spec afectado:** BE-001 (CRUD mutations projects)
> **Descubierto en:** Sprint 2
> **Status:** open

**Descripción:** projects.create no valida unicidad de slug dentro de la org.
Dos proyectos pueden tener el mismo slug, causando conflicto en rutas.

**Pasos para reproducir:**
1. Crear proyecto "My Project" (slug: my-project)
2. Crear otro proyecto "My Project" (intenta slug: my-project)
3. Ambos se crean sin error

**Resultado esperado:** Segundo proyecto genera slug "my-project-2" o muestra error.
**Resultado actual:** Ambos quedan con slug "my-project".
**Fix:** Agregar check de unicidad en create mutation: query by_org_slug, si existe, append "-{n}".

---

## Dashboard de progreso

### Sprint 2 - Specs

| Status | Count | % |
|---|---|---|
| ⬜ Pending | 5 | 42% |
| 🔄 In progress | 3 | 25% |
| ✅ Done | 4 | 33% |
| ⚠️ Partial | 0 | 0% |
| ❌ Blocked | 0 | 0% |
| **Total** | **12** | **100%** |

### Sprint 2 - Tests

| Status | Count | % |
|---|---|---|
| ⬜ Pending | 8 | 73% |
| ✅ Passing | 3 | 27% |
| ❌ Failing | 0 | 0% |
| ⏭️ Skipped | 0 | 0% |
| **Total** | **11** | **100%** |

### Defectos

| Status | Count |
|---|---|
| 🔴 Open | 1 |
| 🟡 In progress | 0 |
| 🟢 Fixed | 0 |
| **Total** | **1** |
```

---

## Guía de uso

### Cuándo actualizar

- **Specs status:** cada vez que un spec cambia de estado
- **Tests status:** cada vez que un test se ejecuta
- **Log:** al final de cada sesión de trabajo o al final del día
- **Defectos:** inmediatamente al descubrir
- **Dashboard:** se puede computar de los datos anteriores

### Status de Specs

| Status | Significado |
|---|---|
| ⬜ pending | Planificado para este sprint, no iniciado |
| 🔄 in progress | Implementación en curso |
| ✅ done | Implementado y tests passing |
| ⚠️ partial | Implementación parcial (documentar qué falta) |
| ❌ blocked | No puede avanzar (documentar por qué) |

### Status de Tests

| Status | Significado |
|---|---|
| ⬜ pending | Definido pero no ejecutado |
| ✅ passing | Ejecutado y cumple resultado esperado |
| ❌ failing | Ejecutado y NO cumple resultado esperado |
| ⏭️ skipped | Deliberadamente omitido (documentar por qué) |

### Severidad de Defectos

| Severidad | Criterio |
|---|---|
| critical | Bloquea funcionalidad core, no hay workaround |
| high | Funcionalidad importante afectada, workaround posible |
| medium | Funcionalidad menor afectada, no bloquea uso |
| low | Cosmético, mejora de UX, no afecta funcionalidad |
