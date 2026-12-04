# Implementation Plan

## Overview

Flappy Kiro es un juego de desplazamiento infinito para navegador, hecho con JavaScript puro y HTML5 Canvas. Toda la lógica del juego va incrustada en un único archivo `index.html`, con las clases organizadas por orden de dependencia: primero las constantes de configuración, después los subsistemas individuales (Ghost, PipeSystem, CollisionSystem, ScoreSystem, AudioSystem, Renderer) y, por último, el GameEngine que los compone. La implementación sigue un enfoque ascendente en el que cada módulo se implementa y se prueba de forma incremental.

Las pruebas basadas en propiedades con `fast-check` validan las 14 propiedades de corrección del documento de diseño. Las pruebas unitarias cubren el comportamiento de renderizado y ejemplos concretos. Las pruebas de integración verifican las operaciones con efectos secundarios (localStorage, Audio, Canvas) mediante mocks. Todas las pruebas se ejecutan con Vitest y se encuentran en `test/flappy-kiro.test.js`, con los mocks compartidos en `test/setup.js`.

## Tasks

- [ ] 1. Configurar la estructura del proyecto y la infraestructura de pruebas
  - [ ] 1.1 Crear package.json con las dependencias de desarrollo y los scripts de prueba
    - Añadir `vitest` y `fast-check` como devDependencies
    - Añadir el script `"test": "vitest run --passWithNoTests"` para ejecuciones únicas de las pruebas (la opción `--passWithNoTests` permite que los puntos de control pasen cuando se omiten las tareas de prueba opcionales)
    - Configurar Vitest para usar el entorno jsdom (para las APIs de DOM, Canvas y localStorage)
    - _Requirements: 9.1_
  - [ ] 1.2 Crear test/setup.js con los mocks y el cargador de clases
    - Simular con espías sin operación los métodos de `CanvasRenderingContext2D` (fillRect, drawImage, fillText, arc, beginPath, etc.)
    - Simular `localStorage` con getItem/setItem/removeItem respaldados por un objeto simple
    - Simular `HTMLAudioElement` con un `play()` configurable que pueda tener éxito o lanzar una excepción
    - Crear una función auxiliar que lea `index.html`, extraiga el contenido del `<script>` en línea, lo evalúe en el contexto de prueba (con los mocks instalados) y devuelva acceso a las clases globales (Ghost, PipeSystem, CollisionSystem, ScoreSystem, AudioSystem, Renderer, GameEngine, CONFIG, GameState)
    - _Requirements: 5.5, 6.3_

- [ ] 2. Crear la estructura HTML y las constantes de configuración
  - [ ] 2.1 Crear index.html con la estructura HTML, el elemento canvas, el CSS adaptable y las constantes CONFIG
    - Crear la plantilla HTML con `<canvas id="gameCanvas" width="800" height="600">` y referencias a `assets/ghosty.png`, `assets/jump.wav`, `assets/point.wav`, `assets/game_over.wav`
    - Añadir CSS para el escalado adaptable del canvas: el canvas se escala mediante el ancho/alto CSS para ajustarse a la ventana conservando la relación de aspecto 800:600 (4:3), mientras la resolución interna se mantiene en 800x600
    - Definir en línea el objeto `CONFIG`: dimensiones del canvas (800x600), parámetros del fantasma (x=400, y=300, 40x40), física (GRAVITY=900, JUMP_IMPULSE=-350, MAX_FALL_SPEED=700), parámetros de las tuberías (width=60, capWidth=68, capHeight=20, gapSize=150, gapMinY=75, gapMaxY=225, speed=120, spawnInterval=1.5), clave de almacenamiento "flappyKiroHighScore", posiciones de las nubes
    - Definir la enumeración `GameState`: START, PLAYING, GAME_OVER
    - _Requirements: 1.4, 2.1, 2.2, 3.2, 3.5, 5.4, 8.1, 9.3_

