# Design Document: Flappy Kiro

## Overview

Flappy Kiro es un juego de desplazamiento infinito para navegador, inspirado en Flappy Bird. El jugador controla un personaje fantasma que atraviesa los huecos entre tuberías verdes sincronizando sus saltos. El juego tiene una estética retro/boceto con fondo azul, nubes decorativas y un marcador de puntuación. Se ejecuta íntegramente en el navegador con JavaScript puro y la API HTML5 Canvas, sin dependencias externas ni herramientas de compilación.

### Decisiones de diseño clave

- **Arquitectura de un solo archivo**: Todo el JavaScript va incrustado en línea en `index.html` para garantizar que el juego funcione abriendo un único archivo en cualquier navegador moderno mediante el protocolo `file://`. Se evita `import`/`export` de ES6 porque requiere un servidor y rompe la compatibilidad con `file://`.
- **Módulos basados en clases**: Cada subsistema (GameEngine, Ghost, PipeSystem, CollisionSystem, ScoreSystem, AudioSystem, Renderer) se implementa como una clase de JavaScript dentro del script en línea. Las clases se organizan por orden de dependencia: primero se definen los módulos de nivel inferior (Ghost, PipeSystem) y después los de nivel superior (GameEngine), que los componen.
- **Bucle de juego con delta de tiempo**: El bucle principal usa `requestAnimationFrame` con cálculo del delta de tiempo, de modo que la velocidad de las tuberías (120 px/s) y la gravedad no dependen de la tasa de fotogramas. No se usa un paso de física fijo; los valores de física se expresan en unidades por segundo y se multiplican por el delta de tiempo.
- **Colisión AABB**: Toda la detección de colisiones usa cajas delimitadoras alineadas con los ejes. El Ghost y cada segmento de tubería se representan como rectángulos, y la intersección se comprueba con la prueba estándar de solapamiento por eje de separación.
- **Máquina de estados**: Tres estados explícitos del juego (START, PLAYING, GAME_OVER) gobiernan toda la gestión de entrada, el renderizado y la lógica de actualización. Las transiciones están protegidas por el estado actual.
- **Persistencia en localStorage**: La puntuación máxima se lee al cargar y se escribe al terminar la partida cuando se establece un nuevo récord. La clave es `"flappyKiroHighScore"`.

## Architecture

```mermaid
flowchart TB
    GE["GameEngine: bucle de juego + máquina de estados"]
    G["Ghost: física del jugador"]
    PS["PipeSystem: generación + desplazamiento de tuberías"]
    CS["CollisionSystem: intersección AABB"]
    SS["ScoreSystem: puntuación + localStorage"]
    AS["AudioSystem: reproducción de sonido"]
    R["Renderer: dibujo en Canvas 2D"]
    CV["Canvas 800x600"]
    GP["assets/ghosty.png"]
    JW["assets/jump.wav"]
    PW["assets/point.wav"]
    GOW["assets/game_over.wav"]
    LS["localStorage"]
    RAF["requestAnimationFrame"]
    DOM["Eventos del DOM"]

    GE -->|"actualiza + dibuja"| G
    GE -->|"actualiza + dibuja"| PS
    GE -->|"delega la comprobación"| CS
    GE -->|"lee + escribe"| SS
    GE -->|"dispara sonidos"| AS
    GE -->|"llama a draw"| R
    R -->|"dibuja en"| CV
    R -->|"dibuja el sprite desde"| GP
    AS -->|"reproduce"| JW
    AS -->|"reproduce"| PW
    AS -->|"reproduce"| GOW
    SS -->|"persiste en"| LS
    GE -->|"programa fotogramas"| RAF
    GE -->|"escucha"| DOM

    classDef module fill:#e8f0fe,stroke:#4a6fa5,color:#111
    classDef asset fill:#fff4e0,stroke:#b8860b,color:#111
    classDef api fill:#e6f4ea,stroke:#2e7d32,color:#111
    class GE,G,PS,CS,SS,AS,R,CV module
    class GP,JW,PW,GOW asset
    class LS,RAF,DOM api
```

### Orden de dependencia de los módulos

