# BioTilt Rotator — Guía para replicarlo

> 🇬🇧 **English version:** [english/README.md](english/README.md)

Un **rotador de tubos de laboratorio** hecho con un Arduino Nano ESP32, un motor paso a paso NEMA 17 y un driver A4988. Gira entre −60 y +60 RPM, acelera y frena suave, y muestra la velocidad en un display de 4 dígitos.

Este repositorio está pensado para **personas que recién empiezan en electrónica**. El código está comentado línea por línea, y la guía explica cada concepto a medida que lo necesitas.

> 💡 **¿Primera vez?** Antes de comprar o soldar nada, arma el circuito en el simulador del repositorio **BioTiltRotator_Simulation**. Te lleva cable por cable, explica cada concepto y no hay riesgo de quemar nada.

---

## Qué hace

| Función | Cómo |
|---|---|
| Gira tubos a velocidad constante | Motor paso a paso NEMA 17 |
| Elegir la velocidad y el sentido | Perilla (potenciómetro): izquierda = −60, centro = detenido, derecha = +60 RPM |
| Arranca y frena suave | Rampa de 20 RPM por segundo |
| Mostrar la velocidad | Display de 7 segmentos, 4 dígitos (ej. `-12.5`) |
| Control desde el computador | Monitor Serie: escribe `30` + Enter |
| Cortar la energía | Interruptor KCD1 en la línea de 12 V |
| Funcionar sin enchufe ni computador | Batería 3S de celdas 18650, con BMS y cargador USB-C (~12 h de autonomía) |

## Cómo funciona (de un vistazo)

```mermaid
flowchart LR
    POT["Potenciómetro<br/>(perilla)"] -- "0–3.3 V en A0" --> NANO["Arduino<br/>Nano ESP32"]
    NANO -- "STEP / DIR / EN<br/>(D2, D3, D4)" --> DRV["Driver<br/>A4988"]
    BAT["Batería 3S + BMS<br/>(cargador USB-C)"] -- "12 V vía interruptor<br/>VMOT" --> DRV
    BAT -- "12 V → VIN" --> NANO
    DRV -- "2 bobinas" --> MOTOR["Motor<br/>NEMA 17"]
    NANO -- "12 cables<br/>(D5–D13, A1–A3)" --> DISP["Display<br/>4 dígitos"]
```

1. El **potenciómetro** entrega un voltaje entre 0 y 3.3 V según dónde esté la perilla.
2. El **Nano** lo lee, lo convierte en una velocidad y genera **pulsos**: más pulsos por segundo = más rápido.
3. El **driver A4988** convierte cada pulso en corriente para las bobinas del motor, usando la energía de los 12 V (fuente de laboratorio mientras armas, batería 3S en el equipo terminado).
4. El **motor** avanza un pasito por cada pulso.
5. Mientras tanto, el Nano muestra la velocidad en el **display**.

## Ruta de aprendizaje

| # | Documento | Qué aprendes |
|---|---|---|
| 0 | [Introducción](docs/00-introduccion.md) | Qué problema resuelve el equipo, antecedentes y referencias |
| 1 | [Materiales](docs/01-materiales.md) | Qué comprar y para qué sirve cada pieza |
| 2 | [Conceptos clave](docs/02-conceptos.md) | Voltaje, GND, pulsos, ADC, micropasos, multiplexado… |
| 3 | [Armado paso a paso](docs/03-armado-paso-a-paso.md) | Cada cable, en orden, con pruebas entre etapas |
| 4 | [Cargar el programa](docs/04-cargar-el-programa.md) | Instalar PlatformIO y subir el firmware al Nano |
| 5 | [Ajustes y mediciones](docs/05-ajustes-y-mediciones.md) | Usar el multímetro, ajustar el Vref, verificar la velocidad |
| 6 | [Problemas frecuentes](docs/06-problemas-frecuentes.md) | Qué hacer si algo no funciona |
| 7 | [Batería portátil](docs/07-bateria-portatil.md) | Pack 3S de 18650, BMS, cargador USB-C, placa de potencia, VIN y cómo cargarlo |

## Conexiones (resumen)