- [ ] 3. Implementar el módulo Ghost (física del jugador)
  - [ ] 3.1 Implementar la clase Ghost en línea en index.html
    - Constructor: inicializar la posición (x=400, y=300), velocityY=0, width=40, height=40
    - `reset()`: volver a la posición inicial (400, 300) y a velocidad cero
    - `applyJump()`: asignar a velocityY el valor CONFIG.PHYSICS.JUMP_IMPULSE (-350 px/s)
    - `update(dt)`: aplicar la gravedad a la velocidad (`velocityY += GRAVITY * dt`), limitarla a MAX_FALL_SPEED y actualizar la posición (`y += velocityY * dt`)
    - `getBoundingBox()`: devolver `{x, y, width, height}`
    - _Requirements: 2.1, 2.2, 2.3_
  - [ ]* 3.2 Escribir la prueba de propiedad del impulso de salto
    - **Property 1: El impulso de salto restablece la velocidad**
    - **Validates: Requirements 2.1**
    - Para cualquier velocidad inicial, applyJump() asigna a velocityY exactamente JUMP_IMPULSE
  - [ ]* 3.3 Escribir la prueba de propiedad de la aceleración por gravedad
    - **Property 2: La gravedad acelera de manera uniforme**
    - **Validates: Requirements 2.2**
    - Para cualquier velocidad v y dt, update produce v' = v + GRAVITY * dt (antes de limitar)
  - [ ]* 3.4 Escribir la prueba de propiedad de la actualización de posición
    - **Property 3: La posición se actualiza según la velocidad**
    - **Validates: Requirements 2.3**
    - Para cualquier posición y, velocidad v y dt, la posición actualizada es y' = y + v * dt

- [ ] 4. Implementar el módulo PipeSystem (generación y desplazamiento de tuberías)
  - [ ] 4.1 Implementar la clase PipeSystem y el modelo PipePair en línea en index.html
    - Modelo `PipePair`: x (borde izquierdo), gapCenterY, gapSize (150), width (60), capWidth (68), capHeight (20), scored (booleano)
    - Constructor: guardar canvasWidth y canvasHeight, inicializar spawnTimer=0 y un arreglo de tuberías vacío
    - `update(dt)`: mover todas las tuberías a la izquierda `SPEED * dt`, eliminar las tuberías donde `x + width < 0`, incrementar spawnTimer y generar una nueva tubería cuando `spawnTimer >= SPAWN_INTERVAL` (1,5 s)
    - `spawnPipePair()`: crear un PipePair en `x = canvasWidth` con `gapCenterY` aleatorio en [75, 225], gapSize=150, y reiniciar spawnTimer
    - `getActivePipes()`: devolver el arreglo de tuberías activas
    - `reset()`: vaciar el arreglo de tuberías y reiniciar spawnTimer a 0
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_
  - [ ]* 4.2 Escribir la prueba de propiedad de los límites del hueco
    - **Property 5: Invariante de los límites del hueco de las tuberías**
    - **Validates: Requirements 3.2**
    - Para cualquier PipePair generado, gapCenterY está en [75, 225] y gapSize es exactamente 150
  - [ ]* 4.3 Escribir la prueba de propiedad del movimiento y el ciclo de vida de las tuberías
    - **Property 6: Movimiento y ciclo de vida de las tuberías**
    - **Validates: Requirements 3.1, 3.3, 3.4**
    - Tras update, x' = x - SPEED * dt; las tuberías con x + width < 0 se eliminan; se generan tuberías nuevas en el borde derecho cuando el temporizador >= 1,5 s
  - [ ]* 4.4 Escribir la prueba de propiedad de las dimensiones de las tuberías
    - **Property 7: Invariante de las dimensiones de las tuberías**
    - **Validates: Requirements 3.5**
    - Para cualquier PipePair: ancho del cuerpo=60, ancho de la tapa=68 (mayor que el cuerpo), alto de la tapa=20