Los módulos se definen en el siguiente orden dentro del script en línea para satisfacer el hoisting de clases y los requisitos de dependencia de JavaScript:

1. **Constantes de configuración**: dimensiones del canvas, valores de física, parámetros de las tuberías
2. **AudioSystem**: envuelve los objetos `Audio` y gestiona los fallos de carga
3. **ScoreSystem**: gestiona el estado de la puntuación y la persistencia en localStorage
4. **Ghost**: entidad del jugador con posición, velocidad y caja delimitadora
5. **PipeSystem**: genera y desplaza pares de tuberías y gestiona su ciclo de vida
6. **CollisionSystem**: funciones puras de intersección AABB
7. **Renderer**: todas las operaciones de dibujo en Canvas 2D
8. **GameEngine**: coordinador de nivel superior que compone todos los módulos, ejecuta el bucle de juego y gestiona la máquina de estados

### Máquina de estados

```mermaid
stateDiagram-v2
    [*] --> START
    START --> PLAYING : Entrada de salto (Espacio/Clic/Toque)
    PLAYING --> GAME_OVER : Colisión detectada O el Ghost toca el borde superior/inferior
    GAME_OVER --> PLAYING : Entrada de reinicio (restablece puntuación, tuberías y posición del Ghost; solo se acepta cuando termina la secuencia de muerte)
```

### Bucle de juego

El bucle de juego se ejecuta mediante `requestAnimationFrame` y sigue esta secuencia en cada fotograma:

```mermaid
sequenceDiagram
    participant RAF as requestAnimationFrame
    participant GE as GameEngine
    participant G as Ghost
    participant PS as PipeSystem
    participant CS as CollisionSystem
    participant SS as ScoreSystem
    participant R as Renderer

    RAF->>GE: callback(timestamp)
    GE->>GE: calcular deltaTime = (timestamp - lastTime) / 1000
    GE->>GE: limitar deltaTime (máx. ~33 ms para evitar la espiral de la muerte)

    alt Estado == PLAYING
        GE->>G: update(deltaTime)
        G->>G: aplicar gravedad a la velocidad
        G->>G: actualizar posición a partir de la velocidad
        GE->>PS: update(deltaTime)
        PS->>PS: mover todas las tuberías a la izquierda
        PS->>PS: eliminar las tuberías fuera de pantalla
        PS->>PS: generar una tubería nueva si transcurrió el intervalo
        GE->>CS: checkCollisions(Ghost, pipes)
        GE->>SS: updateScore(Ghost, pipes)
        alt Tubería superada (puntuación incrementada)
            GE->>AudioSystem: playPointSound()
        end
        alt Colisión o contacto con un límite
            GE->>GE: transición a GAME_OVER
            GE->>SS: updateHighScore()
            GE->>AudioSystem: playGameOverSound()
        end
    end

    GE->>R: render(state, Ghost, pipes, score)
    R->>R: dibujar fondo
    R->>R: dibujar nubes
    R->>R: dibujar tuberías
    R->>R: dibujar Ghost
    R->>R: dibujar barra de puntuación
    GE->>RAF: requestAnimationFrame(callback)
```

## Components and Interfaces

### GameEngine

El coordinador central. Posee las instancias de todos los subsistemas, ejecuta el bucle de juego, gestiona las transiciones de estado y enruta la entrada.

```javascript
class GameEngine {
  constructor(canvas, assets)
  start()          // inicia el bucle de juego, inicializa en el estado START
  handleInput()    // enruta la entrada según el estado actual
  update(dt)       // delega las actualizaciones en Ghost, PipeSystem, ScoreSystem cuando está en PLAYING
  render()         // delega en Renderer
  transitionTo(newState)  // transición de la máquina de estados con efectos secundarios
  reset()          // restablece puntuación, tuberías y fantasma al estado inicial para reiniciar
}
```

