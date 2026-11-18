De un dato visible a una pantalla de texto con foco y controles.

`Spectre.Console` 0.57.2 es un paquete NuGet para dibujar interfaces de terminal. `InterfazConsola` recibe un `IAnsiConsole` y entradas de texto, lo que permite probar la presentación sin teclado real. Construye elementos como `Panel`, `Rows` y `Text`. El renderer decide cómo escribirlos en la terminal. Las fichas se adaptan al ancho disponible.

`VistasConsola.cs` define los datos que necesita cada pantalla. `MesaVisible` reúne los nombres, ronda, combate y marcadores. `CartaVisible` contiene ID, nombre, atributos y arte. `CombateVisible` representa un resultado que ya se puede mostrar. Los records de la UI y los records HTTP residen en ensamblados distintos y necesitan un adaptador para la futura integración.

1. `PedirCarta` toma una copia de las opciones y dibuja el foco inicial. `PedirAtributo` admite una lista de opciones permitidas.
2. `Elegir` mueve el foco con flechas o teclas equivalentes, limita el índice a las opciones disponibles y devuelve el índice al confirmar con Enter.
3. Cuando la entrada está redirigida, la selección lee líneas. Una línea vacía confirma y una línea como `s` mueve el foco. El fin de entrada cierra el recorrido sin confirmar la selección.
4. Las pantallas de espera y envío muestran si la interacción se está enviando, queda pendiente o se recibió. En la demo esos estados se generan localmente. El tratamiento de texto visible sustituye caracteres de control y formato por espacios.

### Seguí una demostración

```
dotnet run --project src/cliente -- --demo
dotnet run --project src/cliente -- --demo pausa
dotnet run --project src/cliente -- --demo abandono
dotnet run --project src/cliente -- --demo cancelacion
dotnet run --project src/cliente -- --demo salida
```

`DemostracionConsola.Recorrer` arranca con Lucía y Mateo empatados 14–14. Usa manos predefinidas. En los combates pares Mateo elige Inteligencia. Tras una victoria de ronda, la demo muestra el 15 y el cierre. Los argumentos alternativos llevan a las pantallas de pausa, abandono, cancelación o salida local. [Código de la demostración](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/cliente/DemostracionConsola.cs)

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 2. Reglas y dominio](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Reglas-y-dominio) · [4. HTTP, JSON y ASP.NET Core →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/HTTP-JSON-y-ASP-NET-Core)
