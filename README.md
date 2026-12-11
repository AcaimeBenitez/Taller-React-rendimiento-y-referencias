# Taller React: rendimiento y referencias

## Autor y repositorio

- Nombre: Acaimo José Benítez García
- Grupo: 2 DAW
- Repositorio:(https://github.com/AcaimeBenitez/Taller-React-rendimiento-y-referencias)

## Entorno e instalacion

- Node.js: v24.21.0
- Sistema: Windows, VS Code

Arranque:

```bash
npm install
npm run dev
```

Abrir la URL que muestra Vite y la consola con F12.

**Q0.** Al pulsar *Cambiar padre +1* cambia el estado `seconds` de `App`. No cambian `category`, `cart` ni `PRODUCTS`.

## Fase 1: diagnostico inicial

Proyecto en TypeScript con Emotion (`src/App.tsx`). Carga artificial del bucle de `calculate`: [3500000, sin cambios].

Primer cálculo tras recargar: 5,33 ms (valor `Catálogo` de la consola). En las tablas uso siempre el tiempo que muestra la consola con `console.time`.

Contadores iniciales (reloj pausado, categoría Todos): Render App = 1, Cálculo de catálogo = 1, Render Summary = 1, Render ProductList = 1.

![Consola inicial](evidencias/inicial.png)

**Q1.** `calculate` se ejecuta porque está escrita directamente dentro de `App` y no está protegida. Al cambiar `seconds`, React vuelve a ejecutar `App` entera, y en cada ejecución se llama otra vez a `calculate`, aunque `PRODUCTS` y `category` no hayan cambiado.

**Q2.** No necesariamente. Hay que distinguir tres cosas: el cálculo (se ejecuta `calculate`), el render (React vuelve a ejecutar la función del componente para obtener su JSX) y el commit (React aplica al DOM solo las diferencias). Como `Summary` devuelve el mismo JSX con la misma categoría, la función se ejecuta pero el DOM no tiene por qué cambiar.

**Q3.** Si no hay ejecución nueva no hay medición, así que no se puede decir que tardó 0 ms: la tarjeta solo conserva el valor de la última ejecución real. Dos mediciones del mismo cálculo pueden diferir por el equipo, el navegador, el calentamiento del motor de JavaScript y otros procesos del ordenador. En mis cinco clics el tiempo varió entre 4,54 ms y 5,90 ms aunque el cálculo era idéntico.

## Resultados: tablas A, B y C

### Tabla A. Ejecuciones adicionales tras cinco clics

| Fase | App | calculate | Summary | ProductList |
|---|---:|---:|---:|---:|
| Inicial | [ ] | [ ] | [ ] | [ ] |
| memo en ambos hijos | pendiente | pendiente | pendiente | pendiente |
| + useMemo | pendiente | pendiente | pendiente | pendiente |
| + useCallback | pendiente | pendiente | pendiente | pendiente |

### Tabla B. Tiempos de cálculo en milisegundos

| Fase | Primer cálculo | Tiempos de los 5 clics | Media (ms) |
|---|---:|---:|---:|
| Inicial | [ ] | [ ], [ ], [ ], [ ], [ ] | [ ] |
| memo | pendiente | pendiente | pendiente |
| + useMemo | pendiente | pendiente | pendiente |
| + useCallback | pendiente | pendiente | pendiente |

### Tabla C. Validación final

Pendiente (se hará al terminar el taller).

## Fase 2: memo

Pendiente.

## Fase 3: useMemo

Pendiente.

## Fase 4: useCallback

Pendiente.

## Fase 5: useRef

Pendiente.

## Conclusiones y respuestas Q16-Q18

Pendiente.

## Fuentes consultadas

- Enunciado del taller y documentación oficial de React: https://es.react.dev/reference/react/memo