**Comportamientos clave:**
- En `handleInput` con estado START: pasar a PLAYING y aplicar el impulso de salto al Ghost.
- En `handleInput` con estado GAME_OVER: llamar a `reset()`, pasar a PLAYING y aplicar el impulso de salto.
- En `handleInput` con estado PLAYING: aplicar el impulso de salto al Ghost y reproducir el sonido de salto.
- Guarda `lastTime` para calcular el delta de tiempo, limitado a un máximo para evitar grandes saltos de tiempo tras cambiar de pestaña.

### Ghost

El personaje controlado por el jugador, con física.

```javascript
class Ghost {
  constructor(x, y, width, height)
  reset()           // vuelve a la posición y velocidad iniciales
  applyJump()       // establece el impulso de velocidad ascendente
  update(dt)        // aplica la gravedad y actualiza la posición
  getBoundingBox()  // devuelve {x, y, width, height} para la colisión
}
```

**Constantes de física:**
- `GRAVITY`: 900 px/s² (aceleración hacia abajo)
- `JUMP_IMPULSE`: -350 px/s (velocidad ascendente establecida al saltar)
- Posición inicial: x=400 (centro horizontal), y=300 (50 % de la altura del canvas)
- Caja delimitadora: 40×40 px (derivada de las proporciones del sprite del fantasma)

### PipeSystem

Gestiona el ciclo de vida de los pares de tuberías: generación, movimiento y eliminación.

```javascript
class PipeSystem {
  constructor(canvasWidth, canvasHeight)
  update(dt)                        // mueve las tuberías, elimina las que salen de pantalla y genera nuevas
  getActivePipes()                  // devuelve el arreglo de objetos PipePair activos
  reset()                           // elimina todas las tuberías
  spawnPipePair()                   // crea un nuevo PipePair en el borde derecho
}
```

**Parámetros de generación de tuberías:**
- Intervalo de generación: 1,5 segundos
- Ancho del cuerpo de la tubería: 60 px
- Ancho de la tapa de la tubería: 68 px (8 px más ancha que el cuerpo, centrada)
- Alto de la tapa de la tubería: 20 px
- Tamaño del hueco: 150 px (fijo)
- Y del centro del hueco: aleatorio entre 75 y 225 px desde la parte superior
- Velocidad de desplazamiento: 120 px/s (hacia la izquierda)
- Posición de generación: x = ancho del canvas (800), de modo que la tubería entra por el borde derecho

### CollisionSystem

Funciones puras de intersección de cajas delimitadoras alineadas con los ejes. Sin estado interno.

```javascript
class CollisionSystem {
  static aabbIntersect(boxA, boxB)          // devuelve un booleano
  static checkGhostPipes(ghostBox, pipes)   // devuelve un booleano (true si hay alguna colisión)
  static checkBoundaries(ghostBox, canvas)  // devuelve 'top', 'bottom' o null
}
```

### ScoreSystem

Gestiona la puntuación actual, la puntuación máxima y la persistencia en localStorage.

```javascript
class ScoreSystem {
  constructor()
  reset()                    // pone la puntuación actual en 0
  getCurrentScore()          // devuelve la puntuación actual
  getHighScore()            // devuelve la puntuación máxima almacenada
  checkPipePassed(ghost, pipePair)  // devuelve true si el fantasma pasó el centro de la tubería (por primera vez)
  updateHighScore()         // compara la puntuación actual con la máxima, la actualiza si es mayor y la persiste
  loadHighScore()           // lee de localStorage, con valor por defecto 0 si es inválido
}
```

**Detalles de localStorage:**
- Clave: `"flappyKiroHighScore"`
- Valor: entero (la puntuación máxima)
- Al cargar: convertir a entero; si es `NaN` o negativo, usar 0 por defecto
- Al terminar la partida: si `currentScore > highScore`, asignar `highScore = currentScore` y escribirlo en localStorage

### AudioSystem

Envuelve los objetos `HTMLAudioElement` y gestiona con elegancia los fallos de reproducción.

```javascript
class AudioSystem {
  constructor(jumpSrc, pointSrc, gameOverSrc)
  playJump()           // reproduce el sonido de salto
  playPoint()          // reproduce el sonido de punto
  playGameOver()       // reproduce el sonido de fin de juego
  // Los fallos de audio se capturan y se ignoran en silencio
}
```

