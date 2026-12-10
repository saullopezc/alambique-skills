---
cambio: <slug>
actualizado: YYYY-MM-DD
estado: borrador                # borrador | clarificada | aprobada | vigente | retirada
tamano: corto                   # corto (spec ligera: todo aquí) | grande (+ plan.md, tareas.md, CHANGELOG.md)
origen: <item de _local/operacion que la originó, o "usuario YYYY-MM-DD">
clasificacion: <C0-C3>
responsable: <persona real>
---

# Spec — <título>

## Problema
<!-- Qué falla o falta, para quién, y cómo se nota hoy. -->

## Alcance
- **Dentro:** <...>
- **Fuera:** <...>

## Criterios de aceptación
<!-- Numerados y comprobables. "Cuando <evento>, el sistema <respuesta>";
     "si <fallo>, entonces <respuesta>". Términos, los de definiciones.md. -->
- **CA-01** — Cuando <evento>, el sistema <respuesta>.

## Casos límite
<!-- Vacío, duplicado, corrupto, límites, concurrencia: cada uno con su CA o "fuera de alcance". -->

## No funcionales
<!-- Rendimiento, seguridad, operabilidad: solo los que el requisito exige, con su cifra. -->

## Clarificaciones
<!-- Fase 3. Duda → respuesta, con fecha y quién respondió. Una duda abierta que bloquea
     el plan se marca BLOQUEA y deja la spec en borrador. -->
| # | Duda | Respuesta | Fecha |
|---|---|---|---|

## Plan
<!-- Solo en tamaño corto; en grande, plan.md. Componentes, decisiones y su alternativa. -->

## Tareas
<!-- Solo en tamaño corto; en grande, tareas.md. Mismo formato que tareas.md. -->
- [ ] **T-01** — <acción> · terminado cuando: <condición verificable> · cubre: CA-01
