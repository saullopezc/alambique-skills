# SDD — desarrollo guiado por especificación

La especificación es la fuente de verdad; el código la cumple. Nada se construye ni se
cambia sin una spec que diga qué y por qué, y **si el proyecto o el cambio no la tienen
—ni su constitución, definiciones o convenciones—, crearlas es parte de la tarea**, antes
de la primera línea de código.

## Las cinco fases

| # | Fase | Qué produce | Dónde (en el proyecto) | Cierra cuando |
|---|---|---|---|---|
| 1 | **Constitución** | El marco fundamental: principios no negociables, definiciones, convenciones y estilos | `docs/sdd/{constitucion,definiciones,convenciones,estilos}.md` | Existe y el usuario la ha confirmado. Se hace **una vez por proyecto** y se enmienda, no se rehace |
| 2 | **Especificación** | Requisitos exactos: problema, alcance y fuera de alcance, criterios de aceptación numerados y comprobables, casos límite, no funcionales | `docs/sdd/specs/<cambio>/spec.md` | Cada criterio se puede probar |
| 3 | **Clarificación** | Dudas alineadas: ambigüedades, contradicciones y casos ausentes, cada una con su respuesta | sección «Clarificaciones» de `spec.md` | No queda ninguna duda que bloquee el plan |
| 4 | **Plan** | Secuencia de trabajo: módulos, datos, interfaces, decisiones con su alternativa descartada; cada requisito mapea a un componente | `docs/sdd/specs/<cambio>/plan.md` | El usuario lo aprueba |
| 5 | **Tareas** | Actividades concretas de < 30 min, por dependencia, cada una con su «terminado cuando» | `docs/sdd/specs/<cambio>/tareas.md` | Todas marcadas, validadas contra los criterios de la spec |

Plantillas: `sdd/plantillas/`. Las fases no se saltan; la que no aplica lo dice en su
fichero. La clarificación **detecta** y pregunta: no resuelve sola lo que es del usuario.

**Si llega un requisito nuevo a mitad:** vuelve a la fase 2. Se actualiza la spec, se
enseña el diff y luego se toca el código. Lo que llega y **no** es del cambio en curso no
entra en él: va a `pendientes/` (abajo).

### Cuando falta la constitución

En un proyecto existente sin `docs/sdd/`, la constitución **se extrae, no se inventa**:
se lee el código, la configuración y el `docs/` que haya, y se escribe lo que el proyecto
ya hace, marcando cada punto como `observado` (sale del código, con `fichero:línea`) o
`decidido` (lo confirmó el usuario). Se enseña y se confirma antes de seguir. Una
convención que el código contradice en varios sitios no se elige en silencio: se pregunta.

## Profundidad: la decide el tamaño

Mismo criterio que separa `pendientes/` de `planificacion/`: el **tamaño**, no la
aprobación.

| Tamaño | SDD | Ficheros |
|---|---|---|
| **Corto** — cabe en una sesión | Ligero: fases 2-5 en un solo fichero, con secciones cortas | `docs/sdd/specs/<cambio>/spec.md` (criterios, clarificaciones, plan y tareas dentro) |
| **Grande** — muchas tareas o varias sesiones | Completo | `spec.md` + `plan.md` + `tareas.md` + `CHANGELOG.md` |

Un arreglo de una línea no abre spec: si cambia un comportamiento, se añade su criterio a
la spec existente que lo cubre; si no hay ninguna, se crea la ligera.

**Se versiona, así que no lleva datos del cliente** (R-02): ni salidas reales, ni
coordenadas, ni su nombre. Una spec que no puede escribirse sin ellos vive en
`_local/sdd/specs/<cambio>/`, con la misma forma, y la versionada la cita sin copiarla.
Todo fichero de `docs/sdd/` abre con la cabecera mínima (`documentacion-codigo.md`).

## Ciclo de vida: los directorios de estado dentro de SDD

Los directorios de `_local/operacion/` (definidos en la skill `operacion-puesto`) son la
cola de trabajo del puesto; SDD es cómo avanza cada item. **El agente lleva UNA tarea en
mano**: lo demás se aparca, para no tener muchas a medias y ninguna bien.

