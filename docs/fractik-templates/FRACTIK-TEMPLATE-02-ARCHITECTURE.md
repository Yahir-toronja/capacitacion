# Fractik: Template 02 - Architecture / Design

> **Estado:** Draft v0.1
> **Fecha:** 2026-03-27
> **Propósito:** Template canónico para documentar decisiones de arquitectura y diseño técnico de un proyecto en Fractik.

---

## Template

```markdown
# Architecture: {Nombre del Producto}

> **ID:** ARCH-{slug}
> **Versión:** {n}
> **Fecha:** {YYYY-MM-DD}
> **Autor:** {nombre}
> **Status:** draft | reviewed | approved
> **Vision padre:** V-{slug}

---

## 1. Stack

{Tabla de cada componente del stack con la tecnología elegida y una razón
corta de por qué. No justificaciones genéricas ("es popular"). Razones
específicas al producto: qué problema de ESTE producto resuelve.}

| Capa | Tecnología | Por qué (para este producto) |
|---|---|---|
| {capa} | {tech} | {razón específica} |

## 2. Decisiones de Arquitectura

{Cada decisión que afecta cómo se construye el producto. Formato ADR
(Architecture Decision Record) simplificado. Solo decisiones que alguien
podría cuestionar, no obviedades.}

### AD-{n}: {Título de la decisión}

- **Contexto:** {¿Qué situación llevó a esta decisión?}
- **Decisión:** {¿Qué decidimos?}
- **Alternativas descartadas:** {¿Qué más consideramos y por qué no?}
- **Consecuencias:** {¿Qué implica esta decisión? Trade-offs.}

## 3. Patrones y Convenciones

{Reglas que todo el código del proyecto sigue. Esto se traduce directamente
al CLAUDE.md del repo. Si un agente o desarrollador tiene que preguntarse
"¿cómo nombro esto?" o "¿dónde va este archivo?", la respuesta debe estar
aquí.}

### 3.1 Estructura de proyecto

{Árbol de directorios con descripción de cada carpeta.}

### 3.2 Naming conventions

{Archivos, componentes, funciones, variables, branches, commits.}

### 3.3 Patrones de código

{Patrones recurrentes del stack: cómo se escribe un query, una mutation,
un componente, un hook, un test. Code snippets canónicos que se repiten
en todo el proyecto.}

### 3.4 Manejo de errores

{Estrategia de error handling. ¿Dónde se capturan? ¿Cómo se muestran al
usuario? ¿Cómo se loggean?}

### 3.5 Seguridad y auth

{Patrón de autenticación, autorización, multi-tenancy. Cómo se valida
en cada capa.}

## 4. Modelo de datos

{Vista general del modelo. No el schema detallado (eso va en los Specs),
sino las entidades principales, sus relaciones y las reglas de integridad.}

## 5. Integrations

{Sistemas externos con los que el producto interactúa. Para cada uno:
qué hace, cómo se conecta, qué pasa si falla.}

## 6. Ambientes y Deploy

{Cómo se despliega, cuántos ambientes hay, cómo fluye el código de dev
a producción.}

### 6.1 Ambientes

{Tabla con cada ambiente, su propósito, URL y datos.}

### 6.2 CI/CD

{Pipeline de CI/CD: qué se corre, cuándo, qué bloquea un merge.}

### 6.3 Branch strategy

{Cómo se manejan las branches, naming, protecciones.}

## 7. CLAUDE.md derivado

{Este documento genera automáticamente el CLAUDE.md del repo. La sección
aquí es la versión ejecutiva. El CLAUDE.md es la versión operativa que
el agente lee.}
```

---

## Ejemplo: Fractik

