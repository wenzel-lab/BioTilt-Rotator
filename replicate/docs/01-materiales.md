# 1 · Materiales

[← Volver al inicio](../README.md) · Siguiente: [Conceptos clave →](02-conceptos.md)

## Componentes

| Cantidad | Componente | Para qué sirve | Notas |
|---|---|---|---|
| 1 | **Arduino Nano ESP32** | El "cerebro": ejecuta el programa | Trabaja a **3.3 V**. Se conecta por USB-C |
| 1 | **Driver A4988** | Convierte los pulsos del Nano en corriente para el motor | Placa roja genérica (HW-434) o Pololu (verde/morada). Mejor si trae disipador |
| 1 | **Motor paso a paso NEMA 17** bipolar (4 cables) | Hace girar los tubos | Revisa la etiqueta: corriente nominal (ej. 1 A o 1.5 A) |
| 1 | **Fuente DC de 12 V**, 1 A o más | Energía del motor mientras armas | Fuente de laboratorio o adaptador de pared con salida DC. En el equipo terminado la reemplaza la batería |
| 1 | **Condensador electrolítico 100 µF**, 25 V o más | Protege al driver de picos de voltaje | Tiene polaridad: la pata más corta (marcada con −) va a GND |
| 1 | **Potenciómetro 10 kΩ** lineal | Perilla para elegir la velocidad | Cualquier valor entre 5 kΩ y 100 kΩ sirve |
| 1 | **Display 7 segmentos, 4 dígitos, cátodo común** | Mostrar la velocidad | Modelos 5641AS o 3461AS (12 pines) |
| 8 | **Resistencias de 1 kΩ** (o 470 Ω) | Limitar la corriente de cada segmento del display | Ver [Conceptos: ley de Ohm](02-conceptos.md#ley-de-ohm) |
| 1 | **Interruptor basculante** (rocker, I/O) | Cortar los 12 V del motor | Cualquiera de 2 o 3 patas que aguante más de 1 A |
| 1 | **Protoboard** de 830 puntos | Armar sin soldar | |
| ~40 | **Cables jumper** macho-macho | Conexiones | Ideal en varios colores |
| 1 | **Cable USB-C** de datos | Programar y alimentar el Nano | Algunos cables solo cargan y no transmiten datos |

### Para la versión portátil

| Cantidad | Componente | Para qué sirve | Notas |
|---|---|---|---|
| 3 | **Celdas 18650** de litio | Batería 3S (11,1 V) | Mismo modelo y carga parecida (diferencia < 0,1 V) |
| 1 | **Portapilas 3 × 18650** o **tiras de níquel** | Unir las celdas en serie | |
| 1 | **BMS 3S** | Proteger las celdas (sobrecarga, sobredescarga, cortocircuito) | Pads B−, B1, B2, B+, P+, P−; al menos 3 A |
| 1 | **Módulo cargador USB-C 3S** | Cargar el pack a 12,6 V | Salida en pads BAT y GND |
| 1 | **Placa preperforada** + tira de **pines macho** | Placa de potencia con postes B−, B1, B2, B+, P+, P− | |
| 1 | **Cargador de pared USB-C**, 5 V y al menos 2 A | Alimentar el cargador 3S | Uno de celular sirve |

Detalle en [Batería portátil](07-bateria-portatil.md).

## Herramientas

| Herramienta | Para qué |
|---|---|
| **Multímetro** | Identificar las bobinas del motor, medir el Vref, revisar conexiones, medir las celdas |
| **Soldador**, estaño y termorretráctil | Placa de potencia (BMS, cargador, postes) |
| **Destornillador pequeño** (de precisión) | Ajustar el trimpot del A4988 |
| **Computador** con VS Code + PlatformIO | Cargar el programa (ver [Cargar el programa](04-cargar-el-programa.md)) |
| Cinta adhesiva | Marcar el eje del motor para contar vueltas, aislar cables sueltos |

## Sobre el motor

El dato importante de un NEMA 17 es la **corriente por bobina** (en la etiqueta: *Rated current*, por ejemplo `1.0A`). Con ella se ajusta el Vref del driver (ver [Ajustes](05-ajustes-y-mediciones.md#3-ajustar-el-vref)).

Que la etiqueta diga un voltaje bajo (ej. `4.25V`) **no es un problema** aunque la fuente sea de 12 V: el A4988 limita la corriente, no el voltaje. Ver [Conceptos: chopper](02-conceptos.md#driver-chopper-y-límite-de-corriente).

## Sobre el display

Debe ser de **cátodo común**. Si el tuyo es de **ánodo común**, también sirve: cambia `DISPLAY_ANODO_COMUN` a `true` en `firmware/src/main.cpp`.

¿Cómo saber cuál tienes? El modelo suele estar impreso en el costado: en la serie 5641/3461, la terminación **AS** indica cátodo común y **BS** ánodo común.
