# Fractik: Template 07 - Test (por tipo)

> **Fecha:** 2026-04-01
> **Nivel:** 07 de 08 en el framework de producto
> **Propósito:** Templates específicos para cada tipo de test.

---

## Template U: Unit Test

```markdown
# T-{specId}-U{nn}: {Título}

> **Tipo:** Unit
> **Spec:** {spec ID y título}
> **Categoría:** happy | error | edge
> **Status:** defined | passing | failing | skipped | blocked

## Qué valida

{Una oración: qué propiedad o comportamiento aislado se está testeando.}

## Setup

{Cómo preparar el test. Mocks, fixtures, estado inicial.}

## Ejecución

```typescript
// Pseudocódigo o código real del test
test("{descripción}", async () => {
  // arrange
  // act
  // assert
});
```

## Resultado esperado

{Qué debe pasar para que el test sea "passing".}
```

### Ejemplo: T-BE007-U01

```markdown
# T-BE007-U01: Cross-org denegado en mutations

> **Tipo:** Unit
> **Spec:** BE-007 (CRUD mutations specs)
> **Categoría:** edge
> **Status:** defined

## Qué valida

Que las mutations de specs rechazan acceso a registros de otra organización
retornando "Not found" sin revelar existencia.

## Setup

- Crear spec "target" en org-B con orgId="org-B"
- Mock getAuthUser() para retornar orgId="org-A"

## Ejecución

```typescript
test("specs.update rejects cross-org access", async () => {
  const specInOrgB = await createSpec({ orgId: "org-B", title: "secret" });
  mockAuth({ orgId: "org-A" });

  await expect(
    specs.update({ specId: specInOrgB._id, title: "hacked" })
  ).rejects.toThrow("Not found");

  // Verificar que no se modificó
  const unchanged = await getSpec(specInOrgB._id);
  expect(unchanged.title).toBe("secret");
});
```

## Resultado esperado

- Throw "Not found" (no "Unauthorized")
- Datos originales sin modificar
```

---

## Template I: Integration Test

```markdown
# T-{specId}-I{nn}: {Título}

> **Tipo:** Integration
> **Spec:** {spec ID y título}
> **Categoría:** happy | error | edge
> **Status:** defined | passing | failing | skipped | blocked

## Qué valida

{Qué flujo end-to-end se está testeando.}

## Precondiciones

{Estado del sistema antes del test.
Datos que deben existir, usuario loggeado, página inicial.}

## Steps

| # | Acción | Resultado esperado |
|---|---|---|
| 1 | {qué hace el usuario o sistema} | {qué debe suceder} |
| 2 | ... | ... |

## Notas

{Edge cases, timing, datos específicos.}
```

### Ejemplo: T-BE007-I01

```markdown
# T-BE007-I01: Crear spec con campos válidos

> **Tipo:** Integration
> **Spec:** BE-007 (CRUD mutations specs)
> **Categoría:** happy
> **Status:** defined

## Qué valida

Que el flujo completo de creación de spec funciona: UI → mutation → DB → UI actualizada.

## Precondiciones

- Usuario autenticado en org-A
- Feature "Auth module" existe con 0 specs

## Steps

| # | Acción | Resultado esperado |
|---|---|---|
| 1 | Navegar a feature detail view de "Auth module" | Sección specs visible, vacía, botón "Agregar spec" |
| 2 | Click "Agregar spec" | Form aparece con campos: título, contenido, notas, constraints |
| 3 | Título: "Auth middleware", contenido: markdown con code block | Campos aceptan texto |
| 4 | Click "Guardar" | Form cierra, spec en lista con status "draft", toast de éxito |
| 5 | Recargar la página | Spec persiste con todos los campos correctos |
```

---

## Template E: E2E Test