```markdown
# Architecture: Fractik

> **ID:** ARCH-fractik
> **Versión:** 1
> **Fecha:** 2026-03-27
> **Autor:** Fernando Vázquez / Claude
> **Status:** approved
> **Vision padre:** V-fractik

---

## 1. Stack

| Capa | Tecnología | Por qué (para Fractik) |
|---|---|---|
| Frontend | Next.js 15 (App Router) | SSR para landing pública, client components para UI reactiva del árbol. App Router da layouts anidados naturales para la jerarquía Project > Capability > Feature. |
| UI framework | React 19 | Estándar. Server Components para pages, Client Components para interactividad. |
| Language | TypeScript (strict) | Tipos end-to-end con Convex. strict + noUncheckedIndexedAccess previenen bugs en manejo de datos del árbol. |
| Components | Shadcn/ui (new-york) | Components copiados al repo, no dependency. Customizables sin pelear con la librería. Accesibles por default (Radix primitives). |
| Styling | Tailwind CSS | Utility-first, compatible con Shadcn. No context switching entre archivos CSS. |
| Backend/DB | Convex | Reactivo por naturaleza: cuando un spec cambia de status, el árbol y el dashboard se actualizan instantáneamente sin polling. Scheduled functions sirven como event dispatcher para Capa 2. Schema tipado end-to-end con TypeScript. |
| Auth | Clerk | Organizations resuelven multi-tenancy sin código custom. JWT template para Convex ya validado en Midas. UserButton y OrgSwitcher son componentes listos. |
| Deploy | Vercel | Integración nativa con Next.js. Preview deployments por PR. Edge network. |
| Package manager | pnpm | Más rápido que npm, workspace support nativo, strict node_modules evita phantom dependencies. |
| Agent interface | Convex HTTP Actions | Una sola capa de lógica que expone MCP Server (conversación) y CLI (ejecución). No se duplica código. |
| AI | Anthropic API | Para Fase 2 (conversación guiada). Claude genera specs, test cases, hace preguntas inteligentes. |
| VCS | GitHub | PRs, branch protection, Actions para CI. Webhooks para integración con Capa 2 (Fase 3+). |

---

## 2. Decisiones de Arquitectura

### AD-1: Convex como backend, no API REST separada

- **Contexto:** Fractik necesita reactividad (el árbol y dashboard se actualizan en tiempo real cuando cambia un status), transacciones (consistency al mover features entre capabilities), y scheduled functions (event bus para Capa 2). Podríamos usar Next.js API routes + PostgreSQL + Pusher/Ably.
- **Decisión:** Usar Convex como backend completo. Queries, mutations, actions, scheduled functions, file storage, todo en Convex.
- **Alternativas descartadas:** Next.js API routes + Prisma + PostgreSQL (requiere setup de real-time por separado, más infraestructura). Supabase (real-time limitado a tablas, no a queries computadas).
- **Consecuencias:** Vendor dependency en Convex. Limitaciones de Convex (no SQL joins nativos, query limitations). A favor: cero infraestructura de backend que mantener, TypeScript end-to-end, reactividad gratis.

### AD-2: Agent Interface via HTTP Actions, no API separada

- **Contexto:** Fractik necesita ser consultable por agentes via MCP (Claude.ai) y CLI (Claude Code). Podríamos crear un API REST separado o usar Convex HTTP Actions.
- **Decisión:** Convex HTTP Actions son la API. MCP Server y CLI son adaptadores delgados sobre esas mismas actions.
- **Alternativas descartadas:** API REST en Next.js API routes (duplicaría lógica entre Convex functions y API routes). GraphQL (overhead de schema definition sin beneficio claro para este caso de uso).
- **Consecuencias:** Una sola fuente de verdad para la lógica. MCP y CLI no pueden divergir. Limitación: HTTP Actions de Convex no soportan streaming nativo (no es problema para Fase 1, evaluar en Fase 2 para chat).

### AD-3: Multi-tenancy via Clerk Organizations, no custom

- **Contexto:** Fractik es multi-tenant (cada organización ve solo sus datos). Podríamos implementar multi-tenancy con un campo orgId manual o usar Clerk Organizations.
- **Decisión:** Clerk Organizations. orgId viene en el JWT token de Clerk, se valida en cada Convex function via getAuthUser().
- **Alternativas descartadas:** Custom multi-tenancy (más flexible pero requiere UI de gestión de orgs, invitaciones, roles).
- **Consecuencias:** Dependencia en Clerk para toda la lógica de organizaciones. A favor: UI lista (OrgSwitcher, invitaciones, roles). En contra: si Clerk cambia pricing o features, migrar es costoso.

### AD-4: orgId en cada tabla, no schema por tenant

- **Contexto:** Hay dos modelos de multi-tenancy en Convex: (A) campo orgId en cada tabla con índice by_org, o (B) un Convex deployment separado por tenant.
- **Decisión:** Opción A. Campo orgId en cada tabla, índice by_org, validación en cada function.
- **Alternativas descartadas:** Deployment por tenant (overkill para uso interno, complicaría MCP y CLI).
- **Consecuencias:** Toda query y mutation debe filtrar por orgId. El helper getAuthUser() centraliza esto. Riesgo: un bug que olvide filtrar expone datos cross-org. Mitigación: el pattern es consistente y testeable.

### AD-5: Markdown editor simple (textarea + preview), no WYSIWYG

- **Contexto:** Los specs contienen markdown con code blocks, tablas y listas. Podríamos usar un editor WYSIWYG (Tiptap, ProseMirror) o un textarea simple con preview.
- **Decisión:** Textarea con toggle edit/preview usando react-markdown. Evolucionar a WYSIWYG solo si la demanda lo justifica.
- **Alternativas descartadas:** Tiptap (complejo de configurar, heavy dependency, difícil de mantener custom extensions). Milkdown (menos maduro).
- **Consecuencias:** UX menos pulida que un WYSIWYG. A favor: implementación en horas, no días. El contenido es markdown estándar, migrable a cualquier editor futuro. Los agentes (Claude Code) generan markdown naturalmente.

### AD-6: WorkUnit granularity = spec individual con test cases

- **Contexto:** ¿Qué tan grande es la unidad de trabajo que se despacha a un agente? Opciones: un feature completo, un spec individual, o algo más fino (un test case).
- **Decisión:** Un spec con sus test cases es la unidad atómica. Si el overhead de preparar el ambiente (branch, worktree, contexto) es mayor que el tiempo de ejecución, se agrupan múltiples specs del mismo feature.
- **Alternativas descartadas:** Feature completo (demasiado grande, el agente pierde foco). Test case individual (demasiado pequeño, overhead de setup domina).
- **Consecuencias:** Se necesitan métricas de setup_duration vs execution_duration para calibrar. Campos en WorkUnit para medir ambos. La calibración es un feature de Fase 5.

### AD-7: CLI como paquete npm (@fractik/cli), no binario

- **Contexto:** El CLI necesita distribuirse a desarrolladores y agentes. Opciones: paquete npm global, binario compilado (pkg/nexe), o script descargable.
- **Decisión:** Paquete npm. `npm install -g @fractik/cli` o npx directo.
- **Alternativas descartadas:** Binario compilado (overhead de build pipeline, testing en múltiples plataformas). Shell script (no portable, difícil de mantener).
- **Consecuencias:** Requiere Node.js en la máquina del usuario (ya presente si usa Claude Code). Publicar a npm requiere cuenta y CI pipeline. Alternativa para Fase 1: instalar directo desde GitHub sin publicar a registry.

---

## 3. Patrones y Convenciones

### 3.1 Estructura de proyecto

```
fractik/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── layout.tsx                # Root layout (providers)
│   │   ├── page.tsx                  # Landing pública
│   │   ├── sign-in/[[...sign-in]]/   # Clerk sign-in
│   │   ├── sign-up/[[...sign-up]]/   # Clerk sign-up
│   │   └── (authenticated)/          # Route group protegido
│   │       ├── layout.tsx            # Shell con sidebar
│   │       ├── dashboard/            # Dashboard de proyectos
│   │       └── projects/[slug]/      # Vistas de proyecto
│   │           ├── page.tsx          # Árbol del proyecto
│   │           └── features/[featureId]/
│   │               └── page.tsx      # Feature detail
│   ├── components/
│   │   ├── ui/                       # Shadcn (auto-generado, no editar)
│   │   ├── app/                      # Componentes de la aplicación
│   │   │   ├── sidebar.tsx
│   │   │   ├── breadcrumbs.tsx
│   │   │   ├── capabilities/         # Componentes de capabilities
│   │   │   ├── features/             # Componentes de features
│   │   │   ├── specs/                # Componentes de specs
│   │   │   └── test-cases/           # Componentes de test cases
│   │   └── providers/                # Context providers
│   ├── lib/                          # Utilities, types, constants
│   │   ├── utils.ts                  # Shadcn cn() helper, etc.
│   │   └── types.ts                  # Tipos compartidos (no Convex)
│   └── hooks/                        # Custom React hooks
│       ├── use-sidebar.ts
│       └── use-breadcrumbs.ts
├── convex/
│   ├── schema.ts                     # Schema completo
│   ├── lib/
│   │   └── auth.ts                   # getAuthUser() helper
│   ├── projects.ts                   # Queries y mutations de projects
│   ├── capabilities.ts               # Queries y mutations de capabilities
│   ├── features.ts                   # ...
│   ├── specs.ts
│   ├── testCases.ts
│   ├── gaps.ts                       # Queries de validación
│   ├── apiKeys.ts                    # Gestión de API keys
│   └── http.ts                       # HTTP Actions (API endpoints)
├── docs/                             # Documentación del producto
│   ├── VISION-FRACTIK.md
│   ├── ARCH-FRACTIK.md               # Este documento
│   ├── FRACTIK-CAPABILITIES-FEATURES.md
│   └── ...
├── CLAUDE.md                         # Instrucciones para agentes
├── .github/workflows/ci.yml
├── .nvmrc
└── package.json
```

### 3.2 Naming conventions

| Qué | Convención | Ejemplo |
|---|---|---|
| Archivos/carpetas | kebab-case | `spec-card.tsx`, `test-cases/` |
| Componentes React | PascalCase (named export) | `export function SpecCard()` |
| Hooks | camelCase con prefijo use | `useSidebar`, `useProjects` |
| Convex tables | camelCase plural | `testCases`, `apiKeys` |
| Convex functions | camelCase | `specs.listByFeature`, `specs.create` |
| Convex indexes | snake_case con prefijo by_ | `by_feature`, `by_org` |
| Types/interfaces | PascalCase | `type Feature`, `interface SpecFormData` |
| Constants | UPPER_SNAKE_CASE | `MAX_SPECS_PER_FEATURE` |
| ENV vars | UPPER_SNAKE_CASE | `NEXT_PUBLIC_CONVEX_URL` |
| Branches | tipo/scope | `feature/F-2.4-crud-specs`, `fix/sidebar-collapse` |
| Commits | conventional commits | `feat(specs): add create mutation` |
| CSS classes | Tailwind utilities | No custom CSS classes, solo Tailwind |
| IDs de producto | formato Fractik | `C-2`, `F-2.4`, `S-2.4`, `TC-2.4-U01` |

### 3.3 Patrones de código

**Convex query canónica (con org validation):**
```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";
import { getAuthUser } from "./lib/auth";

