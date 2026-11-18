# Apéndice de bibliotecas y herramientas

Las versiones de la tabla corresponden al código documentado. Los paquetes directos aparecen en un `PackageReference`. Los componentes del framework llegan con .NET. El proveedor de EF Core incorpora dependencias como Microsoft.Data.Sqlite, que el servidor usa directamente en el código.

| Componente | Origen | Para qué sirve aquí |
| --- | --- | --- |
| [Spectre.Console](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Spectre-Console) | paquete 0.57.2 | Dibujar y actualizar pantallas de terminal. |
| [ASP.NET Core y Kestrel](https://github.com/51215927-spec/proyecto-integrador-final/wiki/ASP-NET-Core-y-Kestrel) | SDK Web, framework compartido | Escuchar HTTP, enlazar datos y ejecutar endpoints. |
| [HttpClient y extensiones JSON para HTTP](https://github.com/51215927-spec/proyecto-integrador-final/wiki/HttpClient) | .NET | Enviar peticiones desde alta y pruebas. |
| [System.Text.Json](https://github.com/51215927-spec/proyecto-integrador-final/wiki/System-Text-Json) | .NET | Convertir entre mensajes JSON y datos C#. |
| [EF Core y su proveedor SQLite](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Entity-Framework-Core) | paquete directo 8.0.34 | Mapear clases a tablas y guardar cambios. |
| [Microsoft.Data.Sqlite y SQLite](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Microsoft-Data-Sqlite) | dependencia del proveedor | Acceder al motor local y controlar transacciones. |
| [xUnit](https://github.com/51215927-spec/proyecto-integrador-final/wiki/xUnit) | paquete 2.5.3 | Declarar y comprobar escenarios. |
| [xunit.runner.visualstudio](https://github.com/51215927-spec/proyecto-integrador-final/wiki/xUnit-Runner-VisualStudio) | paquete 2.5.3 | Conectar el descubrimiento de xUnit con VSTest. |
| [Microsoft.NET.Test.Sdk](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Microsoft-NET-Test-Sdk) | paquete 17.8.0 | Preparar el proyecto para el host de pruebas. |
| [Coverlet](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Coverlet) | paquete coverlet.collector 6.0.0 | Obtener un informe de cobertura durante la ejecución. |

[Recorrido del código](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Recorrido-del-codigo) · [Índice de documentación](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home)
