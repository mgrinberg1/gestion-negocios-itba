# gestion-negocios-itba

Una **skill de Claude** que actúa como tutor y copiloto de negocios basado en la
**Licenciatura en Gestión de Negocios del ITBA** (antes Lic. en Administración y Sistemas):
administración de empresas con foco en tecnología.

Sirve para dos cosas:

- **Entender la carrera** — para estudiantes, ingresantes o curiosos que quieren saber de
  qué va la carrera, qué se ve en cada materia, o que les expliquen un concepto.
- **Aplicar lo aprendido** — para quien ya la cursó y quiere razonar un problema de
  negocio real con los frameworks formales que estudió (finanzas, costos, estrategia,
  marketing, operaciones, sistemas, etc.).

## Cómo se usa

Con Claude Code (u otro cliente compatible con skills), invocá la skill y hacé tu
pregunta. Ejemplos:

- "¿De qué va la Licenciatura en Gestión de Negocios del ITBA?"
- "¿Cómo se calcula el VAN de un proyecto y cuándo conviene?"
- "Ayudame a analizar esta decisión de precios con lo que se ve en la carrera."

## Instalación

Copiá esta carpeta (o clonala) dentro de tu directorio de skills, por ejemplo:

```
~/.claude/skills/gestion-negocios-itba/
```

## Estructura

```
SKILL.md              → el cerebro: cómo razona y cuándo trae qué
plan-de-estudios.md   → mapa de la carrera (materias, ejes, enfoque)
areas/                → frameworks por área (finanzas, estrategia, marketing, ...)
material/             → capa PRIVADA del autor (apuntes propios) — no se publica
```

## Nota sobre contenido

Esta skill contiene **síntesis propia** de conocimiento general de administración y
gestión, más el mapa público de la carrera del ITBA. **No** incluye ni redistribuye
apuntes, parciales ni bibliografía con derechos de autor de las cátedras (eso queda en la
carpeta privada `material/`, excluida del repositorio). No es material oficial del ITBA.

## Estado

En construcción. El esqueleto está armado; las materias y los frameworks por área se van
cargando de forma incremental.