- [ ] 5. Implementar el módulo CollisionSystem (intersección AABB)
  - [ ] 5.1 Implementar la clase CollisionSystem en línea en index.html
    - `static aabbIntersect(boxA, boxB)`: devolver true si las cajas se solapan en los ejes x e y (prueba del eje de separación)
    - `static checkGhostPipes(ghostBox, pipes)`: devolver true si la caja del fantasma intersecta con la caja de alguna tubería
    - `static checkBoundaries(ghostBox, canvas)`: devolver 'top' si `ghostBox.y <= 0`, 'bottom' si `ghostBox.y + ghostBox.height >= canvasHeight`, y null en otro caso
    - _Requirements: 4.1, 4.2, 4.3, 4.4_
  - [ ]* 5.2 Escribir la prueba de propiedad de la detección de límites
    - **Property 4: Corrección de la detección de límites**
    - **Validates: Requirements 2.4, 4.3, 4.4**
    - Devuelve 'top' cuando y <= 0, 'bottom' cuando y+height >= 600 y null en otro caso; las posiciones exactamente en el límite son infracciones
  - [ ]* 5.3 Escribir la prueba de propiedad de la colisión AABB
    - **Property 8: Corrección de la colisión AABB**
    - **Validates: Requirements 4.1, 4.2**
    - Devuelve true si y solo si la caja del fantasma se solapa con al menos una caja de tubería en ambos ejes simultáneamente

- [ ] 6. Implementar el módulo ScoreSystem (puntuación y localStorage)
  - [ ] 6.1 Implementar la clase ScoreSystem en línea en index.html
    - Constructor: llamar a `loadHighScore()` para inicializar highScore y poner currentScore en 0
    - `reset()`: poner currentScore en 0
    - `checkPipePassed(ghost, pipePair)`: si `ghost.x >= pipePair.x + pipePair.width / 2` y `!pipePair.scored`, marcarla como puntuada, incrementar currentScore en 1 y devolver true; en otro caso devolver false
    - `updateHighScore()`: si `currentScore > highScore`, asignar `highScore = currentScore` y guardarlo en localStorage bajo la clave "flappyKiroHighScore"
    - `loadHighScore()`: leer de localStorage y convertir a entero; si es NaN, negativo, inexistente o no numérico, usar 0 por defecto
    - Getters `getCurrentScore()` y `getHighScore()`
    - _Requirements: 5.1, 5.3, 5.4, 5.5_
  - [ ]* 6.2 Escribir la prueba de propiedad del incremento de puntuación al pasar una tubería
    - **Property 9: Incremento de puntuación al pasar una tubería**
    - **Validates: Requirements 5.1**
    - Cuando ghost.x >= centro de la tubería, la puntuación se incrementa exactamente en 1 y la tubería se marca como puntuada; cada tubería incrementa la puntuación como máximo una vez
  - [ ]* 6.3 Escribir la prueba de propiedad del máximo de la puntuación máxima
    - **Property 10: La puntuación máxima es el máximo**
    - **Validates: Requirements 5.3**
    - Tras updateHighScore(), la nueva puntuación máxima es max(currentScore, highScore); la puntuación máxima nunca disminuye
  - [ ]* 6.4 Escribir la prueba de propiedad de la validación de la carga de la puntuación máxima
    - **Property 11: Validación de la carga de la puntuación máxima**
    - **Validates: Requirements 5.5**
    - La puntuación máxima cargada es el entero analizado si es no negativo y válido, o 0 si falta, es NaN, negativo o no numérico