**Gestión de errores:**
- Cada llamada a `play()` está envuelta en try/catch
- Si el elemento de audio no está cargado o el navegador bloquea la reproducción automática, el juego continúa sin interrupción
- `currentTime` se restablece a 0 antes de cada reproducción para permitir reactivaciones rápidas

### Renderer

Todas las operaciones de dibujo en Canvas 2D. Sin estado más allá de la referencia al contexto del canvas.

```javascript
class Renderer {
  constructor(ctx, canvasWidth, canvasHeight, ghostImage)
  render(state, ghost, pipes, currentScore, highScore)
  drawBackground()
  drawClouds()
  drawPipePair(pipePair)
  drawGhost(ghost)
  drawScoreBar(currentScore, highScore)
  drawStartScreen()
  drawGameOverScreen()
}
```

**Orden de capas del renderizado (de atrás hacia delante):**
1. Fondo azul (relleno de todo el canvas)
2. Nubes blancas (posiciones fijas)
3. Tuberías (cuerpo verde + tapa verde)
4. Sprite del Ghost
5. Barra de puntuación (barra oscura en la parte inferior con "Score: X | High: Y")

## Data Models

### Estados del juego

```javascript
const GameState = {
  START: 'START',
  PLAYING: 'PLAYING',
  GAME_OVER: 'GAME_OVER'
};
```

### Modelo Ghost

```javascript
Ghost {
  x: number          // posición horizontal (fija en 400)
  y: number          // posición vertical (comienza en 300)
  velocityY: number  // velocidad vertical (px/s)
  width: number       // ancho de la caja delimitadora (40)
  height: number      // alto de la caja delimitadora (40)
}
```

### Modelo PipePair

```javascript
PipePair {
  x: number           // posición x del borde izquierdo (comienza en el ancho del canvas)
  gapCenterY: number  // centro vertical del hueco (rango 75-225)
  gapSize: number      // fijo en 150
  width: number        // ancho del cuerpo de la tubería (60)
  capWidth: number     // ancho de la tapa de la tubería (68)
  capHeight: number    // alto de la tapa de la tubería (20)
  scored: boolean      // si el fantasma ya pasó el centro de esta tubería (para la puntuación)
}
```

### Constantes de configuración

```javascript
const CONFIG = {
  CANVAS_WIDTH: 800,
  CANVAS_HEIGHT: 600,
  GHOST: {
    X: 400,
    Y: 300,
    WIDTH: 40,
    HEIGHT: 40
  },
  PHYSICS: {
    GRAVITY: 900,        // px/s²
    JUMP_IMPULSE: -350,  // px/s
    MAX_FALL_SPEED: 700  // velocidad terminal (px/s)
  },
  PIPES: {
    WIDTH: 60,
    CAP_WIDTH: 68,
    CAP_HEIGHT: 20,
    GAP_SIZE: 150,
    GAP_MIN_Y: 75,
    GAP_MAX_Y: 225,
    SPEED: 120,           // px/s
    SPAWN_INTERVAL: 1.5   // segundos
  },
  STORAGE_KEY: 'flappyKiroHighScore',
  CLOUDS: [
    { x: 100, y: 80, size: 40 },
    { x: 500, y: 120, size: 30 },
    { x: 300, y: 200, size: 25 }
  ]
};
```

## Correctness Properties

*Una propiedad es una característica o comportamiento que debe cumplirse en todas las ejecuciones válidas de un sistema; en esencia, un enunciado formal de lo que el sistema debe hacer. Las propiedades sirven de puente entre las especificaciones legibles por personas y las garantías de corrección verificables por máquina.*

### Property 1: El impulso de salto restablece la velocidad

*Para cualquier* velocidad actual, cuando se activa una acción de salto, la velocidad vertical del Ghost DEBERÁ establecerse exactamente en `JUMP_IMPULSE`, independientemente del valor de velocidad anterior.

**Validates: Requirements 2.1**

### Property 2: La gravedad acelera de manera uniforme

