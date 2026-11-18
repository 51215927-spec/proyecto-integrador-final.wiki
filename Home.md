Del primer reparto a la transacción que confirma un combate. Una guía para quien ya programa en C# y quiere entender este proyecto y las herramientas que lo acompañan.

[Empezar por los ejecutables →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Primeros-pasos)

### Tres procesos, tres puntos de entrada

| Proceso | Qué podés observar hoy | Puerta de entrada |
| --- | --- | --- |
| Cliente de consola | Preparación y demo interactiva de pantallas con datos locales. | [Program.cs del cliente](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/cliente/Program.cs) |
| Servidor | API HTTP, reglas de partida, catálogo y persistencia. El operador crea e inicia desde la consola del servidor. | [Program.cs del servidor](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/servidor/Program.cs) |
| Carga de personajes | Formulario de terminal que envía un alta real al servidor por HTTP. | [Program.cs de carga](https://github.com/51215927-spec/proyecto-integrador-final/blob/2831dc3fdaf5e1b41d4a32093526f175869e2b0d/src/subir-personajes/Program.cs) |

La conexión del cliente de juego a la API y la prueba entre dos computadoras figuran pendientes. La demo y las pruebas HTTP permiten estudiar por separado las dos mitades de esa integración. El alcance académico vigente es TI, análisis y diseño.

Esta guía describe la base publicada en 2831dc3. El apéndice enlaza los archivos de esa revisión.

La organización toma del libro de Rust el recorrido progresivo, el índice navegable, los ejercicios y el apéndice. [The Rust Programming Language](https://doc.rust-lang.org/book/)

[Descargar el libro interactivo en HTML](https://raw.githubusercontent.com/wiki/51215927-spec/proyecto-integrador-final/diagramas/libro-juego-guerra.html) y abrilo en el navegador para usar la búsqueda y los ejercicios sin conexión.

## Capítulos

- [1. Primeros pasos](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Primeros-pasos)
- [2. Reglas y dominio](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Reglas-y-dominio)
- [3. Consola y Spectre.Console](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Consola-y-Spectre)
- [4. HTTP, JSON y ASP.NET Core](https://github.com/51215927-spec/proyecto-integrador-final/wiki/HTTP-JSON-y-ASP-NET-Core)
- [5. Alta de personajes](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Alta-de-personajes)
- [6. Identidad, sesión y presencia](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Identidad-sesion-y-presencia)
- [7. Anatomía de un combate HTTP](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Anatomia-de-un-combate-HTTP)
- [8. EF Core, SQLite y concurrencia](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Persistencia-y-concurrencia)
- [9. Pruebas y diagnóstico](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Pruebas-y-diagnostico)
- [10. Consigna, diseño e integración](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Consigna-diseno-e-integracion)
- [Apéndice. Código fuente](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Codigo-fuente)

## Documentación del proyecto

- [Consigna](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Consigna)
- [Reglas del juego](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Reglas-del-juego)
- [Arquitectura](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Arquitectura)
- [Diseño de interfaz](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Diseno-de-interfaz)
- [Protocolo de partida](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Protocolo-de-partida)
- [Tecnologías REST](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Tecnologias-REST)
- [Plan de pruebas](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Plan-de-pruebas)
- [Instalación y uso](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Instalacion-y-uso)
- [Desarrollo con TDD](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Desarrollo-con-TDD)
- [Estructura del repositorio](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Estructura-del-repositorio)
- [Diagrama UML editable](https://raw.githubusercontent.com/wiki/51215927-spec/proyecto-integrador-final/diagramas/uml.uxf)
- [Maquetas HTML para guardar y abrir localmente](https://raw.githubusercontent.com/wiki/51215927-spec/proyecto-integrador-final/diagramas/juego-guerra-propuestas.html)
- [Plan de trabajo](https://github.com/51215927-spec/proyecto-integrador-final/blob/main/docs/plan.md)
- [Colaboración con Git y GitHub](https://github.com/51215927-spec/proyecto-integrador-final/blob/main/CONTRIBUTING.md)
