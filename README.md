# ¿Quién es más probable que...?

Juego para grupos en el móvil de los Jóvenes San José Obrero (Mercedarios Castellón). Un solo archivo (`index.html`) con el logo y las fuentes de la guía de estilo incrustados. La única carga externa es Google Tag Manager (GTM-PXL5D9RT), para las estadísticas; si no carga, el juego funciona igual: se abre en cualquier navegador y se puede publicar gratis en GitHub Pages.

## Cómo jugar

1. Pulsad **Empezar** y añadid a todos los jugadores (mínimo 2). Al pulsar **¡A jugar!** sale la primera carta.
2. Leed la carta en voz alta. Debajo está el marcador para sumar los puntos.
3. Contad **«3, 2, 1»** y, a la vez, todos señalan a quien crean que es más probable que lo haga.
4. El más votado se lleva **un punto de la vergüenza** (botón **+** en el marcador).
5. Al final, **quien tenga más puntos pierde**.

El mazo tiene 142 cartas: 118 de grupo, fiesta y Navidad y 24 inspiradas en pasajes de la Biblia, que llevan la cita debajo. Las cartas no se repiten hasta que salen todas. Podéis añadir vuestras propias preguntas en «Añadir preguntas». Jugadores, puntos y preguntas se guardan en el navegador del dispositivo.

## Modos de juego

- **20 rondas:** cada carta es una ronda. Al acabar la 20, pierde quien tenga más puntos. Si hay empate en cabeza, se juegan rondas de desempate hasta que solo quede uno.
- **Infinito:** se juega con todas las cartas del mazo. Al acabar, si hay empate, también se desempata.

En los dos modos el mazo se baraja antes de empezar. Durante la partida se pueden añadir jugadores (entran con 0 puntos) y preguntas nuevas sin reiniciar nada.

## Estadísticas (Google Tag Manager)

El juego envía estos eventos al `dataLayer`. Nunca incluyen nombres de jugadores ni textos de preguntas.

| Evento | Cuándo | Datos |
|---|---|---|
| `cambio_pantalla` | Al pasar de una fase a otra | `pantalla`: `start`, `players`, `game` o `results` |
| `empezar_partida` | Al pulsar ¡A jugar! o Revancha | `modo` (`20_rondas` / `infinito`), `jugadores`, `revancha` |
| `siguiente_carta` | Cada vez que se saca carta | `modo`, `ronda`, `desempate` |
| `desempate` | Cuando empieza el desempate | `modo`, `ronda`, `empatados` |
| `fin_partida` | Al ver el resultado | `modo`, `rondas`, `jugadores`, `desempate` |
| `nueva_partida` | Al pulsar Nueva partida | `jugadores` |
| `anadir_jugador` | Al añadir un jugador | `durante_partida`, `jugadores` |
| `anadir_preguntas` | Al añadir preguntas al mazo | `cantidad`, `durante_partida` |

## Publicar en GitHub Pages

1. Entra en GitHub, pulsa **New repository**, ponle un nombre (por ejemplo `quien-es-mas-probable`) y márcalo como **Public**.
2. En el repositorio, pulsa **Add file › Upload files**, arrastra `index.html` y `README.md` y pulsa **Commit changes**.
3. Ve a **Settings › Pages**. En **Build and deployment**, elige **Source: Deploy from a branch**, rama **main** y carpeta **/ (root)**, y pulsa **Save**.
4. Espera uno o dos minutos y recarga la página de Settings › Pages: aparecerá el enlace.

La URL será:

```
https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/
```

Por ejemplo: `https://maria.github.io/quien-es-mas-probable/`.