- [ ] 7. Implementar el módulo AudioSystem (reproducción de sonido)
  - [ ] 7.1 Implementar la clase AudioSystem en línea en index.html
    - Constructor: crear objetos `Audio` para los sonidos de salto, punto y fin de juego a partir de las rutas de los recursos
    - `playJump()`: reiniciar `currentTime = 0` y llamar a `play()` dentro de try/catch
    - `playPoint()`: reiniciar `currentTime = 0` y llamar a `play()` dentro de try/catch
    - `playGameOver()`: reiniciar `currentTime = 0` y llamar a `play()` dentro de try/catch
    - Todos los fallos de reproducción se capturan en silencio: sin fallos, sin cambio de estado y sin mensaje de error
    - _Requirements: 6.1, 6.2, 6.3, 6.4_
  - [ ]* 7.2 Escribir la prueba de propiedad de la resiliencia ante fallos de audio
    - **Property 12: Resiliencia ante fallos de audio**
    - **Validates: Requirements 6.4**
    - Si AudioSystem.play() lanza una excepción, GameEngine captura el error y continúa; el estado, la puntuación y la física no se ven afectados

- [ ] 8. Implementar el módulo Renderer (dibujo en el canvas)
  - [ ] 8.1 Implementar la clase Renderer en línea en index.html
    - Constructor: guardar ctx, canvasWidth, canvasHeight y la referencia a ghostImage
    - `render(state, ghost, pipes, currentScore, highScore)`: llamar a los métodos de dibujo en orden de capas: drawBackground → drawClouds → drawPipePair (cada una) → drawGhost → drawScoreBar; añadir las superposiciones propias de cada estado (drawStartScreen o drawGameOverScreen)
    - `drawBackground()`: rellenar todo el canvas de color azul
    - `drawClouds()`: dibujar círculos blancos en las posiciones fijas de CONFIG.CLOUDS
    - `drawPipePair(pipePair)`: dibujar el rectángulo verde del cuerpo (60 px de ancho) y el rectángulo verde de la tapa (68 px de ancho, 20 px de alto) en los extremos que dan al hueco de los segmentos superior e inferior
    - `drawGhost(ghost)`: dibujar el sprite ghosty.png en la posición actual del fantasma
    - `drawScoreBar(currentScore, highScore)`: dibujar una barra oscura en la parte inferior del canvas con el texto "Score: X | High: Y"
    - `drawStartScreen()`: dibujar el Ghost en el centro y el texto de instrucciones "Press Space, Click, or Tap to begin"
    - `drawGameOverScreen()`: dibujar el mensaje de fin de juego y la indicación de reinicio
    - _Requirements: 1.3, 8.1, 8.2, 8.3, 8.4, 8.5, 8.6_
  - [ ]* 8.2 Escribir pruebas unitarias del renderizado
    - Probar el formato de la barra de puntuación: "Score: X | High: Y" con los valores correctos
    - Probar el orden de capas: drawBackground se llama antes que drawClouds, antes que las tuberías, antes que drawGhost y antes que drawScoreBar
    - Probar el dibujo de las tuberías: cuerpo verde de 60 px de ancho, tapa verde de 68 px de ancho y 20 px de alto, tapa más ancha que el cuerpo
    - Probar el dibujo de las nubes: dibujadas en las posiciones fijas de CONFIG.CLOUDS y en color blanco
    - Probar la pantalla START: Ghost visible en el centro, texto de instrucciones presente
    - Probar que el canvas se inicializa con resolución interna de 800x600
    - _Requirements: 1.3, 1.4, 5.2, 8.1-8.6_

- [ ] 9. Punto de control: asegurar que todas las pruebas pasen
  - Asegurar que todas las pruebas pasen y consultar al usuario si surgen dudas.

