---
proyecto: alambique-skills
actualizado: 2026-12-10
estado: vigente
clasificacion: C0
responsable: Saul López
---

# Constitución — alambique-skills

El marco fundamental: lo que ninguna spec de este proyecto puede contradecir. Se enmienda
con una entrada en «Enmiendas»; no se reescribe.

## Propósito

Skills de método y criterio en formato Agent Skills —modo de trabajo, baseline de
ingeniería y base de conocimiento— para cualquier harness, sin datos de cliente.

## Principios no negociables

| # | Principio | Origen |
|---|---|---|
| P-01 | Cero datos de cliente: el repositorio es público (C0) | observado: `gh repo view` → `PUBLIC`, 2026-12-10 |
| P-02 | Una regla, un dueño: si dos skills desarrollan lo mismo, una cita a la otra | observado: `skill-asistente-colaborativo/SKILL.md` («Capas y precedencia») |
| P-03 | La `description` de cada `SKILL.md` no pasa de 1024 caracteres. Lo comprueba en parte la puerta de commit del marco, donde está instalada; lo que no ve, en su cabecera (`marco/mecanismos/puerta.sh`) | decidido 2026-12-10 |
| P-04 | Firma una persona; sin atribución a IA en commits, cabeceras ni documentos (R-11) | observado: historial. Lo comprueba en parte la puerta del mensaje del marco (`commit-msg`, instalada en este clon el 2026-12-10); lo que no ve, en su cabecera |

## Restricciones

- Las skills se instalan como enlace o copia en `<conf>/skills/`: se edita la fuente, nunca la copia.
- Scripts en Python 3 y bash, sin dependencias externas.

## Ramas

**Excepción a GitFlow** (`skill-guia-desarrollo`, `references/git.md`): un mantenedor y
entrega continua. Se trabaja sobre `main`; un cambio que conviene revisar va en una rama
corta (`feat/`, `fix/`, `docs/`), fusionada por PR o en local. Sin `develop` ni
`release/*`; `historial-local` es local y no se publica (no está en el remoto). El
push a `main` necesita aprobación explícita en su turno (R-08). Origen: observado en
`git log --first-parent main` —`d283382` por PR (#2), `a75fe82` y `b6d19a8` directos,
`feat/asistente-tareas-delimitadas` fusionada en local—; decidido 2026-12-10.

## Documentos de la constitución

No hay `definiciones.md`, `convenciones.md` ni `estilos.md` propios: el vocabulario y las
convenciones son los de las propias skills y los del marco alambique (`AGENTS.md` de su
repositorio). Se crean cuando haya algo propio de este repositorio que decir.

## Enmiendas

| Fecha | Cambio | Motivo |
|---|---|---|
| 2026-12-10 | Creada | Cumplir la excepción de ramas de `git.md`, que exige declararla aquí |
