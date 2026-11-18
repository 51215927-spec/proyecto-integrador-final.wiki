# Recorrido del código

Cada página sigue los archivos y explica los métodos escritos en el proyecto. Los enlaces apuntan al código publicado en la revisión `4fd6986`.

1. [Código del dominio](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Codigo-del-dominio). Personajes, cartas, jugadores, combates y el bucle en memoria.
2. [Código del cliente de consola](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Codigo-del-cliente). Punto de entrada, datos de pantalla, demostración y lectura de teclas.
3. [Código de la herramienta de alta](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Codigo-de-carga). Formulario de alta y solicitud HTTP de principio a fin.
4. [Código del servidor HTTP](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Codigo-del-servidor). Arranque, API, persistencia, confirmación de elecciones y proyección de vistas.
5. [Código de las pruebas](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Codigo-de-las-pruebas). Casos automatizados, utilidades y pruebas que lanzan los ejecutables.
6. [Archivos de compilación](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Archivos-de-compilacion). La solución, referencias entre proyectos y manifiestos de paquetes.

## Cómo se conectan las piezas

- **Demo local.** `cliente/Program.Main` → `DemostracionConsola.Recorrer` → `InterfazConsola` → terminal.
- **Alta real.** `subir-personajes/Program.Main` → `ConsolaAlta.Ejecutar` → HTTP → handler de alta en `ServidorHttp` → `RepositorioJuego.DarDeAlta` → catálogo SQLite.
- **Partida en el servidor.** `ServidorHttp` → `RepositorioJuego.Elegir` → `Resolver` → `Combate.Resolver` → escritura de resultado y recibo. `Presentacion` lee el estado confirmado para cada plaza.
- **Integración pendiente.** El cliente de juego muestra la demo local. Las pruebas HTTP y por proceso ejercitan el servidor y su contrato en una computadora.

[Apéndice de bibliotecas y herramientas](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Bibliotecas-y-herramientas) · [Índice de documentación](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home)
