# Fractik: Template 01 - Vision

> **Fecha:** 2026-03-27
> **Nivel:** 01 de 06 en la jerarquía de producto
> **Relación:** Una Vision se descompone en N Capabilities (nivel 03)

---

## Template

```markdown
# Vision: {Nombre del Producto}

> **ID:** V-{slug}
> **Versión:** {n}
> **Fecha:** {YYYY-MM-DD}
> **Autor:** {nombre}
> **Status:** draft | reviewed | approved

## El problema

{¿Qué problema existe hoy? ¿Quién lo sufre? ¿Qué cuesta no resolverlo?
Ser específico. No generalidades. Datos si hay.}

## La solución

{¿Qué construimos? En una oración: "Un/a {cosa} que {verbo} para {quién}."
Luego expandir: cómo funciona a alto nivel, qué lo hace diferente.}

## Qué NO es

{Límites explícitos. Qué problemas adyacentes NO resolvemos.
Esto previene scope creep desde el día uno.}

## Usuarios

{¿Quién lo usa? Definir personas con nombre, rol y contexto.
No "los usuarios". Ser concreto.}

## Principios de diseño

{3-6 principios que guían todas las decisiones de producto.
Cada principio debe ser opinionado: si su opuesto también suena razonable,
es un buen principio. "Ser fácil de usar" no es un principio.
"Conversación primero, formularios después" sí lo es.}

## Métricas de éxito

{¿Cómo sabemos que funciona? Métricas concretas, medibles.
No vanity metrics. Indicadores que cambien comportamiento.}

## Stack / Constraints técnicos

{Stack tecnológico, restricciones de infraestructura, integraciones requeridas.}
```

---

## Checklist de completitud

- [ ] Problema descrito con especificidad (quién, qué, cuánto cuesta)
- [ ] Solución en una oración + expansión
- [ ] "Qué NO es" con al menos 3 límites explícitos
- [ ] Usuarios definidos como personas concretas con rol y contexto
- [ ] 3-6 principios opinionados (su opuesto sería razonable)
- [ ] Métricas medibles y no vanity
- [ ] Stack y constraints técnicos
- [ ] Status asignado (draft/reviewed/approved)

---

## Ejemplo: Fractik

```markdown
# Vision: Fractik

> **ID:** V-fractik
> **Versión:** 4
> **Fecha:** 2026-03-26
> **Autor:** Fernando Vázquez / Claude
> **Status:** approved

## El problema

Los agentes de codificación (Claude Code, Cursor, Codex) son extremadamente
capaces ejecutando, pero operan con contexto fragmentado. La información de
producto vive en archivos markdown dispersos sin relaciones formales. El humano
es el puente entre la documentación y el agente: lee, interpreta, empaqueta
contexto mentalmente, y lo comunica. Esto es lento, propenso a errores, y no
escala. No hay infraestructura para validar consistencia (¿este feature tiene
spec? ¿este spec tiene tests?) ni para orquestar múltiples agentes en paralelo.

El cuello de botella no es la escritura de código. Es la ingeniería de contexto
y la orquestación.

## La solución

Una plataforma de meta-desarrollo que transforma cómo se concibe, estructura,
orquesta y ejecuta el desarrollo de software con agentes de AI.

Opera en dos capas:
- Capa 1 (Trazabilidad): sistema relacional donde la visión se descompone en
  unidades de trabajo precisas (Vision → Capabilities → Features → Specs →
  Test Cases), todas interconectadas y consultables via MCP y CLI.
- Capa 2 (Orquestación): motor event-driven que empaqueta work units
  autocontenidas, las despacha a agentes, recibe resultados, y actualiza
  estado automáticamente.

## Qué NO es

- No es un IDE ni un editor de código
- No es un project manager genérico (JIRA, Linear)
- No es un sistema de documentación (Notion, Confluence)
- No reemplaza al agente de codificación, lo alimenta
- No toma decisiones de producto, las estructura

## Usuarios

- **Fernando (CEO/tech lead):** Define visión, toma decisiones de producto,
  valida calidad. Necesita ver el estado completo del producto en un vistazo
  y tener confianza de que lo que se despacha al agente está bien definido.
- **Claude Code (agente):** Ejecuta implementación. Necesita specs precisos,
  test cases claros, y contexto arquitectónico suficiente para trabajar sin
  ambigüedad.
- **Equipo futuro (desarrolladores):** Consultan specs, reportan status,
  entienden el producto rápidamente al unirse.

## Principios de diseño

1. **Conversación primero:** el punto de entrada es un chat, no un formulario.
2. **Contexto como producto:** la salida no es un documento, es un paquete
   de contexto optimizado para agentes.
3. **Eventos como flujo:** todo cambio de estado es un evento que puede
   disparar acciones downstream.
4. **Estructura progresiva:** no se requiere todo definido desde el inicio,
   pero el sistema muestra gaps en todo momento.
5. **Agente-agnóstico:** funciona con cualquier agente via MCP y CLI.
6. **Humano en el loop, no en el camino:** el humano decide, la plataforma
   ejecuta la logística.

## Métricas de éxito

- Tiempo de definición: ¿cuánto toma ir de "idea" a "specs listos para
  implementar"? Target: 50% menos que con markdown manual.
- Tasa de éxito de primera ejecución: ¿el agente implementa correctamente
  al primer intento? Target: >70% (vs ~40% con contexto ad-hoc).
- Coverage de specs: % de features con specs completos y test cases.
  Target: 100% antes de despachar a agentes.
- Tiempo de ciclo: de "spec approved" a "feature done". Medir y reducir.

## Stack / Constraints técnicos

- Next.js 15 (App Router) + React 19 + TypeScript
- Convex (backend, DB, real-time, scheduled functions)
- Clerk (auth, multi-tenancy por organización)
- Shadcn/ui + Tailwind CSS
- Vercel (deploy)
- Agent Interface: Convex HTTP Actions → MCP Server + CLI (@fractik/cli)
- GitHub + CI/CD para integración con código
```

---

## Reglas de status

| Status | Significado |
|---|---|
| draft | Idea inicial, en proceso de definición |
| reviewed | Revisada por stakeholders, feedback incorporado |
| approved | Aprobada, lista para descomponerse en capabilities |
