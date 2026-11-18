Qué vive en memoria, qué se guarda y qué tiene que confirmarse junto.

**SQLite** es el motor relacional empotrado. Persiste en `guerra.db` por defecto en el directorio de ejecución. **Microsoft.Data.Sqlite** expone la conexión y transacciones del motor. **Entity Framework Core** 8.0.34 mapea clases a filas y traduce consultas LINQ. El proveedor SQLite enlaza ambas capas. En `BaseJuego`, un `DbSet<T>` es el punto de acceso a entidades de un tipo y `OnModelCreating` fija nombres y relaciones.

| Tabla | Identidad | Qué conserva |
| --- | --- | --- |
| PersonajeCatalogo | ID entero | Nombre, descripción, ASCII, seis valores y estado activo. |
| Partida | UUID | Revisión, fase, ronda, combate, solicitud, motivo de fin y ganador. |
| Participante | Partida + rol | Hash de credencial, nombre y rondas ganadas. |
| PersonajePartida | Partida + personaje | Datos copiados, orden y ubicación: mazo, J1, J2 o jugada. |
| Ronda | Partida + número | Jugador mano, victorias de combate y ganador. |
| Combate | Partida + ronda + número | Elector, cartas, atributo, puntajes y ganador. |
| Solicitud | UUID | Combate, plaza que debe responder, tipo y estado de consumo. |
| Operacion | Partida + rol + UUID de operación | Elección normalizada y revisión confirmada, usadas para reconstruir el recibo. |

### De la lectura al commit

`RepositorioJuego.Ejecutar` toma un bloqueo en el proceso, abre un contexto y una transacción y los asocia. Una escritura adquiere su turno en SQLite antes de leer el estado que va a mutar. EF Core sigue las entidades materializadas, `SaveChanges` materializa sus cambios en SQL y `Commit` confirma la transacción. Si falla antes del commit, el backend puede devolver `503 servicioNoDisponible` y la elección carece de confirmación parcial.

El bloqueo de C# coordina el estado compartido del singleton, incluidas las sesiones. La transacción coordina el estado grabado en SQLite. Si dos envíos compiten por una solicitud, la segunda validación lee después de la primera confirmación y detecta la revisión anterior, salvo que sea un reintento idéntico que recupera su recibo.

El repositorio ejecuta `EnsureCreated` al arrancar. Con `Data Source=:memory:` mantiene una conexión abierta para conservar la base entre contextos. Con un archivo, el estado sobrevive al cierre del proceso. El diccionario de sesiones vive en el singleton y desaparece con el proceso.

### Ejercicio · orden de confirmación

Si se guardara la jugada antes que el recibo y el proceso cayera entre ambas escrituras, el cliente perdería la forma confiable de distinguir una elección aplicada de una todavía pendiente. Al usar una sola transacción, las dos quedan confirmadas juntas.

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 7. Anatomía de un combate HTTP](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Anatomia-de-un-combate-HTTP) · [9. Pruebas y diagnóstico →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Pruebas-y-diagnostico)
