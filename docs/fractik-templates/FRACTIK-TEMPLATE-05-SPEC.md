# Fractik: Template 05 - Spec (por tipo)

> **Fecha:** 2026-04-01
> **Nivel:** 05 de 08 en el framework de producto
> **Propósito:** Templates específicos para cada tipo de spec. El tipo determina qué secciones son relevantes.

---

## Tipos de Spec

| Tipo | Prefijo | Cuándo usar |
|---|---|---|
| NF (Non-functional) | NF- | Performance, seguridad, accesibilidad, infraestructura. Alineado al Architecture. |
| BE (Backend) | BE- | Convex schema, queries, mutations, HTTP Actions, lógica de negocio. |
| FE (Frontend) | FE- | Componentes React, rutas App Router, layout, interacciones, responsive. |
| DA (Data) | DA- | Modelo de datos, tablas, índices, relaciones, reglas de integridad. |

---

## Template NF: Non-functional Spec

```markdown
# NF-{nnn}: {Título}

> **Tipo:** Non-functional
> **Feature:** F-{n}.{m}
> **ACs cubiertos:** {lista}
> **Status:** draft | reviewed | approved | implemented
> **Architecture ref:** ARCH-{slug} sección {n}

## Requisito

{Qué propiedad no-funcional debe cumplir el sistema.}

## Criterio de cumplimiento

{Cómo se mide. Métrica concreta, threshold.}

## Implementación

{Cómo se logra técnicamente.}

## Impacto

{Qué specs BE/FE/DA deben cumplir con esto.}

## Verificación

{Cómo se valida. Tipo de test, herramienta.}

## Tests asociados

| Test ID | Título | Tipo |
|---|---|---|
```

### Ejemplo: NF-002 Multi-tenancy por orgId

- Requisito: todo dato aislado por organización
- Criterio: 100% de queries/mutations validan orgId, cross-org retorna "Not found"
- Implementación: campo orgId en todas las tablas, helper getAuthUser(), filtrado post-fetch
- Impacto: todos los specs BE-* y DA-*
- Verificación: unit tests cross-org en cada mutation

---

## Template BE: Backend Spec

```markdown
# BE-{nnn}: {Título}

> **Tipo:** Backend
> **Feature:** F-{n}.{m}
> **ACs cubiertos:** {lista}
> **Status:** draft | reviewed | approved | implemented
> **Dependencias:** {specs DA-* requeridos}

## Qué hace

{Lógica de negocio. 2-3 oraciones.}

## Qué NO hace

{Límites explícitos.}

## Functions

### {nombre}
```typescript
// signature, args, handler, validaciones
```

## Endpoints (si aplica)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|

## Reglas de negocio

{Validaciones, constraints.}

## Tests asociados

| Test ID | Título | Tipo |
|---|---|---|
```

### Ejemplo: BE-007 CRUD mutations specs

- Functions: specs.create, specs.update, specs.updateStatus, specs.remove
- Cada function valida orgId via getAuthUser()
- specs.remove hace cascade delete de testCases
- Title requerido, status default "draft"
- Cross-org retorna "Not found"

---

## Template FE: Frontend Spec

```markdown
# FE-{nnn}: {Título}

> **Tipo:** Frontend
> **Feature:** F-{n}.{m}
> **ACs cubiertos:** {lista}
> **Status:** draft | reviewed | approved | implemented
> **Dependencias:** {specs BE-* que consume}

## Qué muestra

{Qué ve el usuario.}

## Rutas

| Ruta | Componente | Descripción |
|---|---|---|

## Componentes

```
src/components/app/{area}/
  {archivo}.tsx  → {responsabilidad}
```

## Wireframe

{ASCII wireframe del layout.}

## Comportamiento

{Interacciones y estados: loading, empty, error, populated.}

## Responsive

{Cambios en mobile vs desktop.}

## Paquetes (si aplica)

{Librerías adicionales a instalar.}

## Tests asociados

| Test ID | Título | Tipo |
|---|---|---|
```

### Ejemplo: FE-009 Spec editor (markdown + preview)

- Componentes: spec-card.tsx, spec-editor.tsx, spec-status-badge.tsx, spec-form.tsx
- Wireframe: card colapsable → expandida con preview → modo edit con textarea
- Comportamiento: toggle edit/preview sin perder contenido, status dropdown en badge
- Paquetes: react-markdown + remark-gfm + rehype-highlight
- Mobile: misma estructura, textarea height reducido

---

## Template DA: Data Spec

```markdown
# DA-{nnn}: {Título}

> **Tipo:** Data
> **Feature:** F-{n}.{m}
> **ACs cubiertos:** {lista}
> **Status:** draft | reviewed | approved | implemented

## Tabla

{Nombre y propósito.}

## Schema

```typescript
{defineTable con validators e índices}
```

## Campos

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|

## Índices

| Nombre | Campos | Uso |
|---|---|---|

## Relaciones

{Con qué tablas y cómo.}

## Reglas de integridad

{Constraints, cascades, unicidad, defaults.}

## Tests asociados

| Test ID | Título | Tipo |
|---|---|---|
```

### Ejemplo: DA-004 Schema de specs

- Tabla: `specs`, especificaciones técnicas vinculadas a features
- 11 campos incluyendo orgId, featureId, title, content (markdown), status
- Índices: by_feature (listar specs de un feature), by_org (filtrar por org)
- Relaciones: pertenece a features (N:1), tiene testCases (1:N)
- Integridad: title no vacío, status default "draft", cascade delete de testCases

---

## Checklist de completitud (por tipo)

### NF
- [ ] Requisito claro y medible
- [ ] Criterio con threshold concreto
- [ ] Implementación técnica
- [ ] Impacto en otros specs

### BE
- [ ] Functions con signatures completas
- [ ] Validaciones de negocio explícitas
- [ ] Manejo de errores
- [ ] Cross-org validation

### FE
- [ ] Wireframe ASCII
- [ ] Componentes con estructura de archivos
- [ ] Comportamiento por interacción
- [ ] Estados (loading, empty, error)
- [ ] Responsive

### DA
- [ ] Schema con validators e índices
- [ ] Campos con tipo y descripción
- [ ] Relaciones documentadas
- [ ] Reglas de integridad