| Directorio | Qué es | Entra en SDD |
|---|---|---|
| `urgencias/` | Lo que aparece **al analizar datos** y hay que **transmitir o accionar ya para evitar pérdidas** | Interrumpe: se avisa o se propone la acción (R-08) antes que nada. Si exige cambiar código, después del arreglo se escribe su spec ligera retroactiva antes de cerrar |
| `seguimiento/` | Lo que corre ahora y **cómo re-chequearlo** | La spec en ejecución que cruza sesiones: tarea en curso y cómo verla |
| `pendientes/` | **Plan corto aparcado**: lo que surge mientras se ejecuta otra cosa —una idea, información nueva, más datos— | No se toma hasta cerrar la tarea en mano. Al tomarlo, se convierte en spec ligera y sus tareas |
| `planificacion/` | **Cambio superior** que requiere muchas tareas | Fases 1-4 completas en `docs/sdd/specs/<cambio>/`; el item **apunta** ahí, no copia. Aprobado el plan, la fase 5 genera `tareas.md` y el item pasa a su `historico/` |
| `sugerencias/` | Idea sin diseñar | Antes de SDD. Al decidirse, va a `pendientes/` o a `planificacion/` según su tamaño |

**Las tareas concretas solo salen de una planificación** —de un plan grande o del plan
corto de un pendiente— y viven en el `tareas.md` (o la sección «Tareas») de su spec,
versionadas con el repositorio. No se duplican como items de `_local/operacion/`.

**Orden de atención:** urgencias → seguimiento de lo que corre → y luego, según la fase:

- **Descubrimiento** (analizar, diagnosticar, explorar): `pendientes/` primero; lo que se
  aprende cambia qué conviene hacer.
- **Cambio planificado**: la siguiente tarea de `tareas.md`; los pendientes esperan a que
  cierre la tarea en mano y se priorizan entonces.

**Cierre:** una tarea se marca en `tareas.md` solo validada; un item cerrado se mueve a
su `historico/` (regla del puesto). Una spec terminada pasa a `estado: vigente` y sigue
siendo la documentación del comportamiento.

## Llevar una spec grande entre sesiones

| Regla | Por qué importa |
|---|---|
| **Cada sesión abre leyendo `tareas.md` y el `CHANGELOG.md` entero** de la spec activa, y reporta estado y primera tarea abierta antes de tocar código. Cierra con una entrada al inicio del registro, una por sesión o bloque significativo. | Es la verdad de lo hecho, y el usuario puede redirigir antes. |
| **Las tareas se acuerdan con el usuario:** no se inventan, y añadir o quitar un bloque entero se discute antes. Se marca solo lo terminado; una prueba en rojo deja la tarea abierta, y lo que queda a medias, abierto con una sub-tarea que dice qué falta. | Una tarea marcada sin estarlo esconde lo que falta. |
| **La tarea obsoleta se tacha con su razón;** no se borra. La spec y el plan no se editan sin anotarlo en el registro. | Lo quitado en silencio es trabajo que nadie decidió no hacer. |
| **Preparar el despliegue no es desplegar.** Desplegar, publicar, entregar o hacer commit es otra tarea, con aprobación explícita en su turno (R-08, R-10). | El permiso de una tarea no cubre la siguiente. |

Estado al abrir sesión:

```
Spec <cambio> — estado:
- Última entrada del changelog: <fecha + título>
- Tareas: <hechas>/<total> · próxima: T-NN <texto exacto>
¿Seguimos con esa o priorizamos otra?
```

Entrada del registro:

```
## YYYY-MM-DD — <título corto>
- Hecho: 1-3 puntos, en pasado (T-NN)
- Decisiones: solo si hubo trade-offs notables
- Siguiente: T-NN
```

**Diagramas:** Mermaid antes que ASCII, con un párrafo que dice qué muestran; con más de
15 nodos se dividen o pasan a tabla. Uno desactualizado engaña más que uno ausente.
