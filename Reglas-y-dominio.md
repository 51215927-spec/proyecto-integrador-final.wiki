Una carta aporta seis valores. Un solo atributo decide cada combate.

### Personajes válidos

`Personaje` guarda nombre, arte ASCII y seis puntajes. Su constructor exige nombre con texto y ASCII distinto de `null`, acepta ASCII vacío y aplica los cuatro criterios de puntuación. `GetAtributo(TipoAtributo)` selecciona el puntaje correspondiente. El ID y la descripción viven en las representaciones persistidas y visibles del servidor. El constructor especificado en arquitectura incluye ambos campos, una diferencia respecto al tipo de dominio actual.

Ejercicio. Probá 750, 550, 500, 250, 500 y 450. Suma 3000 y cumple ambos umbrales. Cambiá a seis valores de 500. La suma se mantiene, pero faltan un atributo de al menos 650 y otro de hasta 350.

### Del combate a la partida

1. Se mezclan todos los personajes de la partida y se reparten tres a cada jugador. J1 abre la primera ronda.
2. El elector escoge carta y atributo. El rival escoge una carta con la jugada inicial todavía privada.
3. Se comparan ambos puntajes en el atributo elegido. El mayor gana. Con igualdad gana el rival del elector. Si hay otro combate, el elector cambia aunque haya ganado.
4. Dos combates ganados cierran la ronda. Puede terminar 2–0 o 2–1. En la siguiente ronda se recuperan todas las cartas y cambia el jugador mano respecto a la ronda anterior.
5. La ronda número 15 ganada por un jugador termina la partida sin efectuar otro reparto. Por eso en un 14–14 la ronda siguiente es la 29.

| Tipo | Responsabilidad concreta |
| --- | --- |
| [Mazo](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Mazo.cs) | Copia la lista recibida, mezcla la colección interna, extrae por delante y devuelve cartas al final. |
| [Jugador](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Jugador.cs) | Posee mano y marcador. `GetCartas` devuelve una copia de la colección y `EntregarCartas` devuelve las que quedan y vacía la mano. |
| [Combate](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Combate.cs) | Asocia participantes, atributo y cartas válidas. Retira la carta de la mano al registrarla. Resuelve cuando el atributo y ambas cartas están registrados. |
| [Ronda](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Ronda.cs) | Registra combates resueltos, cuenta victorias y calcula el siguiente elector por alternancia. |
| [Partida](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Partida.cs) | Contiene un bucle en memoria. `JugarRonda` crea un combate sin elecciones y lanza «El combate no se completó». La API usa su propio flujo persistido y reutiliza la constante de 15 rondas. |

### Ejercicio · dos alternancias distintas

J1 abre la ronda inicial y pierde el primer combate por empate. ¿Quién elige en el siguiente combate? J2, porque se alterna por posición del combate. ¿Quién abre la siguiente ronda? J2, porque el jugador mano también alterna entre rondas. El resultado de ninguna jugada determina esas dos alternancias.

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 1. Primeros pasos](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Primeros-pasos) · [3. Consola y Spectre.Console →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Consola-y-Spectre)