*Para cualquier* velocidad `v` y delta de tiempo `dt`, aplicar la gravedad produce una nueva velocidad `v' = v + GRAVITY * dt`. El cambio de velocidad depende únicamente de `dt`, no de la velocidad actual.

**Validates: Requirements 2.2**

### Property 3: La actualización de posición sigue a la velocidad

*Para cualquier* posición `y`, velocidad `v` y delta de tiempo `dt`, la posición actualizada es `y' = y + v * dt`. El cambio de posición es proporcional tanto a la velocidad como al tiempo transcurrido.

**Validates: Requirements 2.3**

### Property 4: Corrección de la detección de límites

*Para cualquier* posición del Ghost, la comprobación de límites devuelve `'top'` si el borde superior de la caja delimitadora del Ghost está en `y=0` o por encima, devuelve `'bottom'` si el borde inferior está en `y=600` o por debajo, y devuelve `null` en otro caso. Una posición exactamente en el límite se trata como una infracción.

**Validates: Requirements 2.4, 4.3, 4.4**

### Property 5: Invariante de los límites del hueco de las tuberías

*Para cualquier* PipePair generado, la Y del centro del hueco está dentro de `[75, 225]` píxeles desde la parte superior del canvas, y el tamaño del hueco es exactamente de `150` píxeles. Esto se cumple en todas las generaciones aleatorias.

**Validates: Requirements 3.2**

### Property 6: Movimiento y ciclo de vida de las tuberías

*Para cualquier* PipePair con posición del borde izquierdo `x` y delta de tiempo `dt`, tras una actualización la nueva posición es `x' = x - SPEED * dt` (con `SPEED = 120`). Cuando `x' + width < 0`, el PipePair se elimina de la lista activa. Se generan nuevos PipePairs en el borde derecho cuando `spawnTimer >= SPAWN_INTERVAL` (1,5 s).

**Validates: Requirements 3.1, 3.3, 3.4**

### Property 7: Invariante de las dimensiones de las tuberías

*Para cualquier* PipePair, el ancho del cuerpo es de `60` píxeles, el ancho de la tapa es de `68` píxeles (más ancha que el cuerpo) y el alto de la tapa es de `20` píxeles. La tapa se sitúa en el extremo de cada segmento de tubería que da al hueco.

**Validates: Requirements 3.5**

### Property 8: Corrección de la colisión AABB

*Para cualquier* caja delimitadora del Ghost y cualquier conjunto de cajas delimitadoras de tuberías, la comprobación de colisión devuelve `true` si y solo si la caja del Ghost se solapa con al menos la caja de una tubería. Dos cajas se solapan si y solo si se intersectan simultáneamente en el eje x y en el eje y. La comprobación abarca todas las tuberías visibles dentro de los límites del canvas.

**Validates: Requirements 4.1, 4.2**

### Property 9: Incremento de puntuación al pasar una tubería

*Para cualquier* PipePair sin puntuar, cuando la posición horizontal del Ghost alcanza o supera el centro del PipePair (`ghost.x >= pipe.x + pipe.width / 2`), la puntuación actual se incrementa exactamente en `1` y el PipePair se marca como puntuado. Cada PipePair incrementa la puntuación como máximo una vez.

**Validates: Requirements 5.1**

### Property 10: La puntuación máxima es el máximo

*Para cualquier* puntuación actual `c` y puntuación máxima almacenada `h`, tras llamar a `updateHighScore()`, la nueva puntuación máxima es `max(c, h)`. La puntuación máxima nunca disminuye.

**Validates: Requirements 5.3**

### Property 11: Validación de la carga de la puntuación máxima

*Para cualquier* valor almacenado en localStorage bajo la clave `"flappyKiroHighScore"`, la puntuación máxima cargada es el entero analizado si es un entero no negativo válido, o `0` si el valor falta, es `NaN`, es negativo o no es numérico.

**Validates: Requirements 5.5**

### Property 12: Resiliencia ante fallos de audio

*Para cualquier* estado del juego, si `AudioSystem.play()` lanza un error (por recursos faltantes, restricciones del navegador u otros fallos), el GameEngine captura el error y continúa funcionando sin interrupción. El estado del juego, la puntuación y la física no se ven afectados por los fallos de audio. Esto se aplica a los tres efectos de sonido: salto, punto y fin de juego.

