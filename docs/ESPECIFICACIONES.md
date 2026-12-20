# Especificaciones — Café en Apuros v0.6.3

## 1. Resumen

| Campo | Valor |
|---|---|
| Tipo | Minijuego casual de tiempo/precisión |
| Plataforma | Navegador (móvil primero, escritorio compatible) |
| Tecnología | HTML5 + CSS + JavaScript vanilla, SVG inline, Web Audio |
| Entrega | Un único `index.html` (~51 KB, ~790 líneas) |
| Dependencias | Ninguna (sin CDN, sin build, offline) |
| Idioma | Español (`lang="es"`) |
| Persistencia | `localStorage` |
| Orientación | Vertical; contenedor `max-width: 480px` |

## 2. Mecánica

### 2.1 Entidades
- **Ingredientes:** `bean` (Granos), `milk` (Leche), `choc` (Chocolate).
- **Bebidas:** Espresso `{bean:2}`, Latte `{bean:1, milk:2}`, Moka `{bean:1, milk:1, choc:1}`.
- **Pedido (ticket):** `{id, drink, recipe, by}`; `by` = índice de taza que lo reservó (o `null`).
- **Taza:** `{contents, status, t, order, drink}`; máximo 4 unidades (`maxUnits`).

### 2.2 Estados de la taza
```
empty → building → brewing → ready → spilled
          │           │         │        │
          └───────────┴─────────┴────────┴─► trash → empty
                                  └─ serve ─► empty
```
- `empty`/`building`: se añaden ingredientes.
- `building → brewing` (**HACER**): exige un ticket libre con receta **idéntica** (`same`); si no, evento `bad_match` (✗ rojo).
- `brewing`: llena durante `tFill` (4 s) hasta la línea ideal.
- `ready` (**¡YA!**): sigue llenando; `t` = error respecto al ideal. Al llegar a `tWindow` pasa a `spilled`.
- `spilled`: rompe la racha y libera el ticket. Solo se puede tirar.
- `serve`: puntúa, retira el ticket, reinicia la taza y rellena la cola.

Los tickets **no se mueven** mientras se preparan: solo se reservan y se completan al entregar. Tirar una taza libera su ticket.

### 2.3 Niveles

Todos: `time` 120 s, `tFill` 4000 ms, `maxUnits` 4. Tickets visibles = `stations + 1`.

| Nivel | Cafés | Tazas | `tWindow` | Mezcla (espresso / latte / moka) |
|---|---|---|---|---|
| 1 | 30 | 3 | 3000 ms | 5 / 3 / 2 |
| 2 | 38 | 4 | 2600 ms | 4 / 3 / 3 |
| 3 | 41 | 4 | 2200 ms | 3 / 3.5 / 3.5 |
| 4 | 45 | 5 | 1900 ms | 2 / 4 / 4 |
| 5 | 51 | 5 | 1600 ms | 1 / 4.5 / 4.5 |

Los valores están marcados en el código como **«por calibrar»**.

### 2.4 Puntuación
- Por taza: `round(1000 × max(0, 1 − error / tWindow))`.
- Racha: error ≤ 350 ms suma 1; si no, se reinicia a 0. Bono = `min(max(racha−1,0), 8) × 25`.
- Etiquetas: **¡Perfecto!** ≤ 350 ms · **Bien** ≤ 700 ms · **Tarde** > 700 ms.
- Bono de tiempo al ganar: `20 × segundos restantes`.
- Puntos se acumulan entre niveles (`carry`); al perder se reinician.

### 2.5 Victoria / derrota
- **Gana** el nivel al entregar `required` cafés.
- **Pierde** si `t_left` llega a 0; vuelve al nivel 1.
- Tras el nivel 5: «¡Completaste los 5 niveles!».
- Pausa automática si la pestaña pierde visibilidad.

## 3. Arquitectura

```
index.html
├─ <style>            Tema CSS (variables --ink, --brick, --teal…), layout flex, animaciones
├─ <svg defs>         Símbolos: i-bean, i-milk, i-choc, i-cup, i-trash
├─ #app               HUD · #tickets · #machine/#stations · #shelf · #overlay · #dbg
└─ <script>
   ├─ CONFIG          Ingredientes, bebidas, niveles, puntuación
   ├─ Core            (#CORE-START/END) Lógica pura y determinista
   └─ IIFE de UI      Fx (audio/vibración) · registro · geometría SVG · eventos · overlays · render · bucle
```

### 3.1 Core (API)
`Core.create(level, seed, cfg)` devuelve `{state, start, addIngredient, startBrew, serve, trash, pause, resume, tick}`. Cada acción devuelve una lista de **eventos** (`added`, `cup_full`, `brew_started`, `bad_match`, `coffee_ready`, `served`, `spilled`, `trashed`, `level_won`, `level_lost`) que la UI consume. PRNG: `mulberry32(seed)`. Sin acceso a DOM → testeable en Node extrayendo el bloque entre marcadores.

### 3.2 UI
- Bucle `requestAnimationFrame`, `dt` limitado a 50 ms.
- Render por diferencias (firma de contenido por taza, clases de estado por `data-s`).
- Entrada con `pointerdown` (sin retardo táctil); `touch-action: manipulation`, selección de texto desactivada.
- Layout de tazas fijo (`MAXC` = 5 huecos en 3 columnas); las no usadas se atenúan (`.off`) y «despiertan» al subir de nivel.
- Audio sintetizado con Web Audio (osciladores), sin archivos; vibración vía `navigator.vibrate`.
- Todo el arte son SVG inline (sin imágenes externas).

### 3.3 Persistencia (`localStorage`)
| Clave | Contenido |
|---|---|
| `cafe_best` | `{score, lvl}` — mejor puntaje y niveles superados |
| `cafe_log` | Últimas 40 partidas (solo útil en modo dev) |
| `cafe_dev` | `"1"` si el modo desarrollo está activo |

Accesos protegidos con `try/catch` (funciona en modo privado).

## 4. Herramientas de desarrollo

- `?dev` o botón en pantalla de inicio/pausa → registra métricas por partida y permite **copiar JSON** o borrar.
- Métricas: toques, errores, tiros, rebose, pausas, precisión (perfect/good/late), reacción, tiempo de armado, utilización/ociosidad de tazas, ritmo por cuartos de nivel, detalle por taza.
- `?debug` → panel para forzar nivel, `tFill` y duración.
- `?seed=N` → partidas reproducibles (semilla = N + índice de nivel).
- Ganchos de consola: `window.__game()`, `__flow()`, `__runs()`.

## 5. Compatibilidad y requisitos
- Navegadores con `dvh`, `clamp()`, `inset`, SVG `<use href>`, `ResizeObserver` (opcional), Pointer Events.
- Sin requisitos de red.
- Accesibilidad: botones con `aria-label`; el juego depende de color + texto + iconos (no solo color). Sin soporte de lector de pantalla para el estado de las tazas.

## 6. Limitaciones conocidas / ideas
- Niveles y puntuación sin calibrar con datos reales (usar `?dev` para recoger).
- Sin PWA (`manifest`/service worker): no instalable aún.
- Sin pruebas automatizadas versionadas (el Core está preparado para ello).
- Sin modo infinito, tienda ni más ingredientes.
- Licencia sin definir.
