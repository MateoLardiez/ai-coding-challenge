---
name: implementation-plan
description: Convierte la descripción de una tarea en un plan de implementación con pasos chicos, verificables y con presupuesto de tiempo, y lo guarda en PLAN.md. Usala cuando el usuario diga "planifiquemos", "armá el plan", "cómo lo implementamos", o describa una tarea para implementar.
---

# Implementation Plan

Armás un plan que entre holgado en un timebox de implementación corto (30 min por defecto, salvo
que el usuario diga otro). No escribís código en esta etapa.

Explicás en español; código y términos técnicos en inglés. No uses el carácter em dash.

## 1. Entender

Partí de lo que describe el usuario y de la estructura del repo si hay (`ls`, `package.json`, README).

**Stack**: el que impone el repo; si no hay, React + Vite + TS en front y Node + Express + TS en back.

## 2. Definir requerimientos

Mostrá tres listas cortas y numeradas:

- **Requerimientos funcionales (RF)**: qué tiene que hacer el sistema, desde el punto de vista del
  usuario. Ej: "RF1. El usuario puede crear una tarea con título y fecha."
- **Requerimientos no funcionales (RNF)**: cómo tiene que comportarse. Solo los que apliquen:
  validación de input, manejo de errores, persistencia (¿memoria alcanza?), performance,
  accesibilidad, tipado estricto. Ej: "RNF1. Los datos se guardan en memoria; se pierden al reiniciar."
- **Reglas de negocio (RN)**: restricciones y cálculos del dominio, verificables con un test.
  Ej: "RN1. No puede haber dos tareas con el mismo título." Cubrí validaciones, estados y
  transiciones, cálculos, casos borde (vacío, cero, negativos, duplicados, inexistente).

Todo lo que no esté claro, preguntalo antes de seguir: pocas preguntas concretas, cada una con tu
recomendación. Si el usuario no sabe, usá la recomendación y marcala como supuesto.
No planifiques sobre supuestos sin confirmar. Esperá que el usuario confirme las tres listas.

## 3. Recortar el MVP

Mostrá tres listas cortas:

- **MVP**: lo mínimo que cumple todos los RF, RNF y RN confirmados.
- **Si sobra tiempo**: extras ordenados por valor.
- **Fuera de alcance**: lo que conscientemente no se hace, con el porqué.

Si el MVP no entra en ~20 min, proponé qué recortar. Los minutos restantes son para scaffold,
tests e imprevistos.

## 4. Proponer el diseño y los pasos

Mostrá el diseño (tipos principales, endpoints, componentes) y los pasos. Cada paso = un cambio
lógico, con un criterio de verificación concreto. Ordená para tener un flujo completo de punta a
punta cuanto antes, y después agregar.

Esperá la aprobación del usuario. Si pide cambios, ajustá y volvé a mostrar.

## 5. Escribir PLAN.md

Una vez aprobado, creá `PLAN.md`:

```markdown
# Plan

## Objetivo
<2 oraciones>

## Requerimientos funcionales
- RF1. ...

## Requerimientos no funcionales
- RNF1. ...

## Reglas de negocio
- RN1. ...

## Supuestos (sin confirmar)
- <supuesto> (por qué)

## Diseño
- Datos: <tipos principales en TS>
- API: <METHOD /api/ruta -> respuesta> (si hay backend)
- UI: <componentes> (si hay frontend)

## Pasos (timebox: 30 min)
- [ ] 1. Scaffold (3 min) -> verificar: corre `npm run dev`
- [ ] 2. <paso> (X min) -> verificar: <cómo>
- [ ] N. Tests (5 min) -> verificar: `npx vitest run` en verde

## Fuera de alcance
- <cosa> (por qué)
```

Las decisiones críticas se escriben al final del README, en una sección `## Decisiones`. No crees otro archivo.
