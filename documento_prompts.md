# Documento de prompts — *El Tesoro de Sevilla*

**Proyecto:** Actividad de movilidad — Desarrollo de un videojuego con IA
**Centro de origen:** IES *(SMX)* — Barcelona
**Centro de acogida:** IES — Sevilla
**Herramienta de IA utilizada:** Claude (Anthropic)
**Herramientas auxiliares:** Visual Studio Code, navegador Chromium para pruebas

---

## Introducción

Durante el desarrollo del proyecto, hemos utilizado la IA como **copiloto técnico**, no como
sustituto del trabajo propio. Cada respuesta generada por Claude la hemos leído, probado y
modificado para adaptarla a la idea del juego, a la estética sevillana que queríamos y al
nivel de exigencia que pide la actividad. Estos son los **8 prompts más relevantes** del
desarrollo, ordenados aproximadamente por el momento en que los utilizamos.

---

## Prompt 1 — Estructura base del proyecto

> *Necesito diseñar la estructura base de un videojuego web tipo aventura narrativa, con
> 5 escenas correspondientes a 5 lugares emblemáticos de Sevilla (Giralda, Real Alcázar,
> Plaza de España, Patio de los Naranjos y Torre del Oro). El proyecto debe estar en un
> único archivo HTML autosuficiente (sin dependencias externas que requieran conexión),
> usando solo HTML + CSS + JavaScript vanilla. Cada escena tiene una narrativa,
> un reto técnico del ámbito ASIX y un sistema de puntuación con pistas.
> Plantéame la arquitectura de ficheros, el esqueleto HTML y cómo organizar el estado
> del juego en JavaScript.*

**Uso:** Sentar los cimientos del proyecto antes de empezar a programar.

**Lo que aportó la IA:** Una propuesta de objeto `NIVELES` (array de objetos con
narrativa, enunciado, validador y pistas) y un objeto `estado` con `pantalla`,
`nivelActual`, `puntos`, `fallos` y `pistasUsadas`. También una única función `render()`
que dibuja la pantalla según el estado actual. **Adoptamos esta arquitectura porque
mantiene todo el flujo del juego dentro de un único archivo, sin librerías externas,
lo cual era requisito del proyecto.**

---

## Prompt 2 — Cifrado César para el reto de Plaza de España

> *Genera el texto cifrado mediante un cifrado César con desplazamiento +3 de la
> frase «SEVILLA ES MAGIA». Quiero usarlo como reto de criptografía en mi juego, así
> que comprueba la conversión letra a letra y dame también una explicación breve
> para incluir en la pista.*

**Uso:** Crear el contenido del reto 3 (Plaza de España).

**Lo que aportó la IA:** El cifrado correcto `VHYLOOD HV PDJLD` y la explicación
de que A→D, B→E, C→F… **Lo verificamos a mano**: S (+3) → V ✓, E (+3) → H ✓, V (+3) → Y ✓,
I (+3) → L ✓, L (+3) → O ✓, L (+3) → O ✓, A (+3) → D ✓. Coincidía exactamente, así que
lo integramos en el juego.

---

## Prompt 3 — Validación flexible de respuestas SQL

> *Tengo un reto donde el usuario debe escribir una consulta SQL:
> `SELECT mandante FROM monumentos WHERE obra = 'Torre del Oro';`.
> ¿Cómo escribo en JavaScript una validación que sea tolerante con espacios extra,
> mayúsculas/minúsculas, presencia o ausencia de punto y coma final, y que acepte tanto
> comillas simples como dobles para el valor 'Torre del Oro'?*

**Uso:** Hacer que el reto SQL no sea frustrante por simples diferencias de formato.

**Lo que aportó la IA:** Una expresión regular y una función de normalización
(`toLowerCase()` + `replace(/\s+/g, " ")` + eliminar el `;` final). Combinamos las dos
ideas en una única regex tolerante:

```javascript
const patron = /^select\s+mandante\s+from\s+monumentos\s+where\s+obra\s*=\s*['"]torre del oro['"]$/i;
```

**Cambio que hicimos respecto a la propuesta original:** Claude proponía aceptar también
el alias `AS` y `LIMIT 1`, pero lo descartamos para no enredar el ejercicio. Queríamos
que el reto fuera de nivel SMX/ASIX, no avanzado.

---

## Prompt 4 — Paleta de colores sevillana

> *Quiero una paleta de 7 colores para un juego con estética sevillana — algo que evoque
> los azulejos de la Plaza de España, los naranjos, la terracota de la Giralda, el oro
> de la Torre del Oro y el azul del Guadalquivir. Dame los valores en hexadecimal y
> sugiéreme cómo asignarlos a variables CSS para mantener coherencia.*

**Uso:** Definir la identidad visual antes de escribir nada de CSS.

**Lo que aportó la IA:** Una paleta con `#c8521c` (terracota), `#d4a017` (oro andaluz),
`#1d4f7c` (azulejo), `#6b1d14` (carmesí), `#f1e3c8` (pergamino), `#3d6b3a` (verde naranjo)
y `#2a1a0d` (tinta). Las pasamos a CSS custom properties (`--terracota`, `--oro`, etc.)
y se aplican en toda la interfaz. **Lo único que ajustamos:** el `#f1e3c8` original era
demasiado claro y se fundía con el blanco del navegador, así que lo oscurecimos un punto.