export const list = query({
  args: { parentId: v.id("parentTable") },
  handler: async (ctx, args) => {
    const { orgId } = await getAuthUser(ctx);
    const items = await ctx.db
      .query("tableName")
      .withIndex("by_parent", (q) => q.eq("parentId", args.parentId))
      .collect();
    return items.filter((item) => item.orgId === orgId);
  },
});
```

**Convex mutation canónica (con org validation + timestamps):**
```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";
import { getAuthUser } from "./lib/auth";

export const create = mutation({
  args: {
    parentId: v.id("parentTable"),
    name: v.string(),
  },
  handler: async (ctx, args) => {
    const { orgId, userId } = await getAuthUser(ctx);

    // Validar parent existe y pertenece a la org
    const parent = await ctx.db.get(args.parentId);
    if (!parent || parent.orgId !== orgId) {
      throw new Error("Not found");
    }

    const now = Date.now();
    return await ctx.db.insert("tableName", {
      orgId,
      parentId: args.parentId,
      name: args.name,
      status: "draft",
      createdBy: userId,
      createdAt: now,
      updatedAt: now,
    });
  },
});
```

**Componente React canónico (con Convex query):**
```tsx
"use client";

import { useQuery } from "convex/react";
import { api } from "@/../convex/_generated/api";
import { Skeleton } from "@/components/ui/skeleton";