- [ ] 10. Implementar el módulo GameEngine (bucle de juego y máquina de estados)
  - [ ] 10.1 Implementar la clase GameEngine en línea en index.html
    - Constructor: guardar canvas y ctx, crear las instancias de los subsistemas (Ghost, PipeSystem, CollisionSystem, ScoreSystem, AudioSystem, Renderer), establecer el estado en START e inicializar lastTime para el cálculo del delta
    - `start()`: añadir los detectores de eventos (keydown para Space, click, touchstart) e iniciar el bucle de requestAnimationFrame
    - `handleInput()`: enrutar según el estado: START: pasar a PLAYING + applyJump; PLAYING: applyJump + sonido de salto; GAME_OVER: reset() + pasar a PLAYING + applyJump
    - `update(dt)`: en PLAYING, actualizar el Ghost, actualizar el PipeSystem, comprobar las colisiones con CollisionSystem, comprobar los límites, actualizar la puntuación con ScoreSystem.checkPipePassed (llamar a AudioSystem.playPoint() cuando se pase una tubería) y pasar a GAME_OVER ante una colisión o un contacto con un límite
    - `render()`: delegar en Renderer.render() con el estado, el fantasma, las tuberías y las puntuaciones actuales
    - `transitionTo(newState)`: actualizar el estado y disparar los efectos secundarios (en GAME_OVER: llamar a ScoreSystem.updateHighScore() + AudioSystem.playGameOver())
    - `reset()`: llamar a ScoreSystem.reset(), PipeSystem.reset() y Ghost.reset(), y establecer el estado en PLAYING
    - Bucle de juego: calcular `deltaTime = (timestamp - lastTime) / 1000`, limitarlo a un máximo de ~33 ms, llamar a update() y render(), y solicitar el siguiente fotograma
    - _Requirements: 1.1, 1.3, 2.1, 7.1, 7.2, 7.3, 7.4_
  - [ ]* 10.2 Escribir la prueba de propiedad del invariante de reinicio tras el fin del juego
    - **Property 13: Invariante de reinicio tras el fin del juego**
    - **Validates: Requirements 7.4**
    - Tras reiniciar desde GAME_OVER: la puntuación es 0, la lista de tuberías está vacía, el fantasma está en (400, 300) con velocidad cero y el estado es PLAYING

- [ ] 11. Implementar la carga de recursos y la inicialización
  - [ ] 11.1 Implementar en línea en index.html la carga de recursos con gestión de errores y el arranque del GameEngine
    - Cargar `assets/ghosty.png` como `Image`, y `assets/jump.wav`, `assets/point.wav` y `assets/game_over.wav` como objetos `Audio`
    - Seguir el progreso de la carga con un contador; continuar solo cuando los cuatro recursos estén cargados (onload/oncanplaythrough)
    - Si algún recurso falla (onerror): mostrar un mensaje de error en el canvas ("Failed to load game assets. Please refresh the page."), detener la inicialización (no se inicia el bucle de juego)
    - Si la carga es correcta: crear la instancia de GameEngine y llamar a `start()`
    - _Requirements: 1.1, 1.2, 1.3_
  - [ ]* 11.2 Escribir pruebas de humo de la carga de recursos
    - Probar la carga correcta: todos los recursos se cargan, GameEngine arranca y se muestra el estado START
    - Probar el fallo de carga: un recurso falla, se muestra el mensaje de error y el bucle de juego no arranca
    - Probar que el estado inicial es START al cargar la página
    - _Requirements: 1.1, 1.2, 7.1_

- [ ] 12. Implementar el escalado adaptable del canvas
  - [ ] 12.1 Implementar en línea en index.html el manejador de cambio de tamaño del canvas
    - Añadir un detector `window.addEventListener('resize', ...)`
    - Al cambiar el tamaño: calcular el espacio disponible en la ventana y escalar el ancho/alto CSS del canvas para ajustarse conservando la relación de aspecto 800:600 (4:3)
    - La resolución interna del canvas se mantiene en 800x600 (los atributos canvas.width/height no cambian); solo cambian las dimensiones CSS
    - Llamar una vez al manejador al cargar para ajustarse a la ventana inicial
    - _Requirements: 9.3_
  - [ ]* 12.2 Escribir la prueba de propiedad de la conservación de la relación de aspecto
    - **Property 14: Conservación de la relación de aspecto al cambiar el tamaño**
    - **Validates: Requirements 9.3**
    - Para cualquier dimensión de ventana, la relación de aspecto CSS del canvas escalado se mantiene en 4:3 (800:600); la resolución interna permanece en 800x600

- [ ] 13. Punto de control: asegurar que todas las pruebas pasen
  - Asegurar que todas las pruebas pasen y consultar al usuario si surgen dudas.

