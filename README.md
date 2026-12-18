# Taller React: rendimiento y referencias

## Autor y repositorio

- Nombre: Acaimo José Benítez García
- Grupo: 2 DAW
- Repositorio: https://github.com/AcaimeBenitez/Taller-React-rendimiento-y-referencias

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

Proyecto en TypeScript con Emotion (`src/App.tsx`).

Carga artificial del bucle de `calculate`: con el bucle original (3.500.000 iteraciones) el cálculo duraba unos 5 ms, muy por debajo de los 2–3 s que pide la guía. Con un solo bucle por encima de 2^30 (1.073.741.824) iteraciones el tiempo se disparaba, así que usé `let limite = 1000000000` repetido en **2 pasadas**, lo que da unos 2,6 s por cálculo. Este valor se mantiene fijo en todas las fases.

Primer cálculo tras recargar: 2654,04 ms (valor `Catálogo` de la consola). En las tablas uso siempre el tiempo que muestra la consola con `console.time`.

Contadores iniciales (reloj pausado, categoría Todos): Render App = 1, Cálculo de catálogo = 1, Render Summary = 1, Render ProductList = 1. Tras los cinco clics en *Cambiar padre +1*, los cuatro contadores marcaban 6, es decir, 5 ejecuciones adicionales cada uno.

![Consola inicial](evidencias/inicial.png)

**Q1.** `calculate` se ejecuta porque está escrita directamente dentro de `App` y no está protegida. Al cambiar `seconds`, React vuelve a ejecutar `App` entera, y en cada ejecución se llama otra vez a `calculate`, aunque `PRODUCTS` y `category` no hayan cambiado.

**Q2.** No necesariamente. Hay que distinguir tres cosas: el cálculo (se ejecuta `calculate`), el render (React vuelve a ejecutar la función del componente para obtener su JSX) y el commit (React aplica al DOM solo las diferencias). Como `Summary` devuelve el mismo JSX con la misma categoría, la función se ejecuta pero el DOM no tiene por qué cambiar.

**Q3.** Si no hay ejecución nueva no hay medición, así que no se puede decir que tardó 0 ms: la tarjeta solo conserva el valor de la última ejecución real. Dos mediciones del mismo cálculo pueden diferir por el equipo, el navegador, el calentamiento del motor de JavaScript y otros procesos del ordenador. En mis cinco clics el tiempo varió entre 2590,04 ms y 3627,86 ms aunque el cálculo era idéntico.

## Resultados: tablas A, B y C

### Tabla A. Ejecuciones adicionales tras cinco clics

| Fase | App | calculate | Summary | ProductList |
|---|---:|---:|---:|---:|
| Inicial | 5 | 5 | 5 | 5 |
| memo en ambos hijos | 5 | 5 | 0 | 5 |
| + useMemo | pendiente | pendiente | pendiente | pendiente |
| + useCallback | pendiente | pendiente | pendiente | pendiente |

### Tabla B. Tiempos de cálculo en milisegundos

| Fase | Primer cálculo | Tiempos de los 5 clics | Media (ms) |
|---|---:|---|---:|
| Inicial | 2654,04 | 2596,03, 2590,04, 3627,86, 2632,35, 2640,67 | 2817,39 |
| memo | 2676,53 | 2625,93, 2614,86, 2680,88, 2607,42, 2604,18 | 2626,65 |
| + useMemo | pendiente | pendiente | pendiente |
| + useCallback | pendiente | pendiente | pendiente |

Las medias no incluyen el primer cálculo. El clic 3 de la fase inicial (3627,86 ms) es más alto que el resto; lo mantengo porque son datos reales y se explica por la variación del equipo y del navegador (Q3). Con `memo` el cálculo sigue tardando lo mismo porque `memo` no evita ejecutar `calculate`; eso lo hará `useMemo`.

### Tabla C. Validación final

Pendiente (se hará al terminar el taller).

## Fase 2: memo

Cambio: importé `memo` desde `react` y envolví `Summary` y `ProductList`. El cuerpo de los componentes no cambió. `memo` hace que React no vuelva a ejecutar un componente si sus props son las mismas que la última vez (las compara con `Object.is`).

`Summary` solo recibe `category`, una cadena que no cambia al pulsar el reloj: tras el clic su contador se quedó en 1 y dejó de ejecutarse.

![Summary con memo](evidencias/memo-summary.png)

`ProductList` sigue ejecutándose las cinco veces aunque tenga `memo`.

![ProductList con memo](evidencias/memo-productlist.png)

**Q4.**
- `Object.is("Audio", "Audio")` → `true`: dos cadenas con el mismo valor se comparan por valor.
- `Object.is([1, 2], [1, 2])` → `false`: son dos arrays distintos en memoria, aunque tengan los mismos elementos.
- `Object.is(() => {}, () => {})` → `false`: son dos funciones distintas, cada una con su propia referencia.
- `const a = [1, 2]; Object.is(a, a)` → `true`: es el mismo objeto, la misma referencia.

**Q5.** `memo` funciona con `Summary` porque su única prop, `category`, es una cadena que solo cambia al elegir otra categoría. Con `ProductList` todavía no funciona porque `calculate` crea un array nuevo con `filter` en cada ejecución de `App`, y `add` se declara de nuevo en cada ejecución: las dos props llegan con referencias nuevas y `Object.is` dice que han cambiado. Se arreglará con `useMemo` (para `items`) y `useCallback` (para `onAdd`).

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