---

## Prompt 5 — Patrón decorativo de azulejos en CSS puro

> *¿Cómo creo en CSS, sin imágenes externas, una franja decorativa en la parte superior
> de una tarjeta que recuerde a los azulejos andaluces, alternando 4 colores en bloques
> regulares? Quiero que sea solo CSS, no SVG, para que se renderice rápido.*

**Uso:** La franja superior de la tarjeta principal del juego.

**Lo que aportó la IA:** Un `linear-gradient` con stops abruptos al porcentaje exacto:

```css
background: linear-gradient(90deg,
  var(--terracota) 0 12.5%,
  var(--oro)       12.5% 25%,
  var(--azulejo)   25% 37.5%,
  ...);
```

Probamos varias variantes (4, 8 y 12 colores) y nos quedamos con 8 segmentos en
2 repeticiones porque era la que más recordaba a los frisos de azulejos.

---

## Prompt 6 — Textura de papel envejecido sin imagen externa

> *Quiero que el fondo de mi juego parezca un mapa antiguo o un pergamino, con una
> textura sutil de ruido. Como no puedo usar imágenes externas (el juego se entrega
> como un único archivo HTML), ¿cómo puedo generar la textura mediante un SVG inline
> embebido en CSS con un filtro `feTurbulence`?*

**Uso:** El fondo del juego.

**Lo que aportó la IA:** Un `data:image/svg+xml` con un filtro de
`feTurbulence type="fractalNoise"` y una matriz de color para teñir el ruido en tonos
sepia. Lo aplicamos en `body::before` con `mix-blend-mode: multiply` y `opacity: 0.35`.
**Detalle que tuvimos que corregir:** la opacidad original (0.6) cubría demasiado el
texto. La bajamos a 0.35 para que se notara la textura sin entorpecer la lectura.

---

## Prompt 7 — Bug: salto de nivel demasiado rápido

> *Cuando el usuario acierta una respuesta, el feedback ✓ aparece y desaparece
> demasiado rápido porque enseguida cambio de nivel con render(). ¿Cómo introduzco
> un retardo de unos 1.5-2 segundos sin bloquear el hilo y, mientras tanto, deshabilito
> los botones para que el usuario no pueda enviar otra respuesta?*

**Uso:** Resolver un fallo real que detectamos durante las pruebas.

**Lo que aportó la IA:** Usar `setTimeout(siguienteNivel, 1700)` y deshabilitar los
controles inmediatamente después de validar la respuesta:

```javascript
input.disabled = true;
document.querySelector(".form-respuesta button").disabled = true;
document.querySelectorAll(".acciones button").forEach(b => b.disabled = true);
setTimeout(siguienteNivel, 1700);
```

**Lección aprendida:** la primera versión de Claude usaba `await new Promise(r =>
setTimeout(r, 1700))`. Funcionaba, pero introducía `async/await` solo para esto, lo cual
nos parecía innecesario. Le pedimos una versión más simple con `setTimeout` a secas y
quedó más limpia.

---

## Prompt 8 — Rúbrica de rangos en la pantalla final

> *En la pantalla final quiero asignar un «rango» al jugador en función de la puntuación.
> Sugiéreme 4 rangos con nombres temáticos de Sevilla y los umbrales de puntos
> correspondientes para una partida que puede dar como máximo unos 110 puntos
> (100 + bonus de 10 por partida perfecta).*

**Uso:** Cierre del juego con un toque de gamificación.

**Lo que aportó la IA:** Cuatro niveles con nombres muy sevillanos: 🏆 *Maestro alcaide
del Guadalquivir* (≥95), ⚜ *Caballero de la Giralda* (≥75), 🌹 *Aprendiz de azulejero*
(≥55) y 🍊 *Cazador de azahares* (<55). Los integramos tal cual porque cuadraban con
el tono narrativo del juego.

---

## Conclusiones sobre el uso de la IA

- **La IA nos ahorró tiempo en código repetitivo** (validaciones, estilos, configuración
  de fuentes) y nos permitió centrarnos en lo importante: el diseño narrativo, la
  selección de retos ASIX adecuados y la estética sevillana.
- **No aceptamos respuestas sin revisar.** En al menos dos prompts (el 3 y el 7) la
  primera solución funcionaba pero era demasiado compleja o no encajaba con el resto
  del código, y la pulimos. En el prompt 4 ajustamos directamente los hexadecimales.
- **Para los contenidos culturales y técnicos hicimos verificación cruzada**: el cifrado
  César lo recalculamos a mano, las consultas SQL las probamos mentalmente y la
  conversión binaria `1010101₂ = 85₁₀` la comprobamos con `printf "%d\n" 0b1010101` en
  una terminal Linux.
- **Lo que la IA no hizo**: elegir la idea del juego, definir qué cinco lugares
  sevillanos serían parada (eso lo decidimos al recorrer el centro), ni decidir cuáles
  serían los temas concretos de los retos. Esa parte fue trabajo nuestro.