- [ ] 14. Integración y conexión
  - [ ] 14.1 Conectar todos los módulos en el bucle de juego para una jugabilidad de extremo a extremo
    - Conectar los manejadores de entrada (keydown de la barra espaciadora, clic del ratón, toque con touchstart) con `GameEngine.handleInput()`
    - Verificar las transiciones de estado: START → PLAYING (con la entrada), PLAYING → GAME_OVER (por colisión o límite), GAME_OVER → PLAYING (con la entrada de reinicio)
    - Verificar que el bucle de actualización integra: la física del Ghost, el desplazamiento de las tuberías, las comprobaciones de colisión y las actualizaciones de puntuación se ejecutan en cada fotograma durante PLAYING
    - Verificar que el bucle de renderizado integra: fondo, nubes, tuberías, fantasma y barra de puntuación se dibujan en el orden de capas correcto en cada fotograma
    - Verificar los efectos secundarios del fin de juego: la puntuación máxima se actualiza y se guarda, y se reproduce el sonido de fin de juego
    - Asegurar que no quede código huérfano; todos los módulos se instancian y se usan a través de GameEngine
    - _Requirements: 2.1, 5.4, 7.1, 7.2, 7.3, 7.4_
  - [ ]* 14.2 Escribir pruebas de integración del ciclo de juego completo
    - Probar el ciclo completo: START → PLAYING (con la entrada) → GAME_OVER (por colisión) → PLAYING (con el reinicio)
    - Probar la transición START → PLAYING con la entrada de salto
    - Probar la escritura en localStorage al actualizar la puntuación máxima (localStorage simulado)
    - Probar que la reproducción de audio se dispara en el evento de salto (Audio simulado)
    - Probar que la reproducción de audio se dispara en el evento de tubería superada/punto (Audio simulado)
    - Probar que la reproducción de audio se dispara en el evento de fin de juego (Audio simulado)
    - Probar que un fallo de audio no bloquea el juego ni cambia el estado
    - _Requirements: 5.4, 6.1, 6.2, 6.3, 7.1-7.4_

- [ ] 15. Punto de control del MVP: asegurar que todas las pruebas pasen
  - Asegurar que todas las pruebas pasen y consultar al usuario si surgen dudas.

- [ ] 16. Efecto de destello de muerte (opcional)
  - [ ] 16.1 Implementar la superposición de destello blanco en la transición a fin de juego
    - Añadir la variable de estado `flashAlpha` (0,0–1,0) al Renderer; inicializada en `0` durante el juego normal
    - Cuando GameEngine pase a GAME_OVER, establecer `flashAlpha = 1.0` e iniciar la secuencia de muerte (una subfase de GAME_OVER, no un cuarto `GameState`; el Requisito 7.1 permite exactamente tres estados)
    - En cada fotograma mientras `flashAlpha > 0`: dibujar un `fillRect` blanco sobre todo el canvas con `globalAlpha = flashAlpha` y luego decrementar `flashAlpha` en `FLASH_FADE_RATE * dt` (tasa elegida para que el destello dure ~400 ms)
    - Bloquear la entrada de reinicio mientras el destello esté activo
    - Cuando `flashAlpha` llegue a 0, pasar a mostrar la pantalla GAME_OVER (o iniciar la animación de muerte si está implementada)
    - Definir la constante `CONFIG.FLASH_FADE_RATE` (p. ej., `2.5` para una duración de ~400 ms)
    - Al reiniciar, poner `flashAlpha` en `0` para que el destello no se repita en la siguiente ronda
    - _Requirements: 11.1, 11.2, 11.3, 11.5_

