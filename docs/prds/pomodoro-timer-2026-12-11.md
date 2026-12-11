---
Status: completed
Topic: Temporizador Pomodoro de una sola página (Vite + TypeScript, sin framework)
Date: 2026-12-11
---

# PRD: Temporizador Pomodoro

**Date**: 2026-12-11
**Mode**: validation
**Status**: completed

## Problem Statement

Un temporizador Pomodoro de una sola página, en un proyecto nuevo. El repositorio solo
contiene la instalación de Lemony (`package.json` con `@lemoncode/lemony` como
devDependency): no hay código, convenciones ni glosario previos.

Encargo, tal como lo escribió el solicitante:

- Proyecto nuevo con Vite y TypeScript, sin framework. Tests con Vitest y lint con ESLint. Ninguna otra dependencia.
- Ciclo: 25 minutos de trabajo y 5 de descanso. Cada 4 pomodoros, un descanso largo de 15. Al acabar un tramo, el siguiente empieza solo.
- Botones: Empezar, Pausar y Reiniciar. Reiniciar vuelve al principio del tramo actual.
- Al acabar cada tramo suena un pitido corto con la Web Audio API.
- Pantalla: el tramo actual, el tiempo en grande (mm:ss), los botones y los pomodoros completados.
- Diseño: minimalista, fondo oscuro con acento amarillo, sin animaciones, accesible y usable en móvil.
- No se guarda nada: al recargar, empieza de cero.

## User Stories

1. Como usuario, quiero pulsar Empezar y que corra un tramo de trabajo de 25 minutos, para concentrarme.
2. Como usuario, quiero que al acabar un tramo suene un pitido corto y empiece solo el siguiente, para no tener que vigilar la pantalla.
3. Como usuario, quiero un descanso largo de 15 minutos tras cada 4 pomodoros, y de 5 en los demás casos.
4. Como usuario, quiero pausar y reanudar el tramo actual.
5. Como usuario, quiero reiniciar el tramo actual a su tiempo inicial, sin que siga contando, para volver a empezar cuando quiera.
6. Como usuario, quiero ver el tramo actual, el tiempo restante en grande (mm:ss) y cuántos pomodoros llevo.
7. Como usuario de móvil o de lector de pantalla, quiero poder usar la página sin trabas.

## Product / UX Decisions

- **PD3 — Reiniciar con el temporizador en marcha**: vuelve al tiempo inicial del tramo actual y se queda en pausa; hay que pulsar Empezar para seguir. Igual si ya estaba en pausa. No cambia el tramo ni el contador — because Reiniciar significa siempre lo mismo y sirve para cortar tras una interrupción.
- **PD4 — Pomodoros completados**: se muestra el total como número ("Pomodoros completados: N"). Sube al terminar cada tramo de trabajo, no vuelve a cero tras el descanso largo y empieza en 0 al recargar — because es lo que pide el encargo, sin añadidos.

## Technical Decisions

- **PD1 — Dependencias de lint**: `typescript-eslint` y `@eslint/js` se admiten como parte de "ESLint" — because ESLint no lee TypeScript sin el parser de typescript-eslint, y sin las reglas base el lint apenas aporta.
- **PD2 — Alcance de los tests**: Vitest prueba la lógica y también el DOM, con `jsdom` como dependencia de desarrollo — because el solicitante quiere cubrir la pantalla y los botones, no solo la lógica.

Dependencias resultantes (todas de desarrollo): `vite`, `typescript`, `vitest`, `jsdom`,
`eslint`, `typescript-eslint` y `@eslint/js`, más `@lemoncode/lemony`, que ya estaba. No
hay dependencias de ejecución.

## Testing Decisions

- **Lógica**: secuencia de tramos (trabajo → descanso, 4.º trabajo → descanso largo, vuelta a trabajo), cuenta atrás, pausa y reanudación, reinicio (PD3), contador (PD4), formato mm:ss y avance automático al terminar un tramo. Tiempo controlado con temporizadores falsos.
- **DOM (jsdom)**: los botones cambian el estado y la pantalla muestra el tramo, el tiempo y el contador.
- **Pitido**: se prueba que se pide un pitido al acabar cada tramo (la Web Audio API se sustituye por un doble); el sonido real se comprueba a mano.

## Out of Scope

- Guardar el estado entre recargas (lo excluye el encargo).
- Duraciones configurables, notificaciones del sistema, el tiempo en el título de la pestaña y animaciones.
- Cualquier dependencia más allá de las de PD1 y PD2.

## Discarded Alternatives

- **Lint solo con `eslint`**: descartado porque ESLint no puede leer los `.ts`.
- **Solo `typescript-eslint`, sin `@eslint/js`**: descartado porque obliga a escribir a mano las reglas base de JS.
- **Tests solo de lógica**: descartado; el solicitante quiere cubrir también el DOM.
- **happy-dom**: descartado en favor de jsdom, que se parece más a un navegador real.
- **Reiniciar y seguir contando / Reiniciar manteniendo el estado**: descartados en favor de quedar en pausa (PD3).
- **Contador con marcas del ciclo de 4 (con o sin total)**: descartado en favor del total como número (PD4).

## Assumptions

- Ninguna sin comprobar.

## Risks

- Los navegadores ralentizan los temporizadores en pestañas de fondo. La cuenta atrás debe calcularse a partir de la hora real, no contando ticks, o se desviará (lo decide el plan).
- Los navegadores bloquean el audio hasta que hay un gesto del usuario. El `AudioContext` debe crearse o reanudarse al pulsar Empezar, o el primer pitido no sonará (lo decide el plan).

## Open Points

- Ninguno. La disposición, los textos y la accesibilidad de la pantalla se definen en el diseño de UI (task flow, paso 5).

## Next Steps

- [ ] Diseño de UI (grill-ui → ui-handoff.md), porque la tarea crea la interfaz.
- [ ] Pasar al Planner (`write-plan`) para convertir este PRD en el plan de la tarea.
