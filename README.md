# Uplands

Puzzle isométrico de islas flotantes. Eres un viajero con una mochila cohete: recoge todos los bidones de
combustible de la isla moviéndote en 4 direcciones y despega hacia el siguiente salto. Los bloques se caen
cuando los dejas, así que hay que planear el camino.

Todo el juego vive en un solo archivo, `index.html` (Three.js 0.128 desde CDN, sonido sintetizado con Web Audio,
fuente Anak Bijak incrustada). Para jugar, abre `index.html` en el navegador o sírvelo con cualquier servidor estático:

```bash
npx serve .
```

Versión publicada: <https://hardwork91.github.io/uplands>. Añade `#dev` a la dirección para desbloquear todos los niveles.

## Reglas

- Te mueves en 4 direcciones (en pantalla, las diagonales ↗ ↘ ↙ ↖).
- Cada bloque tiene un número de **pasos**: entrar gasta uno. Los pasos de más se ven como **capas** apiladas;
  al salir del bloque pierde la de arriba, y cuando ya no le quedan, cae entero.
- Cada bloque lleva como máximo **1 bidón de combustible**, que se recoge la primera vez que lo pisas.
- El bloque de inicio cae en cuanto sales de él.
- Pierdes si te quedas sin movimientos, si resbalas por el hielo al vacío o si se acaba el tiempo.
- Ganas al recoger todos los bidones: el tanque se llena y despegas.

## Tipos de bloque

| Ficha | Bloque | Comportamiento |
|---|---|---|
| `S` | Inicio | Sin bidón; cae al salir |
| `1`–`9` | Normal | Con bidón y ese número de pasos. Los de 2 o más solo aparecen en cruces |
| `.` | Hueco | No existe |
| `#` | Piedra | Nunca cae, se puede pisar todas las veces que quieras y no tiene bidón |
| `^ v < >` | Sentido único | 1 paso, sin bidón. Solo se entra moviéndose en la dirección de la flecha; vallas en los otros lados |
| `+` / `+2` | Hielo | 1 o 2 pasos. Resbalas al bloque siguiente; si detrás hay un hueco, caes |
| `a`, `b` | Portal | Entras por uno y sales por el de su mismo color; ambos desaparecen |
| `K1`–`K3` | Interruptor | 1 paso, sin bidón. Al pisarlo abre todas las barreras de su color |
| `L1`–`L3` | Barrera | 1 paso, con bidón. Cerrada hasta pulsar su interruptor |

Cada bloque especial se explica con una animación la primera vez que aparece, y todas se pueden ver desde
**Bloques** en la pantalla de inicio.

## Tiempo, estrellas y monedas

- Al empezar, el viajero aterriza con una cuenta atrás (Preparados, Listos, ¡Ya!); el tiempo corre desde el «¡Ya!».
- La barra de tiempo tiene 3 estrellas: 3 si terminas con más del 60 % del tiempo, 2 con más del 35 %,
  1 con más del 15 % y 0 si no. Si se acaba el tiempo, pierdes.
- Monedas: 5 por pasar un nivel por primera vez, 10 por cada estrella que mejora tu récord y 25 por cada logro oculto.
- Ayudas (el primer uso de cada una es gratis):
  - **Pista** (15): una flecha amarilla marca los bloques que aún llevan a una solución.
  - **Deshacer** (40): vuelve un movimiento atrás, también el tiempo.
  - **Lento** (20): el mundo y el tiempo van a mitad de velocidad durante 15 s.
  - **Pasar**: completa el nivel al momento (herramienta de pruebas).

## Mundos y mapa

- 3 mundos: **Cielo** (13 niveles), **Dunas** (12) y **Escarcha** (12). Cada nivel desbloquea el siguiente.
- El mapa es un camino de islas en forma de serpiente que sube por los tres mundos. Cada nivel es un interruptor
  con sus estrellas; solo se ven los próximos 5 niveles y los siguientes se pierden entre las nubes.

## Controles

| Acción | Teclado | Táctil / ratón |
|---|---|---|
| Moverse | Flechas o WASD | Deslizar o tocar un bloque vecino |
| Pausa | Esc o P | Botón de pausa |
| Reiniciar | R | Desde la pausa |
| Pista | H | Botón Pista |
| Deshacer | U | Botón Deshacer |
| Lento | L | Botón Lento |
| Silenciar | M | Ajustes |

## Editor de niveles

Desde **Editor** en la pantalla de inicio: se pinta sobre la vista 3D con una paleta de bloques, en tableros
de 3 × 3 a 9 × 9. Tiene girar, vaciar, deshacer y rehacer (Ctrl+Z / Ctrl+Shift+Z), un generador de mapas
aleatorios con solución y control de ocupación, copiar y cargar JSON y probar el nivel. Siempre indica si el
mapa tiene solución y en cuántos movimientos.

Formato JSON de un nivel:

```json
{ "name": "Roca firme", "world": "cielo", "time": 34,
  "rows": [". . . 1 1 .", ". . . 1 1 .", "S 1 1 # 1 .", ". . . 1 . 1", ". . . 1 1 1"] }
```

## Herramientas de niveles (`tools/`)

Requieren Node.js.

```bash
node tools/check-levels.js
```

Comprueba que cada nivel de `index.html` tiene solución y cuenta soluciones y callejones sin salida.

```bash
node tools/generate.js '{"W":6,"H":6,"len":[20,24],"maxV":2,"ice":1,"portal":1,"key":1,"locksPerKey":1,"oneway":1,"twos":2}' 7
```

Genera niveles candidatos a partir de un recorrido válido (sin volver sobre tus pasos, capas solo en cruces)
y los ordena por dificultad (menos soluciones y más callejones primero).
