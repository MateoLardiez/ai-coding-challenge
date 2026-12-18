---
name: tester
description: Escribe los tests mínimos y de mayor valor (3 a 5) con timebox corto, usando Vitest, supertest y Testing Library, priorizando las reglas de negocio de mayor riesgo. Usala cuando el usuario pida tests, "testeá esto", "agregá tests", o cuando PLAN.md llegue al paso de tests. No la uses para escribir suites exhaustivas ni para TDD estricto.
---

# Tester

Presupuesto: **~5 minutos y 3 a 5 tests**. El objetivo no es cobertura: es probar que el flujo
principal funciona y que las reglas de negocio de mayor riesgo se cumplen.

Explicás en español; código y términos técnicos en inglés. No uses el carácter em dash.

## Antes de escribir

Proponé la lista de tests (una línea cada uno)
y qué queda sin testear. **Esperá el OK del usuario.**

## Qué testear (en este orden, cortá cuando llegues a 5)

1. **Happy path del flujo principal**: el caso principal de la tarea.
2. **Lógica de negocio pura** con reglas (cálculos, filtros, ordenamientos): una tabla de casos con
   `it.each` vale por varios tests y cuesta lo mismo que uno.
3. **Input inválido**: un request con body inválido devuelve `400`, o el form no envía si falta un campo.
4. **Not found / vacío**: `404` para un id que no existe, o la UI muestra el estado vacío.
5. **Un caso borde del dominio** acordado con el usuario.

Nombrá los tests por el comportamiento, no por la implementación: `it('rejects negative quantities')`.

No testees: tipos (ya los chequea `tsc`), librerías (Express, React), estilos, ni detalles de
implementación (estado interno, cuántas veces se llamó una función).

## Cómo

Usá los setups que dejaron `backend-coder` / `frontend-coder`. Tests al lado del archivo:
`foo.ts` -> `foo.test.ts`. Imports explícitos desde `vitest` (`describe`, `it`, `expect`), sin globals.

**Lógica pura:**

```ts
import { describe, it, expect } from 'vitest'
import { calculateTotal } from './cart'

describe('calculateTotal', () => {
  it.each([
    { items: [], expected: 0 },
    { items: [{ price: 10, qty: 2 }], expected: 20 },
  ])('returns $expected', ({ items, expected }) => {
    expect(calculateTotal(items)).toBe(expected)
  })
})
```

### Backend: siempre con data falsa, nunca contra la base real

Los tests no tocan la base de datos ni ningún dato real. El reemplazo se hace en la capa **repository**:
un repository falso en memoria con la misma interfaz, en `src/test/fake<Recurso>Repository.ts`.

```ts
import type { Item } from '../generated/prisma/client'
import type { ItemsRepository } from '../repositories/items.repository'

export const createFakeItemsRepository = (items: Item[] = []): ItemsRepository => ({
  findAll: async () => items,
  findByName: async (name) => items.find((i) => i.name === name) ?? null,
  create: async (name) => {
    const item = { id: items.length + 1, name, createdAt: new Date() }
    items.push(item)
    return item
  },
})
```

Tipar la función como `ItemsRepository` hace que `tsc` avise si el fake deja de coincidir con el real.

**Service** (reglas de negocio): se le pasa el fake directo, sin mocks.

```ts
import { describe, it, expect } from 'vitest'
import { createItemsService } from './items.service'
import { createFakeItemsRepository } from '../test/fakeItemsRepository'

describe('itemsService.create', () => {
  it('rejects duplicate names', async () => {
    const service = createItemsService(createFakeItemsRepository())
    await service.create('milk')
    await expect(service.create('milk')).rejects.toMatchObject({ status: 409 })
  })
})
```

Creá un fake nuevo en cada test, así no comparten estado.

**Endpoint** (supertest, requiere que `app` esté exportado sin `listen`): `vi.mock` reemplaza el
módulo del repository por el fake. Router, controller y service corren de verdad; solo los datos son falsos.

```ts
import request from 'supertest'
import { describe, it, expect, vi } from 'vitest'
import { app } from './app'

vi.mock('./repositories/items.repository', async () => {
  const { createFakeItemsRepository } = await import('./test/fakeItemsRepository')
  return { itemsRepository: createFakeItemsRepository() }
})

describe('POST /api/items', () => {
  it('creates an item', async () => {
    const res = await request(app).post('/api/items').send({ name: 'milk' })
    expect(res.status).toBe(201)
    expect(res.body).toMatchObject({ name: 'milk' })
  })

  it('rejects an invalid body', async () => {
    const res = await request(app).post('/api/items').send({})
    expect(res.status).toBe(400)
  })
})
```

Con `vi.mock` el fake se comparte entre los tests del archivo: no asumas que arranca vacío.

**Componente:** testeá lo que ve y hace el usuario, con `getByRole` / `getByLabelText`.

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { it, expect, vi } from 'vitest'
import { ItemForm } from './ItemForm'

it('submits the typed name', async () => {
  const onSubmit = vi.fn()
  render(<ItemForm onSubmit={onSubmit} />)
  await userEvent.type(screen.getByLabelText(/name/i), 'Milk')
  await userEvent.click(screen.getByRole('button', { name: /add/i }))
  expect(onSubmit).toHaveBeenCalledWith('Milk')
})
```

Si el componente hace fetch, mockeá el módulo `api.ts` con `vi.mock('./api')` en vez de mockear `fetch`.
Es más simple y testea el contrato que importa.

## Cerrar

1. Corré `npx vitest run` y mostrá el resumen. Si algo falla, diagnosticá si el bug está en el
   test o en el código antes de tocar nada, y decilo.
2. Marcá el paso en `PLAN.md` y agregá en `## Decisiones` del README una línea con **qué no testeaste y por qué**
   (por ejemplo: "sin e2e: con más tiempo agregaría Playwright para el flujo completo").
3. Proponé el commit y hacelo si el usuario confirma.
