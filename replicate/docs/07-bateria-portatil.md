# 7 · Batería portátil (3S + BMS + cargador)

[← Problemas frecuentes](06-problemas-frecuentes.md) · [Volver al inicio](../README.md)

Hasta la [etapa 8](03-armado-paso-a-paso.md#etapa-8--todo-junto), el motor usa una fuente de laboratorio y el Nano se alimenta por el USB del computador. En esta parte reemplazas las dos cosas por una **batería de 3 celdas 18650**, con su **BMS** (protección) y un **cargador USB-C 3S**, montados en una **placa preperforada** (la "placa de potencia"). Así el rotador funciona solo, sin cables al enchufe ni al computador.

> 💡 Esta parte también está en el simulador **BioTiltRotator_Simulation** (fases 9, 10 y 11). Practícala ahí antes de soldar.

---

## Conceptos

### Celda 18650
Pila de litio recargable de 18 mm × 65 mm. Su voltaje depende de la carga: **4,2 V** llena, **3,7 V** a media carga y **3,0 V** vacía. No debe bajar de ~2,5 V ni pasar de 4,2 V. Para evitarlo se usa un BMS.

### Por qué 3 en serie (3S)
En serie, los voltajes se suman: 3 × 3,7 V = **11,1 V** (12,6 V llena, ~9 V vacía). El A4988 necesita **al menos 8 V** en VMOT. Con 2 celdas (7,4 V) no alcanza y con 3 sí. Por la misma razón, el cargador debe ser **3S**: entrega 12,6 V, que es el máximo del pack.

### Celdas parejas
Usa celdas del mismo modelo y con carga parecida: mide cada una y comprueba que no difieran en más de **0,1 V**. En el prototipo se mezcló una celda de 2400 mAh con dos de 3600 mAh. Funciona, pero la celda más chica se descarga primero y limita la autonomía.

### BMS (Battery Management System)
Es la placa que **protege** la batería. Corta la salida si una celda baja de ~2,5 V (sobredescarga), si sube de ~4,25 V (sobrecarga) o si hay un cortocircuito. Para eso mide **cada celda por separado** con los cables **B−, B1, B2 y B+**. Muchos BMS también **balancean**: descargan un poco la celda más llena para que las tres terminen la carga con el mismo voltaje.

- Los pads **B** van a la **batería** (*Battery*).
- Los pads **P** van a lo que usa o carga la batería (*Pack*): el rotador y el cargador se conectan en **P+ / P−**, nunca directo a las celdas.
- En el BMS del prototipo, B+ y P+ son la misma pista. La protección actúa sobre el negativo: **P−** pasa por los transistores (MOSFET) del BMS. Por eso el GND del circuito se toma de P−, no de B−.

### Carga CC/CV
Primero, el cargador entrega **corriente constante** (CC, por ejemplo 1 A) mientras el voltaje sube. Al llegar a **12,6 V**, mantiene ese **voltaje constante** (CV) y la corriente baja sola. La batería está llena cuando ya casi no entra corriente: el LED pasa de rojo a verde.

### Autonomía
Con 3 celdas de 3000 mAh, el pack guarda ~33 Wh (3000 mAh × 11,1 V). El rotador consume **~2,6 W a 60 RPM** (medido en el prototipo). Con esos valores, la batería dura unas **12 horas**.

### VIN del Nano
El Nano ESP32 tiene un regulador interno: por el pin **VIN** acepta entre **6 y 21 V** y los convierte en los 3,3 V que usa. Así, la misma batería que mueve el motor alimenta al Nano. Los 12 V solo pueden entrar por **VIN**. Si llegan a 3V3, a VBUS o a un pin D/A, el ESP32 se quema.

---

## Materiales adicionales

| Cantidad | Componente | Notas |
|---|---|---|
| 3 | **Celdas 18650** de litio | Mismo modelo y carga parecida. Con **protección plana** (*flat top*) si vas a soldar tiras de níquel |
| 1 | **Portapilas 3 × 18650** o **tiras de níquel** | Para unir las celdas en serie |
| 1 | **BMS 3S** (con pads B−, B1, B2, B+, P+, P−) | Que soporte al menos 3 A |
| 1 | **Módulo cargador USB-C 3S** (salida 12,6 V) | Con pads **BAT** y **GND** de salida. Los pads VIN/GND de entrada no se usan |
| 1 | **Placa preperforada** (perfboard) | Cada agujero está aislado: las uniones se hacen con soldadura |
| ~8 | **Pines macho** (tira de headers) | Se sueldan como **postes**: B−, B1, B2, B+, P+, P− |
| 1 | **Interruptor KCD1** (rocker, I/O) | El mismo interruptor de la etapa 4, ahora en el P+ de la batería |
| — | Cable de varios colores, soldador, estaño y termorretráctil | |
| 1 | **Cargador de pared USB-C de 5 V y al menos 2 A** | Uno de celular sirve |

---

## ⚠️ Seguridad con litio

1. Una celda en cortocircuito entrega **decenas de amperes**: se calienta, se hincha y puede incendiarse. Nunca unas los dos bornes de una celda ni del pack.
2. Arma todo con las celdas **fuera del portapilas**, o sin la última tira de níquel, y conéctalas **al final**.
3. **Nunca** unas la salida de la fuente de laboratorio con la de la batería. Si sus voltajes son distintos, una empuja corriente hacia la otra. Usa **una sola fuente a la vez**.
4. **No cargues la batería sin supervisión**, y no cargues celdas golpeadas, hinchadas o calientes.

---

## Etapa 9 · Pack 3S

| # | Desde | Hacia | Para qué |
|---|---|---|---|
| 35 | Celda 1 **+** | Celda 2 **−** | serie |
| 36 | Celda 2 **+** | Celda 3 **−** | serie |

En serie, el **+** de una celda va al **−** de la siguiente. Si unieras + con + (en paralelo), el voltaje seguiría siendo 3,7 V.

**✅ Prueba:** entre el **−** de la celda 1 y el **+** de la celda 3 hay **~11 V** (entre 9 y 12,6 V, según la carga).

Después, **apaga la fuente de laboratorio y quita sus dos cables** (+ y −) de la protoboard. Desde ahora, los 12 V vienen de la batería.

---

## Etapa 10 · Placa de potencia (BMS y cargador)

Suelda en la placa preperforada **6 postes** (pines macho) y rotúlalos: **B−, B1, B2, B+, P+, P−**. En cada poste, el cable del BMS y el de la celda (o del cargador) se sueldan en la **base del mismo pin**. Así quedan unidos, y puedes medir cada punto en la punta del pin sin tocar el BMS.

### 10.1 Sense del BMS (en este orden)

| # | Cable | Desde (BMS) | Desde (celdas) | Poste |
|---|---|---|---|---|
| 37–38 | ⚫ | **B−** | Celda 1 **−** | **B−** |
| 39–40 | 🟡 | **B1** | Celda 1 **+** / Celda 2 **−** | **B1** |
| 41–42 | 🟡 | **B2** | Celda 2 **+** / Celda 3 **−** | **B2** |
| 43–44 | 🟠 | **B+** | Celda 3 **+** | **B+** |

> **Mide antes de soldar:** con la punta negra del multímetro en el **−** de la celda 1, mide la punta suelta de cada cable de celda. Debes leer **~0 V** (B−), **~3,7 V** (B1), **~7,4 V** (B2) y **~11,1 V** (B+). Si un valor no calza, ese cable va a otra celda.

> ⚠️ **El orden importa:** conecta B−, B1, B2 y B+, en ese orden. Si un cable va a la celda equivocada, el BMS recibe un voltaje que no espera y puede dañarse.

Algunos BMS marcan **B1 como "4,2V"** y **B2 como "8,4V"**: es el voltaje máximo de ese punto con la batería llena.

### 10.2 Salida del BMS

| # | Cable | Desde | Poste |
|---|---|---|---|
| 45 | 🔴 | BMS **P+** | **P+** |
| 46 | ⚫ | BMS **P−** | **P−** |

**✅ Prueba:** entre los postes **P+ y P−** debes leer el voltaje del pack (**~11–12,6 V**). Si mides **0 V**, el BMS puede estar "dormido": algunos arrancan con la salida cortada y despiertan al conectarles el cargador unos segundos (ver 10.3).

### 10.3 Cargador USB-C 3S

| # | Cable | Desde (cargador) | Poste |
|---|---|---|---|
| 47 | 🔴 | **BAT** (+) | **P+** |
| 48 | ⚫ | **GND** (−) | **P−** |

> **Lección del prototipo real:** el cable rojo del cargador quedó soldado en el pad **GND** en vez de **BAT**. Hubo que desoldarlo y moverlo. Antes de soldar, **lee la serigrafía de cada pad**. Los pads **VIN y GND** junto al conector USB-C son la **entrada** de 5 V y **no se usan**.

**✅ Prueba del cargador (antes de unirlo a P+/P−):** con el USB-C enchufado y la salida suelta, mide entre BAT y GND. Debe marcar **~12,6 V**. Si marca 4,2 V u 8,4 V, el cargador es 1S o 2S y no sirve.

**✅ Prueba de carga:** enchufa el USB-C del cargador. El LED se pone **rojo** mientras carga y **verde** cuando termina. Con las celdas vacías, una carga completa toma varias horas.

---

## Etapa 11 · Interruptor, 12 V y VIN

**Interruptor en O** durante toda esta etapa.

| # | Cable | Desde | Hacia |
|---|---|---|---|
| 49 | 🟠 | poste **P+** | **pata 1** del interruptor KCD1 |
| 50 | 🟠 | **pata 2** del interruptor | riel de **12 V** (donde está VMOT). En la placa definitiva: bornera **J4 +** |
| 51 | ⚫ | poste **P−** | riel **−** (GND). En la placa definitiva: bornera **J4 −** |
| 52 | 🟠 | Nano **VIN** | riel de **12 V** |

```
Celdas ─► BMS ─► P+ ──┬── Cargador BAT
                      └── Interruptor KCD1 ──► 12 V (J4 +) ──┬── VMOT (A4988)
                                                             └── VIN (Nano)
              ─► P− ──┬── Cargador GND
                      └── GND (J4 −) ── GND del Nano y del driver
```

- En el poste **P+** quedan tres cables: el P+ del BMS, el BAT del cargador y el del interruptor.
- El **BMS y el cargador quedan antes del interruptor**. Por eso la batería se puede cargar con el rotador apagado.
- **GND común:** igual que con la fuente, P− se une al GND del Nano y del driver. Sin esa unión, el driver no entiende los pulsos del Nano.

> ⚠️ Los 12 V van a **VIN**, nunca a **3V3**, **VBUS** ni a un pin D/A.

**✅ Pruebas antes de cerrar la caja:**

| Medir entre | Interruptor | Debe marcar |
|---|---|---|
| P+ y P− | cualquiera | ~11–12,6 V |
| J4 + (riel de 12 V) y J4 − | **I** | ~11–12,6 V |
| J4 + y J4 − | **O** | 0 V |
| VIN del Nano y GND | **I** | ~11–12,6 V |

Revisa también que ningún cable pelado toque otro.

### Encender y desconectar el computador

1. Con el programa completo ya cargado (`pio run -e principal -t upload`), pasa el interruptor a **I**. El motor gira con la energía de la batería.
2. **Desconecta el USB del computador.** Solo se usó para cargar el programa, usar el Monitor Serie y alimentar el Nano mientras armabas. El programa queda guardado en la memoria del ESP32, y el rotador debe **seguir girando** con la batería.
3. **Interruptor en O:** se apagan el motor **y** el Nano (display apagado).

¿Quieres reprogramarlo? Vuelve a conectar el USB. Puede quedar conectado junto con la batería, porque el Nano elige solo de qué fuente alimentarse.

---

## Cargar después de usar

1. Pasa el interruptor a **O**. Así el motor no gasta energía mientras carga.
2. Enchufa el USB-C **en el cargador 3S, no en el Nano**, con un cargador de pared de **5 V y al menos 2 A**. El puerto USB de un computador entrega menos corriente: la carga es más lenta o puede cortarse.
3. Espera a que el LED pase de **rojo** a **verde** (12,6 V).

| USB-C | Para qué | Cuándo |
|---|---|---|
| **Del Nano** | Cargar el programa y abrir el Monitor Serie | Solo al programar |
| **Del cargador 3S** | Recibir 5 V y subirlos a 12,6 V para cargar la batería por P+ / P− | En el uso diario |

Si confundes los cables no pasa nada grave: el Nano no carga la batería y el cargador no programa el Nano.

---

## Problemas frecuentes con la batería

### 0 V entre P+ y P−
- El BMS está "dormido": enchufa el cargador unos segundos.
- El BMS cortó por sobredescarga: alguna celda bajó de ~2,5 V. Mide cada celda entre los postes (B−→B1, B1→B2, B2→B+). Carga el pack.
- Hay una soldadura fría en el poste P− o en B−.

### El cargador no carga o el LED no enciende
- El cable rojo está en **GND** en vez de **BAT**: fue el error del prototipo real.
- El USB-C está en los pads de **entrada** VIN/GND, o el cargador de pared entrega menos de 2 A.
- El cargador no es 3S: mídelo sin batería (debe dar ~12,6 V).

### El BMS se calienta o una celda se calienta
Desconecta todo **de inmediato**. Revisa que los cables sense estén en orden (B−, B1, B2, B+) midiendo cada poste: ~0 / 3,7 / 7,4 / 11,1 V.

### Con la batería, el motor anda pero el display está apagado
Falta el cable **VIN → riel de 12 V**, o está en otro pin. Mientras el USB estuvo conectado, el Nano se alimentaba por ahí y la falla no se notaba.

### Al quitar el USB, todo se apaga
Igual que el anterior: el Nano no recibe 12 V por **VIN**, o el interruptor está en **O**.

### La autonomía es mucho menor a ~12 h
- Las celdas no son parejas: la de menor capacidad limita todo el pack.
- La carga quedó incompleta: espera el LED verde.
- El Vref está muy alto y el motor consume más de lo necesario (ver [Ajustes](05-ajustes-y-mediciones.md#3-ajustar-el-vref)).
