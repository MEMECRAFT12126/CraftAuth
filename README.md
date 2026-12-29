# CraftAuth · SDKs oficiales

Este repositorio reúne los **SDK oficiales de CraftAuth**, el servicio de autenticación con claves, licencias y usuarios de **Craft Company** (la empresa detrás de CraftCode). Con CraftAuth puedes añadir a tu proyecto:

- Credenciales por proyecto: clave pública `pk_live_…` para la app y clave secreta `sk_live_…` para tu servidor.
- Licencias `CA-XXXX-XXXX-XXXX-XXXX` con plan, caducidad, límite de dispositivos y revocación.
- Usuarios con contraseña: registro, login, sesión con token `cau_…`, bloqueo y cierre de sesión.

> **Regla de oro:** `pk_live_…` puede ir en tu app, web o móvil. `sk_live_…` **solo** puede vivir en tu servidor. Nunca la publiques en un cliente ni en un repositorio.

## SDK disponibles

| Lenguaje | Carpeta | Archivo principal | Ejemplo | Requisitos |
| --- | --- | --- | --- | --- |
| JavaScript | [`javascript/`](javascript/) | [`craftauth.mjs`](javascript/craftauth.mjs) | [`example.mjs`](javascript/example.mjs) | Navegador moderno, Node.js 18+, Bun o Deno. Sin dependencias (`fetch`). |
| C# | [`csharp/`](csharp/) | [`CraftAuth.cs`](csharp/CraftAuth.cs) | [`Example.cs`](csharp/Example.cs) | .NET 6 o posterior. Un solo archivo, sin paquetes externos. |
| C++ | [`cpp/`](cpp/) | [`craftauth.hpp`](cpp/craftauth.hpp) | [`example.cpp`](cpp/example.cpp) | C++17 y `libcurl`. Una sola cabecera. |
| Python | [`python/`](python/) | [`craftauth.py`](python/craftauth.py) | [`example.py`](python/example.py) | Python 3.8 o posterior. Solo biblioteca estándar. |