export function SpecList({ featureId }: { featureId: string }) {
  const specs = useQuery(api.specs.listByFeature, { featureId });

  if (specs === undefined) {
    return <Skeleton className="h-24 w-full" />;
  }

  if (specs.length === 0) {
    return <EmptyState message="No hay specs aún" />;
  }

  return (
    <div className="space-y-3">
      {specs.map((spec) => (
        <SpecCard key={spec._id} spec={spec} />
      ))}
    </div>
  );
}
```

**Hook canónico:**
```typescript
"use client";

import { useState, useCallback } from "react";

export function useSidebar() {
  const [collapsed, setCollapsed] = useState(() => {
    if (typeof window === "undefined") return false;
    return localStorage.getItem("sidebar-collapsed") === "true";
  });

  const toggle = useCallback(() => {
    setCollapsed((prev) => {
      const next = !prev;
      localStorage.setItem("sidebar-collapsed", String(next));
      return next;
    });
  }, []);

  return { collapsed, toggle };
}
```

### 3.4 Manejo de errores

**Convex (server):**
- Validaciones de negocio: `throw new Error("mensaje descriptivo")`
- Auth fallida: `throw new Error("Not authenticated")` o `throw new Error("Not found")` (nunca revelar que existe en otra org)
- Convex automáticamente hace rollback de la mutation en caso de error

**React (client):**
- Mutations: `try/catch` con toast de error (Sonner o similar)
- Queries: Convex maneja loading/error states. Usar `undefined` check para loading.
- Boundaries: Error boundary en el layout de `(authenticated)` para capturar errores no manejados

**Patrón de toast:**
```typescript
import { useMutation } from "convex/react";
import { toast } from "sonner";

