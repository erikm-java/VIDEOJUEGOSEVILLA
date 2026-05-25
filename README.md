# El Tesoro de Sevilla

> Una búsqueda técnica desde la Giralda hasta la Torre del Oro.
> Proyecto para la actividad **Desarrollo de un Videojuego con IA** — Movilidad en Sevilla.

---

## 1. Idea del proyecto

**El Tesoro de Sevilla** es una aventura narrativa web en la que el jugador recorre
cinco lugares emblemáticos de la ciudad resolviendo, en cada parada, un reto técnico
del ámbito ASIX/SMX.

| # | Lugar | Reto técnico |
|---|------------------------|--------------------------------|
| 1 | La Giralda | Redes — máscara de subred a partir de notación CIDR |
| 2 | El Real Alcázar | Bases de datos — consulta SQL básica |
| 3 | Plaza de España | Ciberseguridad — descifrado César |
| 4 | Patio de los Naranjos | Sistemas — comando bash con opciones combinadas |
| 5 | La Torre del Oro | Sistemas — conversión binario → decimal |

La narrativa cose el todo: un grupo de "hackers del Guadalquivir" ha escondido el
tesoro de Sevilla tras cinco cerraduras digitales y solo desbloqueándolas se accede al
cofre final.

## 2. Cómo ejecutarlo

El juego es un **único archivo HTML** sin dependencias externas. Para jugar:

1. Abrir `tesoro_de_sevilla.html` con cualquier navegador moderno (Chrome, Firefox,
   Edge, Safari).
2. No requiere instalar nada, ni servidor local, ni conexión a internet una vez se
   han cargado las fuentes de Google Fonts (también funciona sin ellas, con fallback
   a serif).

## 3. Tecnologías utilizadas

- **HTML5** semántico.
- **CSS3** con custom properties, gradientes, animaciones y un SVG inline en filtro
  `feTurbulence` para la textura de papel envejecido.
- **JavaScript vanilla** (ES6+): un único objeto de estado, renderizado por funciones
  puras, validadores específicos por nivel.
- **SVG inline** para los emblemas de cada parada (todos hechos a mano, sin imágenes
  externas).
- **Sin librerías ni frameworks** — todo en un solo `.html` autosuficiente.

## 4. Mecánicas

- **Sistema de puntos:** 20 por nivel resuelto al primer intento sin pistas. Cada
  intento fallido resta 3 puntos. Cada pista pedida resta 4 puntos.
- **Bonus por partida perfecta:** +10 puntos si terminas sin fallos ni pistas.
- **Pistas progresivas:** hasta 2 por nivel. La primera orienta; la segunda casi
  resuelve.
- **Cuatro rangos finales:** desde *Cazador de azahares* hasta *Maestro alcaide del
  Guadalquivir*.

## 5. Archivos entregados

```
.
├── tesoro_de_sevilla.html      ← código fuente del juego
├── documento_prompts.md        ← documento de los 8 prompts utilizados
├── captura_portada.png         ← captura de la pantalla de inicio
├── captura_nivel.png           ← captura de un nivel en juego (La Giralda)
├── captura_pista.png           ← captura con el sistema de pistas activo
├── captura_final.png           ← captura de la pantalla de victoria
└── README.md                   ← este fichero
```

## 6. Cómo se ha usado la IA

Resumido en el documento `documento_prompts.md`. La IA ha sido un copiloto técnico:
ha generado código base, ha ayudado a depurar y ha aportado ideas decorativas y
narrativas. Todo lo generado se ha revisado, probado y modificado.

## 7. Guion para la defensa oral (≈ 3 minutos)

> **(0:00 — 0:20) Presentación**
> «Hemos hecho **El Tesoro de Sevilla**, una aventura narrativa con cinco retos
> técnicos del ámbito ASIX que te llevan desde la Giralda hasta la Torre del Oro.»
>
> **(0:20 — 0:50) Demostración rápida**
> Abrir el archivo HTML. Mostrar la portada. Comenzar la partida.
> «Cada parada combina un texto narrativo con un reto técnico. Aquí, en la Giralda,
> hay que calcular la máscara de subred de un /24… listo, siguiente parada.»
>
> **(0:50 — 1:30) Recorrido por los retos**
> Hacer una pasada rápida por los 5 niveles, comentando el tema de cada uno:
> redes, SQL, cifrado César, bash y binario.
>
> **(1:30 — 2:10) Decisiones de diseño**
> «Hemos hecho todo el juego en un único archivo HTML, sin frameworks, para que
> funcione en cualquier equipo del jurado. Los emblemas son SVG hechos a mano y los
> colores recogen los azulejos sevillanos: terracota, oro, azul cobalto, carmesí.»
>
> **(2:10 — 2:50) Uso crítico de la IA**
> «Hemos utilizado Claude como copiloto. En el documento de prompts está detallado.
> Lo más importante es que **no aceptamos nada sin revisar**: en al menos dos
> ocasiones la primera respuesta era válida pero más compleja de lo necesario, y la
> simplificamos. El cifrado César lo recalculamos a mano y la conversión binaria la
> verificamos con `printf "%d" 0b1010101`.»
>
> **(2:50 — 3:00) Cierre**
> «Pasada la quinta cerradura, aparece el cofre y el rango obtenido. La mejor partida
> son **110 puntos** y el rango *Maestro alcaide del Guadalquivir*. ¿Preguntas?»

## 8. Posibles mejoras

- Añadir sonido ambiental (campanas de la Giralda, agua del Guadalquivir).
- Versión móvil con controles táctiles más cómodos.
- Pista contextual para cada reto en función del número de fallos.
- Modo "exposición" con avance automático para mostrar el juego en el aula.