```markdown
# T-{specId}-E{nn}: {Título}

> **Tipo:** E2E
> **Spec:** {spec ID y título}
> **Categoría:** happy | error | edge
> **Status:** defined | passing | failing | skipped | blocked
> **Tool:** Playwright | Cypress | otro

## Qué valida

{Qué escenario de usuario completo se está testeando en browser real.}

## Precondiciones

{Estado de la app, datos seed, usuario de test.}

## Script

```typescript
test("{descripción}", async ({ page }) => {
  // navegación
  // interacciones
  // assertions
});
```

## Resultado esperado

{Qué debe verse en el browser al final del test.}
```

### Ejemplo: T-FE011-E01

```markdown
# T-FE011-E01: Navegación completa del árbol

> **Tipo:** E2E
> **Spec:** FE-011 (Tree view navigation)
> **Categoría:** happy
> **Status:** defined
> **Tool:** Playwright

## Qué valida

Que un usuario puede navegar la jerarquía completa del proyecto usando
el árbol visual: expandir capabilities, ver features, navegar a detail view.

## Precondiciones

- Proyecto "test-project" con 2 capabilities, 3 features, 2 specs
- Usuario autenticado

## Script

```typescript
test("navigate full hierarchy", async ({ page }) => {
  await page.goto("/projects/test-project");
  await expect(page.getByText("Capability 1")).toBeVisible();

  // Expand capability
  await page.getByText("Capability 1").click();
  await expect(page.getByText("Feature 1.1")).toBeVisible();

  // Navigate to feature detail
  await page.getByText("Feature 1.1").click();
  await expect(page).toHaveURL(/features/);
  await expect(page.getByText("Specs")).toBeVisible();

  // Breadcrumb shows full path
  await expect(page.getByRole("navigation")).toContainText("test-project");
  await expect(page.getByRole("navigation")).toContainText("Capability 1");
});
```

## Resultado esperado

- Árbol renderiza todos los niveles
- Expand/collapse funciona
- Navegación a detail view funciona
- Breadcrumb refleja la ruta
```

---

## Template M: Manual Test

```markdown
# T-{specId}-M{nn}: {Título}

> **Tipo:** Manual
> **Spec:** {spec ID y título}
> **Categoría:** happy | error | edge
> **Status:** defined | passing | failing | skipped | blocked

## Qué valida

{Qué aspecto visual o de UX se está validando que no se puede automatizar.}

## Precondiciones

{Setup necesario.}

## Procedimiento

| # | Acción | Verificar |
|---|---|---|
| 1 | {hacer} | {observar} |

## Criterio pass/fail

{Cuándo se considera que pasa vs falla. Lo más objetivo posible
dentro de lo subjetivo.}
```

### Ejemplo: T-FE009-M01

```markdown
# T-FE009-M01: Syntax highlighting en code blocks

> **Tipo:** Manual
> **Spec:** FE-009 (Spec editor)
> **Categoría:** happy
> **Status:** defined

## Qué valida

Que los code blocks dentro del markdown de un spec se renderizan con
syntax highlighting correcto (colores para keywords, strings, comments).

## Precondiciones

- Spec existente con contenido que incluye code blocks en TypeScript, Python y JSON

## Procedimiento

| # | Acción | Verificar |
|---|---|---|
| 1 | Expandir spec card | Contenido markdown renderizado |
| 2 | Localizar code block TypeScript | Keywords (const, async, function) tienen color diferente al texto |
| 3 | Localizar code block Python | Keywords (def, import, class) tienen color diferente |
| 4 | Localizar code block JSON | Keys y values tienen colores diferentes |
| 5 | Cambiar a dark mode | Los colores de highlighting se adaptan al fondo oscuro |

## Criterio pass/fail

- Pass: al menos 3 lenguajes se renderizan con colores diferenciados para keywords vs strings vs comments
- Fail: code blocks se muestran como texto plano sin color, o los colores son ilegibles en dark mode
```

---

## Regla de distribución por spec

Para un spec típico, la cobertura mínima es:
- 1-2 happy path (integration)
- 1 error case (integration o unit)
- 0-1 edge case (unit)
- 0-1 manual (solo si hay validación visual)

No sobre-testear. Un test que no protege contra un bug real no vale el costo de mantenerlo.
