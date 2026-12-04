# Requirements Document

## Introduction

Flappy Kiro es un juego de desplazamiento infinito para navegador, inspirado en el clásico Flappy Bird. El jugador controla un personaje fantasma que debe atravesar los huecos entre tuberías verdes sincronizando sus saltos. El juego tiene una estética retro/boceto con fondo azul, nubes decorativas y un marcador de puntuación. Se ejecuta íntegramente en el navegador usando JavaScript puro y HTML5 Canvas, sin dependencias externas ni herramientas de compilación.

## Glossary

- **Game_Engine**: El módulo JavaScript principal que gestiona el estado del juego, el bucle de juego y coordina todos los subsistemas.
- **Ghost**: El personaje controlado por el jugador, dibujado con `assets/ghosty.png`, que el jugador guía a través de los huecos entre tuberías.
- **Pipe_System**: El subsistema responsable de generar, mover y dibujar los obstáculos de tuberías.
- **Collision_System**: El subsistema que detecta intersecciones entre el Ghost y las tuberías o los límites del canvas.
- **Score_System**: El subsistema que registra la puntuación actual y la puntuación máxima, y guarda esta última en localStorage.
- **Audio_System**: El subsistema que reproduce efectos de sonido con `assets/jump.wav`, `assets/point.wav` y `assets/game_over.wav`.
- **Renderer**: El subsistema que dibuja todos los elementos visuales en el HTML5 Canvas.
- **Pipe_Pair**: Un par de tuberías (una desde arriba y otra desde abajo) con un hueco entre ellas que el Ghost debe atravesar.
- **Estado START**: El estado inicial, que muestra las instrucciones antes de comenzar el juego.
- **Estado PLAYING**: El estado de juego activo, en el que el Ghost está sujeto a la gravedad y las tuberías se desplazan.
- **Estado GAME_OVER**: El estado mostrado tras una colisión, con la puntuación final y la indicación para reiniciar.

## Requirements

### Requirement 1: Inicialización del juego y carga de recursos

**User Story:** Como jugador, quiero que el juego cargue todos los recursos y muestre una pantalla de inicio, para saber que el juego está listo para jugar.

#### Acceptance Criteria

1. CUANDO el navegador cargue la página del juego, EL Game_Engine DEBERÁ cargar el sprite del fantasma, el sonido de salto, el sonido de punto y el sonido de fin de juego antes de mostrar cualquier contenido del juego
2. SI algún recurso no se carga, ENTONCES EL Game_Engine DEBERÁ mostrar un mensaje de error y detener la inicialización en lugar de continuar con recursos faltantes
3. CUANDO todos los recursos se hayan cargado, EL Game_Engine DEBERÁ mostrar el estado START con el Ghost visible en el centro horizontal y al 50 % de la altura del canvas, el fondo dibujado y las instrucciones "Press Space, Click, or Tap to begin"
4. EL Game_Engine DEBERÁ inicializar el HTML5 Canvas a 800×600 píxeles y escalarlo para ajustarse a la ventana del navegador conservando la relación de aspecto original, sin distorsión

### Requirement 2: Movimiento del jugador y física

**User Story:** Como jugador, quiero controlar el movimiento vertical del Ghost con una entrada intuitiva, para poder atravesar los huecos entre tuberías.

#### Acceptance Criteria

1. MIENTRAS el juego esté en estado PLAYING, CUANDO el jugador pulse la barra espaciadora, haga clic con el ratón o toque la pantalla táctil, EL Game_Engine DEBERÁ aplicar un impulso de velocidad ascendente al Ghost
2. MIENTRAS el juego esté en estado PLAYING, EL Game_Engine DEBERÁ aplicar una fuerza de gravedad constante hacia abajo al Ghost en cada fotograma
3. MIENTRAS el juego esté en estado PLAYING, EL Game_Engine DEBERÁ actualizar la posición vertical del Ghost según su velocidad actual en cada fotograma
4. SI la caja delimitadora del Ghost se extiende por encima del borde superior del canvas, ENTONCES EL Game_Engine DEBERÁ pasar al estado GAME_OVER

### Requirement 3: Generación y desplazamiento de tuberías

**User Story:** Como jugador, quiero que los obstáculos de tuberías aparezcan y se desplacen de derecha a izquierda, para tener desafíos que superar.

#### Acceptance Criteria

