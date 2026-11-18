Seguí el mismo combate desde el elector, el rival y el estado persistido.

Ejercicio. Imaginá el combate antes de elegir, tras la primera elección y después del empate. En revisión 1 actúa J1. En revisión 2 solo J2 tiene solicitud y todavía desconoce el atributo. En revisión 3 ambos ven las cartas y el 750–750 ganado por J2. J2 también elige en el combate siguiente.

### Inicio y dos elecciones

1. `Iniciar` copia los personajes activos a `PersonajePartida`. `Repartir` mezcla y asigna ubicaciones. Abre ronda 1, combate 1 y una solicitud `cartaYAtributo` para J1. La revisión pasa de 0 a 1.
2. J1 lee `presentacion` y envía la carta y el atributo con los identificadores de solicitud y operación y la revisión observada. El servidor consume la solicitud, guarda la elección en el combate, incrementa a revisión 2 y abre una solicitud `carta` para J2.
3. J2 ve sus opciones y elige carta. La presentación todavía oculta tanto la carta de J1 como su atributo. El servidor reconstruye dos `Jugador` y dos `Personaje`, carga los datos en `Combate` y llama a `Resolver`.
4. Se almacenan ambos puntajes y el ganador, y ambas cartas pasan a `jugada`. En el ejemplo, el empate favorece a J2. En revisión 3 ambos ven el resultado y J2 abre el combate 2 con su mano restante. El marcador principal sigue 0–0 porque cuenta rondas.
5. Al cerrar una ronda se actualiza el marcador. Si todavía queda partida, la misma transacción prepara la siguiente ronda. El resultado de la anterior permanece en el historial. Si se alcanzan 15 rondas ganadas, se limpia la solicitud activa y se guarda `finalizada` con motivo `victoria`.

### Tres campos con funciones distintas

`idSolicitud` identifica la pregunta del servidor. `revisionEsperada` vincula la respuesta con la versión que leyó el cliente. `idOperacion` lo genera el cliente para identificar un intento lógico. `idPersonaje` es el ID de una carta permitida y `atributo` se envía con `cartaYAtributo` y se omite o se envía como `null` con `carta`. El servidor recorta el atributo y canoniza variantes como `energia` a `Energía`.

En `Elegir` se validan forma y sesión. Luego se busca un recibo de la misma partida, plaza y operación. Si existe con los mismos datos normalizados, se devuelve aunque el juego ya avanzó. Con datos distintos se devuelve `409 operacionIncompatible`. Para una operación nueva se comprueban pausa, revisión, titular y solicitud; una carta ajena a la mano o un atributo inválido devuelve `422 eleccionInvalida`.

### Ejercicio · el servidor confirmó y la respuesta se perdió

En el contrato, el cliente consulta por `idOperacion` o reenvía la misma elección. Si ya estaba confirmada, obtiene el recibo original con la revisión confirmada. Si aún no se confirmó y la solicitud sigue vigente, el mismo envío puede confirmarla. Un ID distinto representaría una operación nueva y pasaría por la validación de turno y revisión.

[Transiciones persistidas](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Api/TransicionesPartida.cs) · [Proyección de la vista](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Api/PresentacionPartida.cs)

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 6. Identidad, sesión y presencia](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Identidad-sesion-y-presencia) · [8. EF Core, SQLite y concurrencia →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Persistencia-y-concurrencia)