**Validates: Requirements 6.4**

### Property 13: Invariante de reinicio tras el fin del juego

*Para cualquier* juego en el estado GAME_OVER con puntuación y configuración de tuberías arbitrarias, tras una acción de reinicio: la puntuación actual es `0`, la lista de tuberías activas está vacía, el Ghost está en su posición inicial `(400, 300)` con velocidad cero y el estado del juego es `PLAYING`.

**Validates: Requirements 7.4**

### Property 14: Conservación de la relación de aspecto al cambiar el tamaño

*Para cualquier* dimensión de la ventana del navegador, cuando el canvas se escala para ajustarse al espacio disponible, la relación de aspecto renderizada se mantiene en `800:600` (4:3). El canvas se escala mediante CSS (propiedades de estilo width/height) mientras la resolución interna permanece en `800x600`.

**Validates: Requirements 9.3**

## Error Handling

### Fallos de carga de recursos

Si algún recurso (ghosty.png, jump.wav, point.wav, game_over.wav) no se carga:
- El GameEngine muestra un mensaje de error en el canvas (p. ej., "Failed to load game assets. Please refresh the page.")
- La inicialización se detiene: no se inicia el bucle de juego
- El mensaje de error sustituye a la pantalla START

### Fallos de reproducción de audio

Si `HTMLAudioElement.play()` falla (política de reproducción automática del navegador, archivo faltante, error de decodificación):
- El error se captura en un bloque try/catch dentro de los métodos `AudioSystem.play*()`
- El juego continúa sin interrupción: sin cambio de estado y sin bloqueo
- No se muestra ningún mensaje de error al usuario (fallo silencioso por diseño, según el requisito 6.3)

### Fallos de localStorage

Si localStorage no está disponible (navegación privada, cuota excedida, deshabilitado):
- `ScoreSystem.loadHighScore()` captura el error y usa 0 como puntuación máxima por defecto
- `ScoreSystem.updateHighScore()` captura el error y conserva la puntuación máxima en memoria (la persistencia es de mejor esfuerzo)
- El juego funciona con normalidad; solo se ve afectada la persistencia entre sesiones

### Limitación del delta de tiempo

Si la pestaña del navegador pasa a segundo plano y `requestAnimationFrame` se pausa:
- Al reanudar, el delta de tiempo podría ser muy grande (segundos o minutos)
- El GameEngine limita el delta de tiempo a un máximo de `~33 ms` (aproximadamente 2 fotogramas a 60 fps) para evitar el efecto túnel de la física (que el Ghost atraviese las tuberías en un solo fotograma)
- Esto evita la "espiral de la muerte", en la que deltas de tiempo grandes provocan actualizaciones cada vez más lentas

### Valores inválidos en localStorage

Si la puntuación máxima almacenada no es un entero no negativo válido:
- `NaN`, `undefined`, `null`, los números negativos y las cadenas no numéricas dan como resultado una puntuación máxima por defecto de `0`
- El valor inválido no se sobrescribe hasta que se consigue una nueva puntuación máxima válida jugando

## Nice-to-Have Visual Effects

Los siguientes efectos son mejoras opcionales. Comparten una única línea de tiempo secuenciada que se dispara al terminar la partida:

```
Fotograma 0 ──────── ~400 ms ──────── ~400 ms + 1500 ms
│                        │                        │
│  Destello blanco       │  Salida del fantasma    │
│  (capa sobre todo      │  (asciende + se         │
│  el canvas)            │  desvanece)             │
│  se desvanece de 1 → 0 │                         │
│                        │  El título GAME_OVER    │
│                        │  aparece progresivamente│
│                        │  al mismo tiempo        │
└────────────────────────┴─────────────────────────┘
```

### Efecto de destello de muerte (Requisito 11)

Cuando el juego pasa a GAME_OVER, el Renderer superpone un rectángulo blanco que cubre todo el canvas con opacidad total (`alpha = 1.0`). En unos 300–500 ms, el alfa disminuye hasta 0 (usando `globalAlpha` o un relleno rgba). El fantasma permanece estático durante el destello. No se acepta entrada de reinicio durante esta fase.

