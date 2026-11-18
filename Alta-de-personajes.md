De seis enteros introducidos en consola a una fila del catálogo.

En el entorno del servidor y de la herramienta de carga, configurá `Catalogo__Credencial` con el mismo valor de laboratorio antes de iniciar cada proceso. ASP.NET Core interpreta el doble guion bajo como separador jerárquico y lee `Catalogo:Credencial`. El programa de carga consulta directamente la variable de entorno.

```
dotnet run --project src/subir-personajes
dotnet run --project src/subir-personajes -- http://127.0.0.1:5000
```

La primera forma usa `http://localhost:5000`. La segunda indica una URL explícita. El formulario lee nombre, descripción, cantidad de líneas ASCII, las líneas del dibujo y los seis puntajes. Repite un entero fuera de rango. `HttpClient` construye el `POST` y espera la respuesta. `JsonContent.Create` serializa los datos y `ReadFromJsonAsync` recupera el ID confirmado. El cliente HTTP de carga deshabilita las redirecciones automáticas.

```
{
    "nombre": "Vigía", "descripcion": "", "ascii": "",
    "fuerza": 500, "velocidad": 350, "resistencia": 700,
    "inteligencia": 500, "energia": 550, "habilidad": 400
}
```

Este cuerpo ilustrativo cumple las reglas. El servidor exige `Authorization: Bearer …` con la credencial del catálogo. `AltaPersonaje.Validar` exige descripción y ASCII presentes, admite descripción vacía, valida hasta 25 líneas de 120 caracteres sin tabulaciones y crea temporalmente un `Personaje` para compartir sus validaciones. Para contar líneas trata CRLF y CR como separadores equivalentes a LF.

Dentro de la transacción, el repositorio calcula el máximo ID positivo existente y asigna el siguiente entero. El personaje nace activo y un alta válida nueva siempre crea una fila. `desactivar <idPersonaje>` cambia el indicador del catálogo. Las partidas iniciadas conservan la copia que se tomó al arrancar.

### Ejercicio · validación local y remota

Imaginá que ingresás 500 para todo. El formulario admite cada número individual, pero el servidor responde `400 entradaInvalida` porque faltan ambos extremos de especialización. Si el cliente recibe `201` sin un ID positivo, también informa que el alta no pudo confirmarse correctamente.

---

[Índice](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Home) · [← 4. HTTP, JSON y ASP.NET Core](https://github.com/51215927-spec/proyecto-integrador-final/wiki/HTTP-JSON-y-ASP-NET-Core) · [6. Identidad, sesión y presencia →](https://github.com/51215927-spec/proyecto-integrador-final/wiki/Identidad-sesion-y-presencia)