const createSpec = useMutation(api.specs.create);

async function handleCreate(data: SpecFormData) {
  try {
    await createSpec(data);
    toast.success("Spec creado");
  } catch (error) {
    toast.error("Error al crear spec");
  }
}
```

### 3.5 Seguridad y auth

**Principio:** toda validación ocurre server-side en Convex. El cliente es untrusted.

**Patrón de validación en cada function:**
1. `getAuthUser(ctx)` obtiene userId y orgId del JWT
2. Si no hay session, throw "Not authenticated"
3. Si no hay orgId (no seleccionó org), throw "No organization selected"
4. Al acceder a un registro, validar que `record.orgId === orgId`
5. Nunca retornar "Unauthorized" para registros de otra org. Retornar "Not found" (no revelar existencia)

**Middleware de Next.js:**
- Clerk middleware protege rutas server-side
- Rutas públicas explícitas: `/`, `/sign-in`, `/sign-up`
- Todo lo demás requiere session activa

**API Keys (para CLI):**
- Format: `fk_live_<random32chars>`
- Se almacenan hasheadas (SHA-256) en Convex
- Se validan en cada HTTP Action comparando hash
- Rate limit: 100 req/min por key

---

## 4. Modelo de datos

### Vista general

```
                    ┌─────────────┐
                    │   Project   │
                    │   orgId     │
                    └──────┬──────┘
                           │ 1:N
                    ┌──────▼──────┐
                    │ Capability  │
                    │   orgId     │
                    └──────┬──────┘
                           │ 1:N
                    ┌──────▼──────┐
              ┌─────┤   Feature   ├─────┐
              │     │   orgId     │     │
              │     └──────┬──────┘     │
              │ 1:N        │ 1:N        │ 1:N
       ┌──────▼──────┐ ┌───▼────┐ ┌─────▼──────┐
       │  UserStory  │ │  Spec  │ │SourceMap   │
       │   orgId     │ │  orgId │ │ (Fase 4+)  │
       └─────────────┘ └───┬────┘ └────────────┘
                           │ 1:N
                     ┌─────▼─────┐
                     │ TestCase  │
                     │   orgId   │
                     └───────────┘
