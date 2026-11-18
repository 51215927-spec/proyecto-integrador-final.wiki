Cómo llega una intención de una terminal a un método del servidor.

**TCP** conecta procesos mediante una dirección y un puerto. **HTTP** define el mensaje que se envía por esa conexión, con método, ruta, cabeceras y eventualmente cuerpo. **JSON** es el formato de los datos estructurados del cuerpo. **REST** orienta el contrato a recursos como partidas, presentaciones y recibos. **ASP.NET Core** recibe y despacha las peticiones. **Kestrel** escucha las conexiones del servidor.

`localhost` apunta al propio equipo. Desde otra computadora se apunta a la IP local del anfitrión. El servidor escucha por defecto en `http://0.0.0.0:5000`, donde `0.0.0.0` indica escucha en todas las interfaces IPv4. `--urls` permite restringir la escucha, por ejemplo a `127.0.0.1`. El esquema por defecto es HTTP sin cifrado de transporte.

### Qué hace el framework en una petición

1. `WebApplication.CreateBuilder` prepara configuración y servicios. El contenedor inyecta un `RepositorioJuego` singleton y un `TimeProvider` reemplazable en pruebas.
2. El middleware envuelve la ejecución. El enrutador elige el handler de `MapGet`, `MapPost` o `MapPut`. `MapGroup` comparte el prefijo de partidas.
3. ASP.NET Core enlaza el UUID de ruta, construye el DTO desde JSON, entrega `HttpContext` para acceder a cabeceras e inyecta el repositorio. La configuración estricta rechaza números representados como cadenas.
4. El handler delega en el repositorio y convierte el resultado en JSON y estado HTTP. El middleware convierte errores controlados, errores de binding y errores de almacenamiento reconocidos al contrato de errores.

| Método y ruta | Resultado en caso de éxito |
| --- | --- |
| `POST /api/v1/personajes` | `201`, ID del personaje. |
| `PUT /participantes/me/sesion` | `200`, rol, ID de sesión y vencimiento. |
| `PUT /participantes/me/presencia` | `204`, renovación sin cuerpo. |
| `GET /presentacion` | `200`, vista de la plaza solicitante con cabecera `Cache-Control: no-store`. |
| `POST /elecciones` | `201` al crear el recibo, `200` si ya se confirmó exactamente esa operación. |
| `GET /elecciones/{idOperacion}` | `200`, recibo propio. |
| `PUT /participantes/me/abandono` | `204`, fin por abandono o repetición del mismo abandono. |

Las rutas de partida de la tabla se completan con `/api/v1/partidas/{id}`. Crear, iniciar y cancelar son órdenes del operador en la terminal del servidor. [Rutas y middleware](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Api/ServidorHttp.cs) · [Órdenes del operador](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Api/ConsolaServidor.cs)

Los errores controlados tienen `codigo`, `mensaje` e `idSeguimiento`. Usá el estado para identificar la familia del problema y el código para distinguir situaciones que comparten estado. Por ejemplo, un `409` puede ser una revisión anterior, una sesión vencida o una partida pausada.

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 3. Consola y Spectre.Console](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Consola-y-Spectre) · [5. Alta de personajes →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Alta-de-personajes)