**Adiciones al Renderer:**
- `flashAlpha`: number (0,0–1,0), inicializado en 1,0 al terminar la partida
- `drawFlash()`: rellena el canvas con `rgba(255, 255, 255, flashAlpha)`; se llama después de todas las demás capas cuando `flashAlpha > 0`
- Se controla con `flashAlpha -= FLASH_FADE_RATE * dt` en cada fotograma hasta que llega a 0

### Animación de muerte (Requisito 10)

Una vez completado el destello (`flashAlpha === 0`), el Ghost entra en una fase de salida volando: su posición Y disminuye (se mueve hacia arriba) a velocidad fija mientras su opacidad baja de 1,0 a 0,0. Simultáneamente, el título de la pantalla GAME_OVER aparece progresivamente (opacidad de 0 a 1). La animación dura como máximo 1,5 segundos.

**Adiciones al modelo Ghost (estado de animación):**
- `isDying`: boolean, verdadero mientras se ejecuta la animación de salida
- `dyingOpacity`: number (0,0–1,0), controla la transparencia del sprite
- `dyingVelocityY`: velocidad ascendente constante (p. ej., −200 px/s) durante la animación

**Adiciones al Renderer:**
- `drawGhost(ghost)`: cuando `ghost.isDying`, usa `globalAlpha = ghost.dyingOpacity` antes de dibujar el sprite
- `gameOverTitleAlpha`: number (0,0–1,0), controla la aparición progresiva del título durante la animación
- `drawGameOverScreen()`: usa `gameOverTitleAlpha` para la opacidad del título; los botones aparecen solo después de completarse la animación

**Flujo del GameEngine durante la secuencia de muerte:**
1. Transición a GAME_OVER → iniciar el destello (`flashAlpha = 1.0`)
2. El destello se desvanece → cuando `flashAlpha === 0`, activar `ghost.isDying = true` y comenzar a aumentar `gameOverTitleAlpha`
3. El Ghost sale de la pantalla o `dyingOpacity === 0` → bloquear la animación como completada, mostrar la pantalla GAME_OVER completa y aceptar la entrada de reinicio

**Notas de implementación de la secuencia de muerte:**
- La secuencia de muerte es una subfase de GAME_OVER, no un cuarto `GameState` (el Requisito 7.1 permite exactamente tres estados).
- La rama de actualización del bucle principal, exclusiva de `PLAYING`, no la cubre, por lo que `GameEngine.update(dt)` debe seguir avanzando `flashAlpha`, `ghost.dyingOpacity`, la posición Y del Ghost y `gameOverTitleAlpha` mientras el estado sea GAME_OVER.
- `GameEngine.reset()` y `Ghost.reset()` deben borrar todo el estado de los efectos de muerte (`flashAlpha = 0`, `isDying = false`, `dyingOpacity = 1.0`, `gameOverTitleAlpha = 0`); de lo contrario, el Ghost sería invisible tras un reinicio.

## Testing Strategy

### Enfoque de pruebas dual

El juego usa tanto pruebas basadas en propiedades como pruebas basadas en ejemplos y de integración:

**Las pruebas basadas en propiedades** validan propiedades universales de la lógica del juego con muchas entradas generadas aleatoriamente. Cubren el motor de física, la detección de colisiones, la generación de tuberías, la puntuación y la gestión de estados.

**Las pruebas unitarias** verifican ejemplos concretos, casos límite y comportamientos de renderizado que no se prestan a pruebas basadas en propiedades (renderizado de la interfaz, carga de recursos, reproducción de audio).

**Las pruebas de integración** verifican las operaciones con efectos secundarios que involucran APIs del navegador (localStorage, Audio, Canvas) mediante mocks.

### Configuración de las pruebas basadas en propiedades