| Desde | Hacia | Para qué |
|---|---|---|
| Nano **3V3** | riel **+ (3.3 V)** | alimentar la lógica |
| Nano **GND** | riel **−** | referencia común (0 V) |
| A4988 **VDD** | 3.3 V | lógica del driver |
| A4988 **GND** (ambos) | GND | GND común |
| A4988 **RST ↔ SLP** | puente entre ellos, y a 3.3 V | mantener el driver despierto |
| A4988 **MS1** | 3.3 V | medio paso (MS2 y MS3 libres) |
| Nano **D2** | A4988 **STEP** | pulsos de paso |
| Nano **D3** | A4988 **DIR** | sentido de giro |
| Nano **D4** | A4988 **EN** | habilitar el driver (LOW = encendido) |
| Fuente **+ 12 V** (vía interruptor) | A4988 **VMOT** | energía del motor (mientras armas) |
| Fuente **−** | GND | GND común |
| Condensador **100 µF** | entre VMOT y GND | proteger el driver |
| Motor bobina A | A4988 **1A / 1B** | |
| Motor bobina B | A4988 **2A / 2B** | |
| Potenciómetro extremos | **3.3 V** y **GND** | |
| Potenciómetro centro | Nano **A0** | leer la perilla |
| Display segmentos a–g, dp | Nano **D5–D12** (con resistencia de 1 kΩ) | |
| Display DIG1–DIG4 | Nano **D13, A1, A2, A3** | multiplexado |

### Versión portátil (batería)

| Desde | Hacia | Para qué |
|---|---|---|
| Celda 1 + → Celda 2 −, Celda 2 + → Celda 3 − | | pack 3S (11,1 V, 12,6 V llena) |
| Celdas (B−, B1, B2, B+) | BMS **B−, B1, B2, B+** (vía postes en la placa preperforada) | el BMS mide cada celda |
| Cargador **BAT** | poste **P+** | cargar la batería |
| Cargador **GND** | poste **P−** | |
| Poste **P+** | interruptor KCD1 → riel de **12 V** (J4 +) | reemplaza a la fuente |
| Poste **P−** | riel **−** (J4 −) | GND común |
| Nano **VIN** | riel de **12 V** | el Nano funciona sin USB |

El detalle de cada conexión, con diagramas de los pines, está en [Armado paso a paso](docs/03-armado-paso-a-paso.md) y en [Batería portátil](docs/07-bateria-portatil.md).

## ⚠️ Reglas de seguridad

1. **Cablea siempre con la fuente de 12 V apagada.**
2. **Nunca conectes ni desconectes el motor con la fuente encendida**: el pico de voltaje quema el A4988.
3. **Los pines del Nano ESP32 son de 3.3 V.** Nunca les llegan 5 V ni 12 V.
4. **VDD del driver va a 3.3 V; VMOT va a 12 V.** Confundirlos quema el driver.
5. **Ajusta el Vref antes de usar el motor por mucho rato** (ver [Ajustes](docs/05-ajustes-y-mediciones.md)).
6. **Nunca hagas un cortocircuito en una celda o en el pack de litio**, y usa **una sola fuente a la vez** (fuente de laboratorio *o* batería).
7. **Los 12 V entran al Nano solo por VIN**, nunca por 3V3 ni VBUS.
8. **Para cargar, el USB-C va al cargador 3S, no al Nano**, con el interruptor en **O**.

## Diseño 3D (Onshape)

La caja, el soporte del motor, el eje y los discos portatubos están diseñados en Onshape:

**➡️ [Abrir el diseño 3D en Onshape](https://cad.onshape.com/documents/a6bc048af111c9ea02c549e0/w/f663a6d0ea38a6a86e12286a/e/4cc1d0cf6e4f11c1fe431934)**

- Puedes **ver** el ensamblaje y girarlo en el navegador, sin instalar nada.
- Para **modificarlo**, crea una cuenta gratuita y usa **Make a copy**: se crea tu propia copia, y el original no cambia.
- Para **imprimir** una pieza: clic derecho en la pieza → **Export…** → **STL**.

## Estructura del repositorio

```
BioTiltRotator_Replicate/
├── README.md                ← estás aquí
├── docs/                    ← la introducción (00) y la guía, en orden (01 a 07)
├── english/                 ← versión completa en inglés (guía + firmware)
└── firmware/                ← proyecto de PlatformIO
    ├── platformio.ini       ← define los 4 programas
    └── src/
        ├── main.cpp         ← programa completo
        └── pasos/
            ├── paso1_motor.cpp          ← solo el motor
            ├── paso2_potenciometro.cpp  ← motor + perilla
            └── paso3_display.cpp        ← solo el display
```

Los programas de `pasos/` agregan **una pieza a la vez**. Úsalos mientras armas: si algo falla, sabes exactamente dónde buscar.

## Probado con

- Arduino Nano ESP32
- Driver A4988 en placa HW-434 (roja, genérica)
- Motor NEMA 17 de 1 A / 4.25 V / 17 N·cm (bobinas de ~4.8 Ω), con Vref = 0.45 V
- Motor NEMA 17 de mayor torque, con Vref = 0.74 V
- Fuente de laboratorio a 12 V (consumo medido: ~0.2 A, 2.6 W a 60 RPM)
- Batería 3S de celdas 18650 (3600 + 3600 + 2400 mAh) con BMS 3S y cargador USB-C 3S en placa preperforada