- [ ] 17. Animación de muerte (opcional)
  - [ ] 17.1 Implementar la animación de salida volando del fantasma al terminar el juego
    - Añadir los campos `isDying`, `dyingOpacity` y `dyingVelocityY` al Ghost (o gestionarlos en GameEngine)
    - Después de que termine el destello de muerte (`flashAlpha === 0`): establecer `ghost.isDying = true`, `ghost.dyingOpacity = 1.0` y `ghost.dyingVelocityY = -200` (px/s constantes hacia arriba)
    - En cada fotograma mientras `isDying`: actualizar `ghost.y += ghost.dyingVelocityY * dt` y `ghost.dyingOpacity -= CONFIG.DEATH_ANIM_FADE_RATE * dt`; limitar a 0
    - En `Renderer.drawGhost()`: cuando `isDying`, aplicar `ctx.globalAlpha = ghost.dyingOpacity` antes de dibujar el sprite y restaurarlo después
    - Simultáneamente, hacer aparecer progresivamente el título de GAME_OVER: incrementar `gameOverTitleAlpha` de 0 a 1 durante la misma duración
    - En `Renderer.drawGameOverScreen()`: usar `gameOverTitleAlpha` para la opacidad del título; mostrar la indicación de reinicio solo cuando `isDying === false`
    - La animación termina cuando `ghost.y + ghost.height < 0` o `ghost.dyingOpacity <= 0`; establecer `isDying = false` y desbloquear la entrada de reinicio
    - La animación debe completarse en 1,5 segundos (`CONFIG.DEATH_ANIM_FADE_RATE` ajustado en consecuencia)
    - Al reiniciar (`GameEngine.reset()` / `Ghost.reset()`): borrar `isDying`, restablecer `dyingOpacity` a `1.0` y `gameOverTitleAlpha` a `0`, para que el Ghost vuelva a ser visible en la siguiente ronda
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 11.4_

## Notes

- Las tareas marcadas con `*` son opcionales y se pueden omitir para obtener un MVP más rápido
- Cada tarea hace referencia a requisitos concretos para garantizar la trazabilidad
- Los puntos de control aseguran una validación incremental en hitos clave
- Las 14 propiedades de corrección del diseño están cubiertas como subtareas individuales de pruebas de propiedad
- Las pruebas de propiedad usan `fast-check` con un mínimo de 100 iteraciones por propiedad
- Las pruebas unitarias cubren el comportamiento de renderizado, el formato de la barra de puntuación y ejemplos concretos de la interfaz
- Las pruebas de integración verifican las operaciones con efectos secundarios (localStorage, Audio) con APIs de navegador simuladas
- Toda la lógica del juego está en línea en `index.html`; el acceso a las clases desde las pruebas lo proporciona la función auxiliar de `test/setup.js`, que evalúa el script en línea en un contexto simulado
- El juego se ejecuta abriendo `index.html` directamente en cualquier navegador moderno mediante el protocolo `file://`
- No se requieren bibliotecas de ejecución externas ni herramientas de compilación; solo dependencias de desarrollo (vitest, fast-check) para las pruebas

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["3.1"] },
    { "id": 3, "tasks": ["4.1", "3.2"] },
    { "id": 4, "tasks": ["5.1", "3.3"] },
    { "id": 5, "tasks": ["6.1", "3.4"] },
    { "id": 6, "tasks": ["7.1", "4.2"] },
    { "id": 7, "tasks": ["8.1", "4.3"] },
    { "id": 8, "tasks": ["10.1", "4.4"] },
    { "id": 9, "tasks": ["11.1", "5.2"] },
    { "id": 10, "tasks": ["12.1", "5.3"] },
    { "id": 11, "tasks": ["14.1", "6.2"] },
    { "id": 12, "tasks": ["6.3"] },
    { "id": 13, "tasks": ["6.4"] },
    { "id": 14, "tasks": ["7.2"] },
    { "id": 15, "tasks": ["8.2"] },
    { "id": 16, "tasks": ["10.2"] },
    { "id": 17, "tasks": ["11.2"] },
    { "id": 18, "tasks": ["12.2"] },
    { "id": 19, "tasks": ["14.2"] },
    { "id": 20, "tasks": ["16.1"] },
    { "id": 21, "tasks": ["17.1"] }
  ]
}
```
