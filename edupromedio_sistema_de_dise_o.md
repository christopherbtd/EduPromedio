---
name: "EduPromedio — Sistema Académico"
description: "Sistema de diseño minimalista, académico y profesional para EduPromedio, plataforma de gestión de notas, promedios y proyección de promoción según el Decreto N.º 67/2018 en Chile."
---

## Overview

EduPromedio es una plataforma SaaS educativa chilena dirigida a estudiantes y docentes que necesitan registrar calificaciones, asistencia y períodos académicos, y comprender su proyección de promoción bajo el Decreto N.º 67/2018 del Ministerio de Educación de Chile y el reglamento interno de cada establecimiento.

El sistema adopta un estilo **Minimalista Académico y Corporativo Moderno**: amplios espacios en blanco, jerarquía tipográfica clara, bordes ligeramente redondeados, separación limpia entre secciones y ausencia total de decoración innecesaria. La información crítica —promedios, asignaturas bajo 4,0, asistencia y estado académico— se comunica siempre combinando color semántico con texto explícito, etiquetas e íconos, nunca solo con color.

## Colors

La paleta parte de un azul académico profundo (`#00288E` / `#1E40AF`) que transmite rigor institucional y calma, sobre superficies blancas y neutras muy limpias (`#FBF8FF` y `#FFFFFF`) que priorizan la legibilidad de tablas y cifras. Los colores semánticos (`success`, `warning`, `info`, `error`) se reservan exclusivamente para estados académicos (Promovido, Proyección, Datos incompletos, Requiere análisis, Bajo 4,0) y siempre van acompañados de etiquetas e íconos.

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  info: "#0369A1"
  on-info: "#FFFFFF"
  info-container: "#E0F2FE"
  on-info-container: "#0C4A6E"
  light:
    primary: "#00288E"
    on-primary: "#FFFFFF"
    primary-container: "#1E40AF"
    on-primary-container: "#DDE1FF"
    secondary: "#525C87"
    on-secondary: "#FFFFFF"
    secondary-container: "#DDE1FF"
    on-secondary-container: "#242E56"
    tertiary: "#611E00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#872D00"
    on-tertiary-container: "#FFDBCE"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF8FF"
    on-background: "#1A1B22"
    surface: "#FBF8FF"
    surface-dim: "#DAD9E3"
    surface-bright: "#FBF8FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F2FC"
    surface-container: "#EEEDF7"
    surface-container-high: "#E8E7F1"
    surface-container-highest: "#E3E1EB"
    on-surface: "#1A1B22"
    surface-variant: "#E1E1F2"
    on-surface-variant: "#444653"
    outline: "#757684"
    outline-variant: "#C4C5D5"
    inverse-surface: "#2F3037"
    inverse-on-surface: "#F1F0FA"
    inverse-primary: "#B8C4FF"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#B8C4FF"
    on-primary: "#002584"
    primary-container: "#1E40AF"
    on-primary-container: "#DDE1FF"
    secondary: "#BBC4F6"
    on-secondary: "#242E56"
    secondary-container: "#3B446E"
    on-secondary-container: "#DDE1FF"
    tertiary: "#FFB59A"
    on-tertiary: "#5A1B00"
    tertiary-container: "#872D00"
    on-tertiary-container: "#FFDBCE"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#12131A"
    on-background: "#E3E1EB"
    surface: "#12131A"
    surface-dim: "#12131A"
    surface-bright: "#383940"
    surface-container-lowest: "#0D0E14"
    surface-container-low: "#1A1B22"
    surface-container: "#1E1F26"
    surface-container-high: "#282A31"
    surface-container-highest: "#33343C"
    on-surface: "#E3E1EB"
    surface-variant: "#444653"
    on-surface-variant: "#C4C5D5"
    outline: "#8E909F"
    outline-variant: "#444653"
    inverse-surface: "#E3E1EB"
    inverse-on-surface: "#2F3037"
    inverse-primary: "#3755C3"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Se utiliza una combinación técnica y legible: **Red Hat Text** para títulos y encabezados por su geometría clara y autoridad académica, **Instrument Sans** para textos de interfaz, formularios y tablas por su excelente legibilidad en pantallas pequeñas, y **Source Code Pro** para cifras numéricas, notas (`5,8`), porcentajes (`91%`) y referencias normativas con `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Text"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Text"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Red Hat Text"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-metric:
    fontFamily: "Source Code Pro"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.5px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

El sistema emplea una grilla fluida de 12 columnas en escritorio con barra lateral fija (`aside` de 260px) y área de contenido principal con ancho máximo confortable (`max-w-6xl`), y se adapta a una columna en celular con barra superior compacta y navegación inferior fija. La escala de espaciado parte de una base estricta de `4px` y `8px` para mantener alineación vertical y mucho aire entre bloques.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Se priorizan **capas tonales limpias y bordes de bajo contraste** (`outline-variant` al 1px) sobre sombras pesadas. Las tarjetas reposan sobre `surface-container-lowest` (`#FFFFFF`) sobre el fondo `surface` (`#FBF8FF`), logrando separación nítida sin ruido visual ni efectos de vidrio o desenfoque.

## Shapes

Bordes ligeramente redondeados y consistentes en toda la plataforma: `8px` (`DEFAULT`) para botones, inputs y controles; `12px` (`md`) para tarjetas y tablas; `16px` (`lg`) para modales y paneles principales; y `9999px` (`full`) únicamente para badges de estado y avatares.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Las transiciones son sobrias, rápidas y funcionales: cambios de estado en `120ms` y apertura de modales o paneles en `200ms` con desaceleración suave. No existen animaciones decorativas ni bucles continuos.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tono de voz:** Claro, respetuoso, preciso y cercano al contexto escolar chileno ("establecimiento", "asignatura", "nota", "ponderación", "Decreto N.º 67/2018").
- **Mayúsculas:** Tipo oración (*Sentence case*) en títulos, botones y etiquetas.
- **Acciones:** Verbos claros que indican el resultado real ("Continuar con Google", "Agregar asignatura", "Agregar evaluación", "Simular escenario", "Guardar cambios", "Cerrar sesión").
- **Números y fechas:** Notas con coma decimal y un decimal (`5,8`, `4,0`), porcentajes enteros (`91%`, `85%`), fechas en formato chileno `DD/MM/AAAA` (`14/09/2026`).
- **Estados:** Nunca usar "Repite" ni "0,0" para evaluaciones pendientes; usar "Requiere análisis", "Pendiente", "Sin nota registrada", "Proyección" o "Datos incompletos", explicando siempre el motivo.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
