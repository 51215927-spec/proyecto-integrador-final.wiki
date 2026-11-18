La estructura de la solución y los comandos que te muestran el estado actual.

La raíz contiene la solución `proyecto-integrador-final.sln`. Cada `.csproj` declara cómo compilar un proyecto. `src/` contiene los tres ejecutables, `test/` contiene un proyecto que referencia los tres, y `docs/` guarda consigna, decisiones y casos de prueba.

```
dotnet --list-sdks
dotnet --list-runtimes
dotnet restore proyecto-integrador-final.sln
dotnet build proyecto-integrador-final.sln
dotnet run --project src/cliente -- --demo
```

Ejecutá desde la raíz. El SDK aporta compilador y herramientas. Los runtimes `Microsoft.NETCore.App` y `Microsoft.AspNetCore.App` de la serie 8 permiten ejecutar los binarios `net8.0`, incluido el servidor web. `restore` resuelve paquetes NuGet, `build` compila y `run` arranca un proyecto. Los argumentos a la derecha de `--` llegan al `Main`.

El cliente y la herramienta de carga usan `Microsoft.NET.Sdk` con salida `Exe`. El servidor usa `Microsoft.NET.Sdk.Web`, que incorpora el framework compartido de ASP.NET Core. Los tres exponen tipos internos al ensamblado de pruebas mediante `InternalsVisibleTo`. En ejecución, los tres se distribuyen como procesos independientes y el contrato HTTP cruza esa frontera.

### Un laboratorio local para el servidor

En PowerShell, desde la raíz, elegí un fichero SQLite nuevo para el laboratorio. La escucha de loopback alcanza para ejecutar el alta desde otra terminal de la misma computadora.

```
$env:ConnectionStrings__Juego = 'Data Source=guerra-laboratorio.db;Default Timeout=1'
dotnet run --project src/servidor -- --urls http://127.0.0.1:5000
```

En la terminal del servidor, `ayuda` muestra los comandos y `crear` genera una partida en espera, su UUID y una credencial por plaza. Para `iniciar <idPartida>` hacen falta seis personajes activos y dos sesiones vigentes. El capítulo de [alta](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Alta-de-personajes) explica cómo poblar el catálogo. Las [pruebas HTTP](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Pruebas-y-diagnostico) permiten ver el ciclo de incorporación y juego completo en localhost.

### Ejercicio · identificá los procesos

Ejecutá el cliente sin argumentos. ¿Por qué el servidor puede seguir abierto mientras el cliente muestra preparación y termina? El cliente actual ejecuta su propio `Main` y sale tras pintar el panel. El servidor ejecuta Kestrel, mantiene la lectura de órdenes en una tarea aparte y espera una señal de apagado.

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [2. Reglas y dominio →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Reglas-y-dominio)
