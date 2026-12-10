# 4 · Cargar el programa

[← Armado paso a paso](03-armado-paso-a-paso.md) · Siguiente: [Ajustes y mediciones →](05-ajustes-y-mediciones.md)

## Instalar las herramientas (una sola vez)

1. Instala **[Visual Studio Code](https://code.visualstudio.com/)**.
2. En VS Code, abre la pestaña de **Extensiones** (el ícono de cuadritos), busca **PlatformIO IDE** e instálala. La primera vez tarda unos minutos, porque descarga los compiladores.
3. Descarga este repositorio: botón verde **Code → Download ZIP**, o `git clone`.
4. En VS Code: **File → Open Folder…** y elige la carpeta **`firmware`** (la que contiene `platformio.ini`).

## Los 4 programas

| Entorno | Archivo | Qué hace | Cuándo usarlo |
|---|---|---|---|
| `paso1` | `src/pasos/paso1_motor.cpp` | Una vuelta en cada sentido, repetido | Etapa 5: probar el motor |
| `paso2` | `src/pasos/paso2_potenciometro.cpp` | La perilla controla la velocidad | Etapa 6: probar el potenciómetro |
| `paso3` | `src/pasos/paso3_display.cpp` | Muestra la perilla en el display, sin motor | Etapa 7: probar el display |
| `principal` | `src/main.cpp` | Todo junto, con rampa y comandos | Etapa 8 y uso normal |

## Compilar y cargar

Conecta el Nano por USB y abre la terminal de PlatformIO (ícono de la hormiga → **Miscellaneous → PlatformIO Core CLI**). Ahí el comando `pio` ya está disponible:

```sh
pio run -e paso1 -t upload       # cambia "paso1" por el entorno que quieras
```

O usa la barra de PlatformIO (abajo en VS Code): elige el entorno y pulsa la flecha **→ (Upload)**.

**Qué pasa al cargar:**
1. **Compilar:** el código en C++ se traduce a instrucciones que entiende el microcontrolador. Si hay un error de escritura, aparece aquí.
2. **Cargar (upload):** el resultado se envía al Nano por USB y queda guardado en su memoria. El Nano lo ejecuta cada vez que se enciende, aunque lo desconectes del computador.

Si termina con `[SUCCESS]`, está listo.

## Ver lo que dice el Nano (Monitor Serie)

```sh
pio device monitor
```

Muestra los mensajes del programa (por ejemplo `Nueva velocidad pedida: 30.0 RPM`). Con el programa principal, puedes escribir un número y Enter para cambiar la velocidad. Para salir: `Ctrl + C`.

## Cambiar ajustes

En `src/main.cpp`, la sección **2. AJUSTES** tiene los valores que puedes modificar sin tocar el resto:

| Constante | Por defecto | Qué cambia |
|---|---|---|
| `MICROPASOS` | `2` | Debe coincidir con MS1/MS2/MS3 (ver [Micropasos](02-conceptos.md#micropasos)) |
| `RPM_MINIMO`, `RPM_MAXIMO` | `-60`, `60` | Rango de la perilla. Para un rotador de tubos, 0 a 30 RPM da más precisión |
| `ZONA_MUERTA_RPM` | `1.0` | Qué tan ancha es la zona de "detenido" al centro de la perilla |
| `ACELERACION_RPM_POR_SEGUNDO` | `20` | Qué tan rápido acelera y frena |
| `DISPLAY_ANODO_COMUN` | `false` | Ponlo en `true` si tu display es de ánodo común |

Después de cambiar algo, vuelve a cargar con `pio run -e principal -t upload`.

## Problemas al cargar

| Síntoma | Qué probar |
|---|---|
| `No device found` / no encuentra el puerto | Prueba otro cable USB (algunos solo cargan). Cierra el Monitor Serie si está abierto. |
| Se queda pegado en `Connecting...` | Presiona **dos veces rápido** el botón RESET del Nano para dejarlo en modo de carga y vuelve a intentar. |
| Error de compilación | Lee la primera línea con `error:`: dice el archivo y la línea. Suele ser un `;` o una llave `}` que falta. |
