# 3 · Armado paso a paso

[← Conceptos clave](02-conceptos.md) · Siguiente: [Cargar el programa →](04-cargar-el-programa.md)

El armado está dividido en **etapas**, y al final de cada una hay una **prueba**. No pases a la siguiente etapa hasta que la prueba funcione: así, si algo falla, sabes que el problema está en lo último que conectaste.

> **Regla de oro:** conecta y desconecta cables siempre con la **fuente de 12 V apagada**. El USB puede quedar conectado mientras cableas la parte de 3.3 V, pero desconéctalo si no estás seguro.

**Colores sugeridos:** 🔴 rojo = 3.3 V · ⚫ negro = GND · 🟠 naranja = 12 V · 🟡 amarillo = STEP · 🔵 azul = DIR · 🟢 verde = EN y segmentos · 🟣 morado = A0 y comunes del display.

---

## Etapa 0 · Preparación

1. Inserta el **Nano ESP32** en la protoboard **cruzando el canal central**: una fila de pines a cada lado. Así cada pin queda en su propia columna.
2. Inserta el **A4988** también **cruzando el canal**, en otra zona de la protoboard.
3. Ubica en la serigrafía (las letras impresas) los pines que vas a usar:

| Nano ESP32 | | A4988 (fila 1) | | A4988 (fila 2) |
|---|---|---|---|---|
| 3V3, GND | | EN, MS1, MS2, MS3 | | VMOT, GND |
| D2 – D13 | | RST, SLP | | 2B, 2A, 1A, 1B |
| A0 – A3 | | STEP, DIR | | VDD, GND |

> **Orientación del A4988:** algunos módulos tienen el potenciómetro (trimpot) en un lado distinto. Guíate siempre por las letras impresas en la placa, no por la posición.

---

## Etapa 1 · Alimentación de 3.3 V

| # | Cable | Desde | Hacia |
|---|---|---|---|
| 1 | 🔴 | Nano **3V3** | riel superior **+** |
| 2 | ⚫ | Nano **GND** | riel superior **−** |
| 3 | ⚫ | riel superior **−** | riel inferior **−** |

Desde ahora, el riel superior + es el **riel de 3.3 V** y los rieles − son **GND**.

**✅ Prueba:** conecta el USB. Con el multímetro en **V⎓ (20 V)**, punta negra en el riel − y punta roja en el riel superior +, deberías leer **~3.3 V**.

---

## Etapa 2 · Driver A4988: parte lógica

| # | Cable | Desde | Hacia | Por qué |
|---|---|---|---|---|
| 4 | 🔴 | A4988 **VDD** | riel de **3.3 V** | alimenta la lógica del driver |
| 5 | ⚫ | A4988 **GND** (el que está junto a VDD) | riel **−** | GND común |
| 6 | 🔴 | A4988 **RST** | A4988 **SLP** | puente: ambos "activos en bajo" |
| 7 | 🔴 | A4988 **SLP** | riel de **3.3 V** | mantener el driver despierto |
| 8 | 🔴 | A4988 **MS1** | riel de **3.3 V** | medio paso |

