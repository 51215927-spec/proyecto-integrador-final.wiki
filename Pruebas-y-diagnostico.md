Qué demuestra cada capa de pruebas y cómo repetirla.

`dotnet test` usa el proyecto de pruebas, `Microsoft.NET.Test.Sdk` 17.8.0 y el runner de xUnit 2.5.3. Un `[Fact]` expresa un escenario y un `[Theory]` ejecuta el mismo criterio con distintos datos. El proyecto también declara el recolector Coverlet 6.0.0 para medición de cobertura.

- **Dominio.** Personajes válidos e inválidos, mezcla y reparto, mano defensiva, combate y desempate, alternancia, cierre de ronda y límites del bucle de partida.
- **Presentación y carga.** Entradas inválidas y fin de entrada, restricciones de selección, adaptación al ancho, pantallas de estado y solicitud de alta.
- **Integración HTTP.** `ApiHttpTests` arranca el servidor local y lo consulta con `HttpClient`. Comprueba privacidad, credenciales, recibos, transacciones, vencimiento con un reloj controlable, reinicio y victoria a 15.
- **Contrato por proceso.** `ServidorContratoTests` y `ClienteConsolaContratoTests` ejecutan los binarios compilados. `ContratoFactAttribute` omite los casos cuando falta su ruta de DLL.

```
dotnet build proyecto-integrador-final.sln
$env:GUERRA_CLIENTE_DLL = (Resolve-Path 'src/cliente/bin/Debug/net8.0/cliente.dll').Path
$env:GUERRA_SERVIDOR_DLL = (Resolve-Path 'src/servidor/bin/Debug/net8.0/servidor.dll').Path
dotnet test proyecto-integrador-final.sln --no-build
```

En la copia documentada, el build terminó con 0 errores y 0 advertencias. La ejecución normal pasó 67 pruebas y omitió 12. Al indicar ambas DLL, pasaron las 79 pruebas, sin omisiones. Esas comprobaciones se ejecutaron en una sola computadora.

| Síntoma | Qué mirar |
| --- | --- |
| El alta no conecta. | Proceso del servidor, IP y puerto, dirección de escucha, y alcance de `localhost`. Entre equipos, `Test-NetConnection <IP> -Port 5000` comprueba TCP. |
| `400 entradaInvalida` | Tipos JSON, campos requeridos, UUID vacíos, revisión negativa o invariantes de atributos. |
| `401 credencialInvalida` o `403 sinPermiso` | Credencial de catálogo frente a credencial de plaza, o nombre distinto al registrado. |
| `404 recursoNoEncontrado` | ID de partida desconocido o recibo ausente para la plaza solicitante. |
| `409` en una elección | Código específico, presencia, revisión, solicitud, o reutilización incompatible del ID de operación. |
| `422 eleccionInvalida` | Carta habilitada para la plaza y atributo coherente con el tipo de solicitud. |
| `503 servicioNoDisponible` | Acceso a SQLite. Consultá el recibo de la misma operación para verificar su confirmación. |

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 8. EF Core, SQLite y concurrencia](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Persistencia-y-concurrencia) · [10. Consigna, diseño e integración →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Consigna-diseno-e-integracion)