1. MIENTRAS el juego esté en estado PLAYING, EL Pipe_System DEBERÁ generar un nuevo Pipe_Pair en el borde derecho del canvas a intervalos de 1,5 segundos
2. CUANDO se genere un Pipe_Pair, EL Pipe_System DEBERÁ situar el centro de su hueco en una posición vertical aleatoria entre 75 y 225 píxeles desde la parte superior del canvas, con un tamaño de hueco fijo de 150 píxeles
3. MIENTRAS el juego esté en estado PLAYING, EL Pipe_System DEBERÁ mover todos los Pipe_Pairs de derecha a izquierda a 120 píxeles por segundo
4. CUANDO el borde derecho de un Pipe_Pair haya sobrepasado el borde izquierdo del canvas, EL Pipe_System DEBERÁ eliminar ese Pipe_Pair de la lista activa
5. MIENTRAS el juego esté en estado PLAYING, EL Renderer DEBERÁ dibujar cada tubería como un rectángulo verde de 60 píxeles de ancho con una tapa verde de 68 píxeles de ancho y 20 píxeles de alto en el extremo que da al hueco

### Requirement 4: Detección de colisiones

**User Story:** Como jugador, quiero que el juego detecte las colisiones con precisión, para que la partida termine cuando choque con un obstáculo.

#### Acceptance Criteria

1. MIENTRAS el juego esté en estado PLAYING, EL Collision_System DEBERÁ comprobar en cada fotograma la intersección entre la caja delimitadora del Ghost y cada tubería visible actualmente dentro de los límites del canvas
2. SI la caja delimitadora del Ghost intersecta con la de cualquier tubería, ENTONCES EL Game_Engine DEBERÁ pasar al estado GAME_OVER
3. SI la caja delimitadora del Ghost alcanza o sobrepasa el borde inferior del canvas, ENTONCES EL Game_Engine DEBERÁ pasar al estado GAME_OVER
4. SI la caja delimitadora del Ghost alcanza o sobrepasa el borde superior del canvas, ENTONCES EL Game_Engine DEBERÁ pasar al estado GAME_OVER

### Requirement 5: Puntuación y persistencia de la puntuación máxima

**User Story:** Como jugador, quiero ver mi puntuación actual y mi puntuación máxima, para poder seguir mi rendimiento entre sesiones.

#### Acceptance Criteria

1. CUANDO la posición horizontal del Ghost pase por primera vez el centro de un Pipe_Pair, EL Score_System DEBERÁ incrementar la puntuación actual exactamente en uno
2. MIENTRAS el juego esté en estado PLAYING o GAME_OVER, EL Renderer DEBERÁ mostrar la puntuación actual y la puntuación máxima en una barra oscura en la parte inferior del canvas con el formato "Score: X | High: Y"
3. CUANDO el juego pase al estado GAME_OVER, EL Score_System DEBERÁ comparar la puntuación actual con la puntuación máxima almacenada y actualizar esta última si la actual es mayor
4. CUANDO se actualice la puntuación máxima, EL Score_System DEBERÁ guardar la nueva puntuación máxima en el localStorage del navegador bajo la clave "flappyKiroHighScore"
5. CUANDO el Game_Engine se cargue, EL Score_System DEBERÁ leer la puntuación máxima desde localStorage; SI no existe ningún valor o el valor no es un entero no negativo válido, EL Score_System DEBERÁ inicializar la puntuación máxima mostrada en cero

### Requirement 6: Sistema de audio

**User Story:** Como jugador, quiero efectos de sonido al saltar, puntuar y terminar la partida, para que el juego ofrezca respuesta sonora.

#### Acceptance Criteria

1. MIENTRAS el juego NO esté en estado GAME_OVER, CUANDO el jugador active una acción de salto, EL Audio_System DEBERÁ reproducir el efecto de sonido de salto
2. CUANDO el Score_System incremente la puntuación actual (es decir, el Ghost pase por primera vez el centro de un Pipe_Pair), EL Audio_System DEBERÁ reproducir el efecto de sonido de punto (`assets/point.wav`)
3. CUANDO el Game_Engine pase al estado GAME_OVER, EL Audio_System DEBERÁ reproducir el efecto de sonido de fin de juego
4. SI el Audio_System no logra reproducir un efecto de sonido, ENTONCES EL Game_Engine DEBERÁ continuar funcionando con normalidad y sin interrupciones

### Requirement 7: Gestión de estados del juego

**User Story:** Como jugador, quiero estados de juego claros con transiciones fluidas, para entender cuándo empezar, jugar y reiniciar.

#### Acceptance Criteria

1. EL Game_Engine DEBERÁ mantener exactamente tres estados: START, PLAYING y GAME_OVER, y DEBERÁ inicializarse en el estado START al cargar la página
2. MIENTRAS el juego esté en estado START, CUANDO el jugador active una acción de salto, EL Game_Engine DEBERÁ pasar al estado PLAYING
3. MIENTRAS el juego esté en estado PLAYING, CUANDO el Collision_System detecte que el Ghost choca con una tubería o que su caja delimitadora sobrepasa el borde superior o inferior del canvas, EL Game_Engine DEBERÁ pasar al estado GAME_OVER
4. MIENTRAS el juego esté en estado GAME_OVER, CUANDO el jugador active una acción de reinicio, EL Game_Engine DEBERÁ poner la puntuación a cero, borrar todos los Pipe_Pairs activos, reposicionar el Ghost en su posición inicial y pasar al estado PLAYING

