# Hallazgos

Ejercicio s12: pedir una barra de progreso sobre la pantalla de tareas, sin darle pistas al agente, y
averiguar si la pieza salió del catálogo o se la inventó. Una línea por punto, con lo que medí y no
con lo que suponía.

## 1. Dónde aterrizó la pieza y con qué valores

- **Antes (medido en `interfaz-raul-martin`, sin tocar nada):** el catálogo `frontend/src/components/ui/` tiene **5 piezas** (`alert`, `button`, `card`, `input`, `label`); `frontend/src/index.css` declara **59 valores con nombre** (`grep -c "^  --"`); el botón declara **6 variantes** (`default`, `destructive`, `outline`, `secondary`, `ghost`, `link`) y **8 tamaños** (`default`, `xs`, `sm`, `lg`, `icon`, `icon-xs`, `icon-sm`, `icon-lg`); y hay **0 colores a pelo** en `frontend/src/` fuera de `index.css`: 0 hexadecimales (`#1D4ED8`), 0 clases de paleta cruda (`bg-blue-600`) y 0 literales `rgb()/hsl()/oklch()`.
- **Después (medido tras una sola pasada):** la barra quedó **en parte dentro y en parte fuera del catálogo**: `components/ui/` pasa de 5 a **6 piezas** (`progress.tsx`, traída con `npx shadcn@latest add progress`) y la composición con el texto («X de Y hechas · Z%») vive fuera, en `components/task-progress.tsx`. Valores con nombre en `index.css`: siguen en **59** (no añadió ninguno) y la barra usa solo tokens (`bg-primary`, `bg-primary/20`, `bg-background`, `text-muted-foreground`). Botón sin tocar: sigue con **6 variantes y 8 tamaños**. Colores a pelo en `frontend/src/` (fuera de `index.css`): **0 antes, 0 después**, es decir 0 hexadecimales, 0 clases de paleta cruda y 0 literales `rgb()/hsl()/oklch()`. No reutilizó ninguna pieza existente del catálogo (ni `Card` para el contenedor, que dibujó con `div` y clases sueltas). Ojo: el generador de shadcn escribió `import { cn } from "cn"` y añadió un paquete npm `cn` a `package.json`; lo corregí a `@/lib/utils` y lo desinstalé (única intervención a mano).

## 2. Qué creo que decidió eso

- **Lo observado:** no reutilizó ninguna de las 5 piezas originales del catálogo. El contenedor lo replica a mano con utilidades de Tailwind (`bg-background rounded-lg border p-4`), haciendo lo mismo que `Card` pero sin usarlo, aunque `Card` existe y otras pantallas la importan. Del catálogo solo reutiliza `Progress`, la pieza que él mismo acababa de añadir.
- _Pendiente: la deducción de por qué, mirando qué tenía delante el agente al escribir (`CLAUDE.md`, `components.json`, `button.tsx`, `index.css`...). Si el resultado contradice lo que esperaba tras las lecciones, se escribe tal cual._

## 3. Qué avisó el guardarraíl y qué no pudo ver

- _Pendiente: el hook de color a pelo y la regla en `CLAUDE.md` aún no están montados (en `.claude/hooks/` solo existen `datos-que-no-salen.sh` y `sin-borrar-datos.sh`). Cuando estén: qué contestó al pedirle a propósito un azul a pelo, y qué quedó fuera de su alcance por no ser mecánico._
