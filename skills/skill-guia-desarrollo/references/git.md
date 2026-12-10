# Git: commits, ramas e higiene

## Commits convencionales

```
<tipo>[(<alcance>)][!]: <descripción breve, en presente, en el idioma del proyecto>

[cuerpo opcional]

[pie: referencias a tickets, BREAKING CHANGE]
```

| Tipo | Cuándo |
|---|---|
| `feat` | Funcionalidad nueva para el usuario |
| `fix` | Corrección; una vulnerabilidad también, con alcance |
| `perf`, `refactor` | Rendimiento, reestructuración: sin cambiar comportamiento |
| `test`, `docs`, `ci` | Pruebas, documentación, pipelines |
| `build`, `chore` | Build y dependencias; mantenimiento ajeno a producción y pruebas |

Un tipo propio como `security` es **extensión del proyecto**: solo si su convención lo
declara. Una ruptura de compatibilidad se marca con `!`, con un pie `BREAKING CHANGE` o con ambos.
**La descripción nombra el proceso afectado y qué cambia para él, no el cómo.** Sin
atribución a IA (`documentacion-codigo.md`).

## Ramas — GitFlow por defecto

| Rama | Sale de | Se fusiona en | Para |
|---|---|---|---|
| `main` | — | — | Producción: cada commit es una versión etiquetada `vX.Y.Z` |
| `develop` | `main`, una vez | — | Integración: lo que irá en la próxima versión |
| `feature/<tema>`, `bugfix/<tema>` | `develop` | `develop` | Funcionalidad o corrección del ciclo en curso |
| `release/X.Y.Z` | `develop` | `main` **y** `develop` | Preparar una versión: solo correcciones, número de versión y documentación; nada nuevo |
| `hotfix/X.Y.Z` | `main` | `main` **y** `develop` | Corregir producción sin esperar al ciclo; si hay una `release/*` abierta, va a ella en vez de a `develop` |

- `main` y `develop` no reciben commits directos: solo fusiones, por PR si hay remoto con PR.
- **`feature/*` y `bugfix/*` → `develop`: squash o rebase.** **`release/*` y `hotfix/*`:
  `--no-ff`, nunca squash.** Un squash rompe la historia común entre `main` y `develop`,
  y cada fusión de vuelta a `develop` da conflictos.
- La versión se etiqueta en `main` al fusionar, y es de ahí de donde **sale la entrega a
  un cliente**: de una etiqueta, no de una rama.
- La rama se borra tras fusionarla. Después de un squash hay que usar `git branch -D`,
  porque git no la ve fusionada.
- **Excepción:** un proyecto pequeño o con entrega continua puede trabajar solo con `main`
  y ramas cortas, pero **lo declara en su constitución** (`docs/sdd/`, `sdd.md`). Si no
  está declarado, se usa GitFlow.

Se hace con git a secas. La herramienta `git flow` es opcional y no se da por instalada.

```sh
# feature: abrir y cerrar (sin PR; con PR, el cierre lo hace la plataforma)
git switch develop && git pull --ff-only
git switch -c feature/<tema>
git switch develop && git merge --squash feature/<tema> && git commit
git branch -D feature/<tema>

# release (hotfix igual, pero sale de main: git switch -c hotfix/X.Y.Z main)
git switch -c release/X.Y.Z develop
git switch main    && git merge --no-ff release/X.Y.Z && git tag -a vX.Y.Z -m "vX.Y.Z"
git switch develop && git merge --no-ff release/X.Y.Z
git branch -d release/X.Y.Z
```

Para pasar a GitFlow un repositorio que no lo usa, se crea `develop` desde `main`.
Publicarla en el remoto (`git push -u origin develop`) y subir las etiquetas son acciones
dirigidas al exterior: necesitan aprobación explícita (R-08).

## Antes del PR

```
[ ] La rama sale de su base y apunta a su destino (tabla de ramas)
[ ] Compila/interpreta sin errores ni warnings
[ ] La suite existente pasa — sin regresiones
[ ] Hay pruebas del comportamiento nuevo
[ ] Sin código comentado ni TODOs sin ticket
[ ] Formateado según el estilo del proyecto
[ ] PR enfocada y de tamaño razonable (< 400 líneas de referencia)
[ ] La descripción explica QUÉ cambia y POR QUÉ
```

## Higiene

- `.gitignore`, `.gitattributes` (LF) y `.editorconfig` desde el primer commit.
- **Un comentario de `.gitignore` va en su propia línea:** al final de una línea pasa a
  ser parte del patrón.
- **Se ignoran siempre** `.env`, `*.key`, `*.pem`, `secrets/`, salidas de compilación,
  logs y temporales (secretos: `seguridad.md`).
- **Se versiona código y contrato, no datos ni evidencia.**
- **`_local/` se ignora por su contenido, nunca con el directorio a secas:** git no
  re-incluye nada dentro de un directorio excluido.

  ```
  _local/**
  !_local/**/
  !_local/**/.gitkeep
  !_local/README.md
  ```

  Efecto: `git check-ignore -v _local/<fichero>` nombra el patrón y, tras `git add -A`,
  `git ls-files _local/` lista solo el esqueleto.

**Esta lista no comprueba que no haya `C2` ni `C3`.** Con el marco alambique lo comprueba
en parte su puerta de commit, por ruta y por patrón, solo en los proyectos dados de alta y
en los commits hechos en el puesto; falla
en cerrado (R-02, R-03): si salta, se lee el motivo en vez de
buscar cómo pasar. Sin él, se lee lo preparado (`git diff --cached`) antes de cada commit.
La puerta solo ve lo que pasa por `pre-commit`: un merge sin conflictos o un
fast-forward, `rebase`, `cherry-pick`, `revert` y `git am` incorporan commits sin
ejecutarla. Después de cualquiera de ellos se barre el árbol entero, no lo preparado.
Un control local protege del descuido, no del empeño: saltárselo es posible y
ningún mecanismo lo registra, así que quien lo salta lo deja dicho en el commit.

## Un barrido empareja tokens; clasificar es leer el contexto

Un barrido dice **dónde mirar**, no la clase de lo que encuentra, y falla en silencio de
dos maneras: **el dato no contiene el token buscado** —la nomenclatura de un producto
identifica al titular sin nombrarlo— o **el nombre del cliente es una palabra común** y
diluye la señal. Antes de fiarse:

1. **Comprobar que el patrón detecta,** con control positivo: una copia que sí tiene el
   dato (`qa.md`).
2. **Si el nombre es común, buscar lo raro que lo acompaña:** dominio, prefijos, rutas,
   códigos.
3. **Leer las coincidencias, no contarlas:** clasifica la frase, no la palabra.
4. **Buscar también lo demasiado específico para ser inventado:** eso lo encuentra leer,
   no un patrón.

El barrido protege del descuido; del dato que no se parece a lo que se buscaba protege
leerlo.