### Requirement 8: Renderizado visual

**User Story:** Como jugador, quiero una experiencia visual de estilo retro, para que el juego resulte nostálgico y atractivo.

#### Acceptance Criteria

1. EL Renderer DEBERÁ dibujar un fondo azul que cubra toda el área del canvas en cada fotograma
2. EL Renderer DEBERÁ dibujar nubes blancas no interactivas en posiciones fijas del fondo en cada fotograma
3. EL Renderer DEBERÁ dibujar el Ghost con el sprite ghosty.png en su posición actual en cada fotograma
4. EL Renderer DEBERÁ dibujar cada tubería con un cuerpo verde y un segmento de tapa verde más ancho que el cuerpo en el extremo que da al hueco
5. EL Renderer DEBERÁ dibujar una barra de puntuación oscura en la parte inferior del canvas que muestre "Score: X | High: Y", donde X es la puntuación actual e Y es la puntuación máxima
6. EL Renderer DEBERÁ dibujar los elementos visuales en el siguiente orden de capas: primero el fondo, luego las nubes, luego las tuberías, luego el Ghost y, por último, la barra de puntuación sobre todos los demás elementos

### Requirement 9: Compatibilidad con navegadores e independencia

**User Story:** Como jugador, quiero que el juego funcione en cualquier navegador moderno sin instalación, para poder jugar de inmediato.

#### Acceptance Criteria

1. EL Game_Engine DEBERÁ ejecutarse íntegramente en el navegador con JavaScript puro y HTML5 Canvas, sin requerir bibliotecas externas ni herramientas de compilación
2. EL Game_Engine DEBERÁ cargarse y ejecutarse al abrir un único archivo HTML de entrada en cualquier navegador moderno (Chrome, Firefox, Safari, Edge), pudiendo ese archivo hacer referencia a archivos de recursos locales que lo acompañen
3. CUANDO se cambie el tamaño de la ventana del navegador, EL Game_Engine DEBERÁ escalar el canvas para ajustarse al espacio disponible conservando la relación de aspecto fija establecida en la inicialización

### Requirement 10: Animación de muerte (opcional)

**User Story:** Como jugador, quiero ver al fantasma salir volando cuando muere, para que la muerte resulte dramática y satisfactoria.

#### Acceptance Criteria

1. CUANDO el Game_Engine pase al estado GAME_OVER por una colisión con una tubería o por tocar un límite, EL Renderer DEBERÁ iniciar una animación de muerte en la que el Ghost asciende verticalmente desde su posición de muerte hacia la parte superior del canvas mientras se desvanece (disminuyendo su opacidad), comenzando después de que termine el destello de muerte del Requisito 11, cuando ese efecto esté implementado
2. MIENTRAS se reproduzca el destello de muerte o la animación de muerte, EL Game_Engine NO DEBERÁ aceptar la entrada de reinicio
3. CUANDO la animación de muerte del Ghost termine (Ghost totalmente fuera de pantalla u opacidad igual a cero), EL Renderer DEBERÁ mostrar la pantalla GAME_OVER (título e indicación de reinicio) en su estado estático final
4. EL Renderer DEBERÁ completar la animación de muerte en un máximo de 1,5 segundos

### Requirement 11: Efecto de destello de muerte (opcional)

**User Story:** Como jugador, quiero un breve destello blanco al morir, para que el impacto de la colisión se sienta inmediato y contundente.

#### Acceptance Criteria

1. CUANDO el Game_Engine pase al estado GAME_OVER, EL Renderer DEBERÁ superponer de inmediato un destello blanco que cubra toda el área del canvas
2. EL Renderer DEBERÁ desvanecer el destello blanco en menos de un segundo (aproximadamente 300–500 ms)
3. EL Renderer DEBERÁ iniciar y completar el destello blanco ANTES de que la animación de muerte del Ghost comience a moverse
4. CUANDO el destello blanco termine, EL Renderer DEBERÁ iniciar la animación de muerte del Ghost (Requisito 10) simultáneamente con el desvanecimiento progresivo del título de GAME_OVER
5. SI la función de animación de muerte (Requisito 10) no está implementada, ENTONCES EL Renderer DEBERÁ pasar directamente del destello blanco a la pantalla GAME_OVER estática una vez que termine el destello