- **Biblioteca**: `fast-check` (biblioteca de pruebas basadas en propiedades para JavaScript)
- **Iteraciones**: mínimo 100 por prueba de propiedad
- **Archivo de pruebas**: `test/flappy-kiro.test.js` (se ejecuta con Node.js + un ejecutor de pruebas como Vitest o Jest)
- **Etiquetado**: cada prueba de propiedad incluye un comentario: `// Feature: flappy-kiro, Property N: <descripción>`
- **Mocks**: las APIs del DOM (Canvas, localStorage, Audio) se simulan para las pruebas de lógica pura

### Cobertura de pruebas unitarias

Las pruebas unitarias (basadas en ejemplos) cubren:
- Escenarios de éxito y fallo en la carga de recursos (pruebas de humo)
- Renderizado del estado START (posición del fantasma, instrucciones, fondo)
- Cadena de formato de la barra de puntuación: `"Score: X | High: Y"`
- Inicialización del canvas: dimensiones 800x600
- Secuencia del orden de capas del renderizado (fondo → nubes → tuberías → fantasma → barra de puntuación)
- Dibujo de las tuberías: cuerpo verde + tapa verde, tapa más ancha que el cuerpo
- Dibujo de las nubes: posiciones fijas, color blanco

### Cobertura de pruebas de integración

Las pruebas de integración (con mocks) cubren:
- Lectura/escritura de localStorage para la persistencia de la puntuación máxima
- Reproducción de audio disparada en los eventos de salto, punto y fin de juego
- Que un fallo de audio no bloquee el juego
- Ciclo de juego completo: START → PLAYING → GAME_OVER → PLAYING (reinicio)

### Estructura de archivos de pruebas

```
workshop-kiro/
├── index.html              # Archivo de entrada del juego (JS en línea)
├── assets/
│   ├── ghosty.png
│   ├── jump.wav
│   ├── point.wav
│   └── game_over.wav
├── test/
│   ├── flappy-kiro.test.js # Pruebas de propiedades + unitarias + de integración
│   └── setup.js            # Configuración de mocks para Canvas, localStorage, Audio
└── package.json            # Solo dependencias de desarrollo (fast-check, ejecutor de pruebas)
```

### Detalles de las pruebas de propiedad

Cada prueba de propiedad sigue este patrón:

```javascript
// Feature: flappy-kiro, Property 1: Jump impulse resets velocity
fc.assert(fc.property(fc.float({ min: -1000, max: 1000 }), (initialVelocity) => {
  const ghost = new Ghost(400, 300, 40, 40);
  ghost.velocityY = initialVelocity;
  ghost.applyJump();
  return ghost.velocityY === CONFIG.PHYSICS.JUMP_IMPULSE;
}), { numRuns: 100 });
```

### Áreas que no usan pruebas basadas en propiedades

Los siguientes criterios de aceptación se prueban con pruebas basadas en ejemplos o de humo, en lugar de pruebas basadas en propiedades:

| Criterio | Tipo | Motivo |
|-----------|------|--------|
| 1.1 Carga de recursos | SMOKE | Configuración única, sin variación de entrada |
| 1.2 Fallo de recursos | EDGE_CASE | Escenario de error específico |
| 1.3 Pantalla START | EXAMPLE | Renderizado de interfaz específico |
| 1.4 Inicialización del canvas | SMOKE | Configuración fija |
| 5.2 Formato de la barra de puntuación | EXAMPLE | Formato de cadena específico |
| 5.4 Escritura en localStorage | INTEGRATION | Efecto secundario, operación de E/S |
| 6.1 Sonido de salto | INTEGRATION | Efecto secundario, E/S de audio |
| 6.2 Sonido de punto | INTEGRATION | Efecto secundario, E/S de audio |
| 6.3 Sonido de fin de juego | INTEGRATION | Efecto secundario, E/S de audio |
| 7.1 Estado inicial | SMOKE | Estado inicial fijo |
| 7.2 START→PLAYING | EXAMPLE | Regla de transición única |
| 8.1-8.6 Renderizado | EXAMPLE | Verificación de la salida visual |
| 9.1 Sin bibliotecas externas | SMOKE | Restricción de arquitectura |
| 9.2 Un solo archivo HTML | SMOKE | Restricción de arquitectura |