¿Usas otro lenguaje? La API de CraftAuth es HTTP con JSON, así que puedes integrarla desde cualquier lenguaje con un cliente HTTP (`curl`, `requests`, `HttpClient`, `fetch`, `WinHTTP`, etc.). Consulta la [referencia rápida de la API](GUIA.md#paso-8--referencia-rápida-de-la-api-http) y el ejemplo `curl` del [panel de CraftAuth](https://craftcode-website.pages.dev/craftauth#panel).

## Cómo añadir un SDK a tu proyecto

1. **Copia el archivo del SDK** de tu lenguaje (o clona este repositorio).
2. **Impórtalo** en tu proyecto con una de las líneas de abajo.
3. **Crea el cliente** con tu clave pública `pk_live_…` si la llamada sale de la app, o con la clave secreta `sk_live_…` si sale de tu servidor.
4. **Prueba la conexión** con `ping` y empieza a validar licencias o a iniciar sesión.

```bash
git clone https://github.com/MEMECRAFT12126/CraftAuth.git
```

### JavaScript

Copia [`javascript/craftauth.mjs`](javascript/craftauth.mjs) a tu proyecto. No hace falta instalar nada.

```js
import { CraftAuth, CraftAuthError } from "./craftauth.mjs"

const auth = new CraftAuth({ apiKey: "pk_live_TU_CLAVE_PUBLICA" })

console.log(await auth.ping())

const result = await auth.validateLicense({ licenseKey: "CA-XXXX-XXXX-XXXX-XXXX", deviceId: "mi-equipo" })
if (result.valid) console.log("Licencia válida:", result.license.plan)

// En tu servidor (nunca en la app): usa la clave secreta
const server = new CraftAuth({ apiKey: "sk_live_TU_CLAVE_SECRETA" })
const created = await server.createLicenses({ plan: "pro", maxActivations: 2, count: 1 })
console.log(created.licenses[0].key)
```

Prueba completa: edita `javascript/example.mjs` con tus claves y ejecuta `node javascript/example.mjs`.

### C#

Copia [`csharp/CraftAuth.cs`](csharp/CraftAuth.cs) a tu proyecto .NET (por ejemplo, crea uno con `dotnet new console` y añade el archivo).

```csharp
using CraftAuth;

using var auth = new CraftAuthClient("https://craftauth-api-production.bddjf00.workers.dev", "pk_live_TU_CLAVE_PUBLICA");
Console.WriteLine(await auth.PingAsync() ? "Conexión: ok" : "Conexión: error");

var validacion = await auth.ValidateLicenseAsync("CA-XXXX-XXXX-XXXX-XXXX", deviceId: "mi-equipo");
Console.WriteLine("Licencia válida: " + validacion.Valid);
```

Prueba completa: copia [`csharp/Example.cs`](csharp/Example.cs) al lado de `CraftAuth.cs` y ejecuta `dotnet run`.

### C++

Copia [`cpp/craftauth.hpp`](cpp/craftauth.hpp) a tu proyecto y enlaza `libcurl`:

```bash
g++ -std=c++17 tu_app.cpp -lcurl -o tu_app
```

```cpp
#include "craftauth.hpp"

craftauth::Client auth("https://craftauth-api-production.bddjf00.workers.dev", "pk_live_TU_CLAVE_PUBLICA");
craftauth::Json ping = auth.ping();
craftauth::Json validacion = auth.validateLicense("CA-XXXX-XXXX-XXXX-XXXX", "mi-equipo");
```

Prueba completa: [`cpp/example.cpp`](cpp/example.cpp). En Windows puedes instalar `curl` con vcpkg (`vcpkg install curl:x64-windows`).

### Python

Copia [`python/craftauth.py`](python/craftauth.py) a tu proyecto. Solo usa la biblioteca estándar (Python 3.8+).

```python
from craftauth import CraftAuth, CraftAuthError

auth = CraftAuth(api_key="pk_live_TU_CLAVE_PUBLICA")
print(auth.ping())

resultado = auth.validate_license("CA-XXXX-XXXX-XXXX-XXXX", device_id="mi-equipo")
if resultado["valid"]:
    print("Licencia válida:", resultado["license"]["plan"])
```

Prueba completa: edita [`python/example.py`](python/example.py) con tus claves y ejecuta `py -3 python/example.py` (o `python3 python/example.py`).

## Estructura del repositorio

```text
CraftAuth/
  javascript/   craftauth.mjs, example.mjs
  csharp/       CraftAuth.cs, Example.cs
  cpp/          craftauth.hpp, example.cpp
  python/       craftauth.py, example.py
  GUIA.md       Guía completa paso a paso
  README.md     Este archivo
```

## Documentación y panel

- Web de CraftAuth SDKs: https://craftcode-website.pages.dev/craftauth-sdk
- Panel de CraftAuth: https://craftcode-website.pages.dev/craftauth
- Guía paso a paso: [`GUIA.md`](GUIA.md) · https://craftcode-website.pages.dev/sdk/craftauth/README.md
- Web de CraftCode: https://craftcode-website.pages.dev
- Repositorio: https://github.com/MEMECRAFT12126/CraftAuth

## Métodos disponibles en los SDK

- **Cliente (con `pk_live_…` o `sk_live_…`):** `ping`, `validateLicense`, `activateLicense`, `deactivateLicense`, `register`, `login`, `me`, `logout`.
- **Servidor (solo con `sk_live_…`):** `project`, `listLicenses`, `createLicenses`, `updateLicense`, `revokeLicense`, `reactivateLicense`, `resetLicense`, `listActivations`, `deleteLicense`, `listUsers`, `createUser`, `setUserBanned`, `renameUser`, `deleteUser`.

Los nombres exactos de cada método (camelCase, PascalCase o snake_case) están en [`GUIA.md`](GUIA.md) y en cada archivo de SDK. Algunos SDK no incluyen todas las operaciones de servidor; si falta una, puedes llamar a la API HTTP directamente con la clave secreta.
