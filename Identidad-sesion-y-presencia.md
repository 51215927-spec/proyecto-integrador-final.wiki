Tres piezas explican quién puede actuar y durante cuánto tiempo.

- **UUID de partida** · Identifica el recurso en la ruta. El operador lo obtiene al crear.
- **Credencial de plaza** · Identifica J1 o J2 en esa partida mediante la cabecera `Authorization: Bearer …`. El servidor genera una por plaza y almacena su hash SHA-256. La comparación usa `FixedTimeEquals`.
- **UUID de sesión** · Lo propone el participante en el JSON de incorporación junto con `nombre`. Después lo manda por `X-Sesion` en las solicitudes autenticadas. La sesión se guarda en memoria por partida y rol.

Una plaza con sesión vigente permite renovar esa misma sesión, y una segunda sesión recibe `409 sesionOcupada`. Una vez registrado un nombre, debe coincidir en nuevas incorporaciones. Cada incorporación y renovación válida otorga 15 segundos desde el reloj del servidor. El diseño propone leer la presentación cada segundo y renovar cada cinco. Ese bucle sigue pendiente en el cliente de juego.

Al empezar se exigen dos participantes presentes. Mientras se espera una jugada, la ausencia de cualquiera pausa nuevas elecciones. El participante presente puede pedir su vista y recibe `pausada: true` y una solicitud oculta. La misma solicitud vuelve a estar disponible al recuperar presencia. La revisión puede conservar exactamente el mismo valor durante toda esa secuencia.

Reiniciar el proceso vacía las sesiones y conserva las filas de juego en SQLite. Los participantes vuelven a incorporarse y reanudan la fase guardada. El operador puede cerrar una sesión o rotar la credencial de una plaza con `reemplazar-credencial`. Cerrar una conexión o dejar vencer la sesión conserva la partida. El abandono explícito y la cancelación administrativa finalizan sin un ganador por victoria.

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 5. Alta de personajes](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Alta-de-personajes) · [7. Anatomía de un combate HTTP →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Anatomia-de-un-combate-HTTP)