```

### Reglas de integridad

- Todo registro tiene `orgId` (multi-tenancy)
- Todo registro tiene `createdBy`, `createdAt`, `updatedAt`
- Deletes en cascada: eliminar un Project elimina todo debajo (con confirmación)
- Mover un Feature a otra Capability mantiene sus Stories, Specs y Tests intactos
- Un Spec pertenece a exactamente un Feature (no compartido)
- Un TestCase pertenece a exactamente un Spec (no compartido)
- Orphan prevention: no se puede eliminar una Capability si tiene Features, a menos que sea delete explícito con cascada

---

## 5. Integrations

| Sistema | Propósito | Conexión | Si falla |
|---|---|---|---|
| Clerk | Auth + orgs | SDK + JWT | App inaccesible (hard dependency) |
| Convex | Backend + DB | SDK + HTTP | App inaccesible (hard dependency) |
| Vercel | Deploy + hosting | Git push trigger | No deploys, app sigue corriendo |
| GitHub | VCS + CI | API + webhooks | No CI, no PRs automáticos |
| Anthropic API | Conversación guiada (Fase 2) | REST API | Feature degraded, no AI chat |

---

## 6. Ambientes y Deploy

### 6.1 Ambientes

| Ambiente | Branch | URL | Convex | Clerk |
|---|---|---|---|---|
| Production | main | fractik.g-meta.tech | prod deployment | prod keys |
| Preview | feature/* | *.vercel.app | dev deployment (compartido) | test keys |
| Development | local | localhost:3000 | dev deployment | test keys |

### 6.2 CI/CD

```
Push a feature branch
  → Vercel: preview deploy automático
  → GitHub Actions: lint + typecheck + build

PR a dev/main
  → GitHub Actions: lint + typecheck + build (requerido para merge)
  → Review requerido

Merge a main
  → Vercel: production deploy automático
  → Convex: production deploy (via build command)
```

### 6.3 Branch strategy

```
main (producción, protegido)
  ├── dev (integración, protegido)
  │     ├── feature/F-2.4-crud-specs
  │     ├── feature/F-8.3-cli-base
  │     └── fix/sidebar-mobile
  │
  └── hotfix/* (directo a main si es urgente)
```

- Feature branches nacen de `dev`, se mergean a `dev` via PR
- `dev` se mergea a `main` cuando una ronda está completa y validada
- Naming: `feature/F-{id}-{slug}` para features, `fix/{slug}` para bugs
- Squash merge en PRs (un commit por feature en la historia)

---

## 7. CLAUDE.md derivado

El CLAUDE.md del repo se genera a partir de este documento. Contiene
la información operativa que un agente necesita para trabajar:

- Stack y versiones
- Comandos (dev, build, lint, typecheck)
- Convenciones de naming
- Estructura de directorios
- Reglas (pnpm only, strict TypeScript, etc.)
- Patrones de código (query, mutation, component)

Ver CLAUDE.md en el root del repo para la versión operativa.
La sección 3 de este documento es la fuente de verdad.
```

---

## Checklist de completitud

Un documento de Architecture está completo cuando:

### Stack y decisiones
- [ ] Tabla de stack con tecnología y razón específica al producto
- [ ] Al menos 3 ADRs documentadas (decisiones no obvias)
- [ ] Cada ADR tiene contexto, decisión, alternativas y consecuencias

### Convenciones
- [ ] Estructura de proyecto con descripción de cada carpeta
- [ ] Naming conventions para todos los tipos de artefactos
- [ ] Al menos un code snippet canónico por cada patrón recurrente
- [ ] Estrategia de manejo de errores (server + client)
- [ ] Patrón de seguridad/auth documentado

### Modelo y despliegue
- [ ] Diagrama de modelo de datos con relaciones
- [ ] Reglas de integridad (cascades, constraints)
- [ ] Tabla de integraciones con fallback behavior
- [ ] Tabla de ambientes con URLs y configuraciones
- [ ] Pipeline de CI/CD documentado
- [ ] Branch strategy con naming y protecciones

### Derivados
- [ ] CLAUDE.md generado y colocado en el repo
- [ ] Las convenciones son suficientes para que un agente nuevo implemente sin preguntar