**MS2 y MS3 quedan sin conectar.** Ver [Micropasos](02-conceptos.md#micropasos).

> ⚠️ **VDD va a 3.3 V, nunca a 12 V.**

---

## Etapa 3 · Señales de control

| # | Cable | Desde (Nano) | Hacia (A4988) | Qué lleva |
|---|---|---|---|---|
| 9 | 🟡 | **D2** | **STEP** | pulsos: 1 pulso = 1 micropaso |
| 10 | 🔵 | **D3** | **DIR** | sentido: HIGH = horario |
| 11 | 🟢 | **D4** | **EN** | LOW = driver encendido |

---

## Etapa 4 · Potencia (12 V)

**Fuente apagada** durante toda esta etapa.

| # | Cable | Desde | Hacia |
|---|---|---|---|
| — | condensador 100 µF | pata **+** a la columna de **VMOT** | pata **−** (franja blanca) a la columna del **GND** junto a VMOT |
| 12 | ⚫ | fuente **−** | riel inferior **−** |
| 13 | 🟠 | A4988 **VMOT** | riel inferior **+** (desde ahora, el **riel de 12 V**) |
| 14 | ⚫ | A4988 **GND** (junto a VMOT) | riel inferior **−** |
| 15 | 🔴 | fuente **+** | **interruptor** → riel de **12 V** |

### Cómo va el interruptor
El interruptor va **en serie** en el cable del + de la fuente:

```
Fuente +  ──►  [columna libre]  ◄──  pata 1 del interruptor
                                          │
                                    [interruptor]
                                          │
Riel de 12 V  ◄────────────────────  pata 2 del interruptor

Fuente −  ──►  riel −  (sin interruptor)
```

Para saber qué patas usar, mide con el multímetro en continuidad (·))) ): el par que **pita solo en "I"** es el interruptor. Si dos patas pitan siempre, están unidas por dentro y son el mismo punto. Ver [Ajustes: interruptor](05-ajustes-y-mediciones.md#5-identificar-las-patas-de-un-interruptor).

> ⚠️ **Nunca** conectes nada del lado de 3.3 V (Nano, VDD, potenciómetro, display) al riel de 12 V.

**✅ Prueba:** enciende la fuente a **12 V**, con el interruptor en **I**. Mide entre VMOT y GND: **~12 V**. Con el interruptor en **O**: **0 V**. Apaga la fuente.

---

## Etapa 5 · Motor

### 5.1 Identificar las bobinas
Con el motor **suelto** y el multímetro en **Ω (200)**, mide entre pares de cables:

- **≈ 2–5 Ω** → los dos cables son de la **misma bobina**.
- **OL / "1"** → son de bobinas distintas.

De las 6 combinaciones posibles, solo **2** marcan ohms bajos, y entre las dos usan los 4 cables. Las dos bobinas deben marcar casi lo mismo. Detalle en [Ajustes](05-ajustes-y-mediciones.md#2-identificar-las-bobinas-del-motor).

### 5.2 Ajustar el Vref (con el motor desconectado)
Antes de conectar el motor, ajusta el límite de corriente del driver. Ver [Ajustar el Vref](05-ajustes-y-mediciones.md#3-ajustar-el-vref). Si tienes dudas, **0.45 V** es un punto de partida seguro para un motor de 1 A con cualquier placa.

### 5.3 Conectar el motor (fuente apagada)

| # | Desde | Hacia |
|---|---|---|
| 16–17 | bobina A (los 2 cables) | A4988 **1A** y **1B** |
| 18–19 | bobina B (los 2 cables) | A4988 **2A** y **2B** |

> ⚠️ **Nunca conectes ni desconectes el motor con la fuente encendida.**

**✅ Prueba:** carga el programa del **paso 1** (`pio run -e paso1 -t upload`, ver [Cargar el programa](04-cargar-el-programa.md)) y enciende la fuente. El motor debe dar **1 vuelta por segundo** en un sentido, esperar 1 s, dar otra vuelta en el otro sentido y repetir.

- **Gira al revés de lo esperado** → no pasa nada. Si quieres, intercambia los dos cables de **una** bobina (con la fuente apagada).
- **Zumba o vibra sin girar** → ver [Problemas frecuentes](06-problemas-frecuentes.md#el-motor-zumba-y-vibra).

---

## Etapa 6 · Potenciómetro

| # | Cable | Desde (potenciómetro) | Hacia |
|---|---|---|---|
| 20 | ⚫ | pata **izquierda** | riel **−** |
| 21 | 🔴 | pata **derecha** | riel de **3.3 V** (¡no 12 V!) |
| 22 | 🟣 | pata **del medio** (cursor) | Nano **A0** |

Si al girar la perilla la velocidad aumenta hacia el lado contrario al que esperabas, intercambia los cables de las patas izquierda y derecha.

**✅ Prueba:** carga el **paso 2** (`pio run -e paso2 -t upload`) y abre el Monitor Serie (`pio device monitor`). La lectura de A0 debe ir de **~0** a **~4095** al recorrer la perilla, y el motor debe ir de −60 a +60 RPM, deteniéndose al centro.

---

## Etapa 7 · Display

### 7.1 Ubicar los pines del display
Para displays de 12 pines (5641AS, 3461AS): míralo **de frente, con los puntos decimales abajo**.

```
   12  11  10   9   8   7      ← pines de arriba
  ┌──────────────────────┐
  │  8.   8.   8.   8.   │
  │ DIG1 DIG2 DIG3 DIG4  │
  └──────────────────────┘
    1   2   3   4   5   6      ← pines de abajo
```

| Pin del display | Señal | Va al pin del Nano | | Pin del display | Señal | Va al pin del Nano |
|---|---|---|---|---|---|---|
| 11 | a | **D5** (con resistencia) | | **12** | **DIG1** | **D13** |
| 7 | b | **D6** (con resistencia) | | 9 | DIG2 | **A1** |
| 4 | c | **D7** (con resistencia) | | 8 | DIG3 | **A2** |
| 2 | d | **D8** (con resistencia) | | 6 | DIG4 | **A3** |
| 1 | e | **D9** (con resistencia) | | | | |
| 10 | f | **D10** (con resistencia) | | | | |
| 5 | g | **D11** (con resistencia) | | | | |
| 3 | dp | **D12** (con resistencia) | | | | |

### 7.2 Conectar
- **Segmentos (cables 23 a 30):** cada uno pasa por una **resistencia de 1 kΩ** (o 470 Ω si quieres más brillo). Una forma cómoda: la resistencia une la columna del pin del Nano con una columna libre, y de ahí sale el cable al display.
- **Comunes (cables 31 a 34):** van directo, sin resistencia.

> **Lección del prototipo real:** el cable de **DIG1** (pin 12 → D13) quedó mal puesto. El display mostraba solo 3 guiones (`---` en vez de `----`) y nunca el signo menos. Los números positivos se veían bien, así que el error pasó desapercibido hasta probar velocidades negativas.

**✅ Prueba:** carga el **paso 3** (`pio run -e paso3 -t upload`). Al arrancar, cada dígito muestra `8.` durante medio segundo, de izquierda a derecha. Si un dígito no se enciende, revisa su común. Si un segmento falta en todos los dígitos, revisa ese segmento. Después, el display muestra la velocidad que marca la perilla.

---

## Etapa 8 · Todo junto

Carga el programa completo: `pio run -e principal -t upload`.

**✅ Pruebas finales:**

1. **Perilla al centro** → el motor se detiene y el display muestra `----`.
2. **Perilla a la derecha** → acelera durante ~3 s hasta `60.0`.
3. **Perilla a la izquierda** → frena, se detiene y acelera hacia el otro lado. El display muestra `-60.0`, con el signo menos.
4. **Velocidad real:** a 60 RPM, pega un trozo de cinta en el eje y cuenta **10 vueltas en 10 segundos**. Si cuentas unas 20, MS1 no está a 3.3 V. Si cuentas menos de 10, revisa MS2 y MS3, o el motor está perdiendo pasos.
5. **Temperatura:** después de 5 minutos, el chip del A4988 y el motor deben estar **tibios**. Si queman al tacto, baja el Vref.
6. **Interruptor:** en **O**, el motor queda suelto. El display sigue encendido porque el Nano recibe energía del USB.

🎉 **¡Listo!** Si algo no funcionó, revisa [Problemas frecuentes](06-problemas-frecuentes.md).

---

## Etapas 9 a 11 · Versión portátil

Para que el rotador funcione sin la fuente de laboratorio ni el computador, sigue con [Batería portátil](07-bateria-portatil.md): pack 3S de 18650, BMS y cargador USB-C en una placa preperforada, interruptor en el P+, VIN del Nano a 12 V y, al final, desconectar el USB del computador.
