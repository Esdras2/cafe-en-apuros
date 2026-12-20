# ☕ Café en Apuros

Minijuego casual de cafetería para móvil y escritorio. Prepara pedidos con los ingredientes correctos, llena varias tazas a la vez y **detén el café justo en la línea punteada** para ganar más puntos. Si te pasas, la taza rebosa.

> Versión actual: **0.6.3** · Un solo archivo HTML, sin dependencias, sin build, funciona offline.

## Jugar

- **Local:** abre `index.html` en cualquier navegador moderno.
- **GitHub Pages:** *Settings → Pages → Deploy from branch → `main` / root*.
- **Móvil:** pensado para vertical (ancho máx. 480 px), con vibración y sonido.

## Cómo se juega

1. Mira los **papelitos** de arriba: muestran con dibujos qué lleva cada pedido.
2. Toca los **frascos** (Granos, Leche, Chocolate) para llenar una taza con la misma receta.
3. Pulsa el botón azul **HACER**: la taza empieza a llenarse.
4. Cuando el botón se ponga verde **¡YA!**, púlsalo para detener y entregar. Cuanto más cerca de la línea punteada, más puntos.
5. Si no lo detienes a tiempo, la taza **rebosa** (botón rojo **TIRAR**) y el pedido queda libre otra vez.

| Bebida | Receta |
|---|---|
| Espresso | 2 granos |
| Latte | 1 grano + 2 leche |
| Moka | 1 grano + 1 leche + 1 chocolate |

Entrega todos los cafés del nivel antes de que se acabe el tiempo (2:00). Hay **5 niveles** con más pedidos, más tazas en paralelo y menos margen para detener. Si pierdes, vuelves al nivel 1.

### Puntuación

- Hasta **1000 pts por taza**, decrece linealmente con el error respecto a la línea ideal.
- **Racha:** entregas con error ≤ 0.35 s seguidas dan +25 pts por cada una desde la 2.ª (tope: 8 × 25).
- **Bono de tiempo:** 20 pts por segundo restante al completar el nivel.

### Controles de teclado

| Tecla | Acción |
|---|---|
| `1` `2` `3` | Añadir Granos / Leche / Chocolate |
| `←` `→` | Elegir taza |
| `Espacio` / `Enter` | HACER / ¡YA! / TIRAR en la taza elegida |
| `T` / `Retroceso` | Tirar taza |
| `P` / `Esc` | Pausa |

## Parámetros de URL

| Parámetro | Efecto |
|---|---|
| `?level=N` | Empieza en el nivel N (1–5) |
| `?seed=N` | Semilla fija para pedidos reproducibles |
| `?dev` | Activa modo desarrollo (registro de partidas, JSON exportable) |
| `?debug` | Panel para cambiar nivel, `tFill` y tiempo |

## Estructura

```
index.html          Juego completo (HTML + CSS + JS)
docs/ESPECIFICACIONES.md   Especificación técnica y de diseño
tests/              Pruebas del Core (Node, sin dependencias)
CHANGELOG.md        Historial de versiones
CONTRIBUTING.md     Guía para contribuir
```

El código está separado dentro del archivo: el bloque `//#CORE-START … //#CORE-END` es la **lógica pura** (sin DOM, determinista con semilla) y el resto es interfaz, audio y registro.

## Pruebas

```
npm test        # o: node --test tests/
```

Requiere Node 18+. Extrae el bloque `CORE-START/END` de `index.html` y lo prueba sin navegador.

## Licencia

Pendiente de definir.
