# 2 · Conceptos clave

[← Materiales](01-materiales.md) · Siguiente: [Armado paso a paso →](03-armado-paso-a-paso.md)

Todo lo que necesitas saber para entender este proyecto, en el orden en que aparece. No hace falta memorizarlo: vuelve aquí cuando la guía o el código mencionen un concepto.

---

## Electricidad básica

### Voltaje
Es la "presión" que empuja a la corriente. Se mide en **voltios (V)**, y siempre **entre dos puntos**. Cuando decimos que un pin está "a 3.3 V", queremos decir "3.3 V más que GND".

### Corriente
Es cuánta electricidad pasa por un cable en cada segundo. Se mide en **amperes (A)** o miliamperes (mA; 1 A = 1000 mA). La necesita el componente, y la fuente la entrega según lo que el componente pida.

### Resistencia
Es cuánto se opone algo al paso de la corriente. Se mide en **ohms (Ω)**. Una bobina de motor tiene muy poca (~2–5 Ω) y una resistencia de 1 kΩ (1000 Ω) bastante más.

### Ley de Ohm
Relaciona las tres: **V = I × R**. Ejemplos de este proyecto:

- **Por qué el motor necesita un driver:** una bobina de 4 Ω con 12 V directos dejaría pasar I = 12 / 4 = **3 A**. Eso calienta y daña el motor en poco tiempo. El driver limita esa corriente.
- **Resistencia de un segmento del display:** el pin da 3.3 V y un LED rojo "consume" ~1.8 V. Con 1 kΩ: I = (3.3 − 1.8) / 1000 = **1.5 mA** por segmento, que es seguro para el pin.

### GND (tierra)
Es el punto de **0 V**: la referencia desde la que se miden todos los voltajes, y el camino de vuelta de la corriente.

### GND común
Todas las partes que se mandan señales deben **compartir el mismo GND**. En este proyecto, el − de la fuente de 12 V, el GND del driver y el GND del Nano están unidos. Sin eso, un "HIGH" del Nano no significa nada para el driver (es como si dos personas midieran alturas desde pisos distintos), y el motor no se mueve o se mueve mal.

### Circuito cerrado
La corriente necesita un camino de **ida y vuelta**: sale del + de la fuente, pasa por el componente y vuelve al −. Si se corta en cualquier punto, no circula nada.

### Cortocircuito
Unir directamente el + con el − sin nada en medio. La corriente se dispara y algo se quema (un cable, la fuente o un componente). En la protoboard pasa fácil si un cable cae en el riel equivocado.

---

## La protoboard

Es una placa para armar circuitos **sin soldar**. Por dentro tiene láminas de metal que unen grupos de agujeros:

```
  + + + + + + + + + + + +    ← riel + (todo el largo está unido)
  − − − − − − − − − − − −    ← riel −
  a ● ● ● ● ● ● ● ● ● ● ●
  b ● ● ● ● ● ● ● ● ● ● ●    cada COLUMNA de 5 (a–e) está unida
  c ● ● ● ● ● ● ● ● ● ● ●
  d ● ● ● ● ● ● ● ● ● ● ●
  e ● ● ● ● ● ● ● ● ● ● ●
    ─────── canal ───────    el canal separa la mitad de arriba de la de abajo
  f ● ● ● ● ● ● ● ● ● ● ●
  ...                        cada columna de 5 (f–j) está unida
```

- Los rieles de **arriba y abajo no están unidos entre sí**: hay que unirlos con un cable.
- En algunas protoboards largas, los rieles están **cortados a la mitad** (se nota porque la línea roja o azul se interrumpe).

---

## Arduino Nano ESP32

### Microcontrolador
Un computador diminuto en un chip que ejecuta **un solo programa**, una y otra vez, desde que recibe energía.

### Lógica de 3.3 V
Los pines del Nano ESP32 trabajan con **3.3 V = HIGH** y **0 V = LOW**. **No toleran 5 V**: un pin que recibe más de 3.3 V se puede dañar para siempre.

### Pin digital (GPIO)
Un pin que el programa puede:
- **poner** en HIGH o LOW (salida, `pinMode(pin, OUTPUT)` + `digitalWrite(pin, HIGH)`), o
- **leer** si afuera hay HIGH o LOW (entrada, `digitalRead(pin)`).

### Pin flotante
Un pin de entrada que no está conectado a nada. Capta ruido como una antena y su lectura cambia al azar. Por eso, si falta el cable del potenciómetro, el motor cambia de velocidad solo.

### setup() y loop()
- `setup()` se ejecuta **una vez** al encender o al apretar RESET. Ahí se configuran los pines.
- `loop()` se repite **para siempre**, miles de veces por segundo.

### Programa no bloqueante
`delay(1000)` congela el programa entero durante 1 segundo: mientras tanto no lee la perilla ni refresca el display. En cambio, `micros()` y `millis()` dicen cuánto tiempo pasó desde que se encendió la placa. Comparando "ahora − la última vez" se puede preguntar *"¿ya toca?"* sin detenerse:

```cpp
if (micros() - ultimoCambio >= medioPeriodo) {
  ultimoCambio = micros();
  // ... hacer la tarea
}
```

Así `main.cpp` mueve el motor, lee la perilla y refresca el display "al mismo tiempo".

---

## Motor paso a paso

### Pasos
Un motor paso a paso no gira libre: avanza a **saltitos** precisos. Un NEMA 17 típico da **200 pasos por vuelta** (1.8° cada uno).

### Bobinas
Por dentro tiene **2 bobinas** (alambre de cobre enrollado), y cada bobina tiene 2 cables, así que el motor tiene 4 cables en total. Encendiendo las bobinas en secuencia, el eje se mueve un paso. Con el multímetro en Ω, dos cables de la **misma bobina** marcan pocos ohms y dos de bobinas distintas marcan **OL** (abierto).

### Torque de retención
Con las bobinas energizadas, el motor **mantiene su posición** aunque esté quieto, y se resiste si intentas girarlo con la mano. Por eso se calienta un poco aunque no gire, y es normal.

### Perder pasos
Si el motor recibe pulsos más rápido de lo que puede seguir, o tiene poca corriente, **se salta pasos**: zumba, vibra y avanza a tirones. Se evita con la rampa de aceleración y un Vref bien ajustado.

---

## Driver A4988

### Para qué sirve
El Nano entrega muy poca corriente por pin (unos 20 mA) y el motor necesita cerca de 1 A. El driver hace de intermediario: recibe **pulsos** del Nano y entrega a las bobinas la corriente de la fuente.

### Dos alimentaciones
- **VDD**: el "cerebro" del driver, a **3.3 V** (desde el Nano).
- **VMOT**: la energía del motor, entre **8 y 35 V** (aquí 12 V).

### STEP, DIR y EN
| Pin | Tipo de señal | Qué hace |
|---|---|---|
| **STEP** | pulsos | Cada subida LOW → HIGH avanza el motor un (micro)paso |
| **DIR** | nivel fijo | HIGH = un sentido, LOW = el otro |
| **EN** | nivel fijo, *activo en bajo* | LOW = bobinas encendidas, HIGH = motor suelto |

### Activo en bajo
Algunos pines hacen su función cuando están en **LOW** en vez de HIGH. Pasa con **EN**, **RESET** y **SLEEP** del A4988. Por eso RESET y SLEEP se dejan en HIGH, para que el driver esté despierto, y EN en LOW, para que esté encendido.

### Micropasos
El A4988 puede dividir cada paso en partes más chicas para que el giro sea más suave. Se elige con los pines MS1, MS2 y MS3:

| MS1 | MS2 | MS3 | Modo | Pulsos por vuelta |
|---|---|---|---|---|
| — | — | — | paso completo | 200 |
| **3.3 V** | — | — | **1/2 paso (este proyecto)** | **400** |
| 3.3 V | 3.3 V | — | 1/8 paso | 1600 |
| 3.3 V | 3.3 V | 3.3 V | 1/16 paso | 3200 |

(— = sin conectar.) El firmware **debe saber** qué modo cableaste: `const int MICROPASOS = 2;`. Si no coinciden, la velocidad real no es la que muestra el display.

### Driver chopper y límite de corriente
El A4988 no le pasa los 12 V directo al motor: **prende y apaga** la corriente miles de veces por segundo para que nunca supere un límite. Por eso un motor que dice "4.25 V" funciona bien con una fuente de 12 V. Y por eso la fuente marca menos corriente (~0.2 A) que la que circula por las bobinas: el driver funciona como un convertidor.

### Vref y trimpot
El límite de corriente se ajusta girando el **trimpot**, el tornillito del potenciómetro miniatura que tiene el A4988. El voltaje que se mide entre ese tornillito y GND se llama **Vref**:

| Placa | Resistencias de sensado | Corriente máxima |
|---|---|---|
| Genérica (roja) | R100 (0.1 Ω) | I ≈ Vref / 0.8 |
| Pololu | R068 (0.068 Ω) | I ≈ Vref / 0.544 |

Las resistencias de sensado son dos rectangulitos negros junto al chip, con un código que **empieza con R** (R100, R068, R050). Un código como "104" es otra resistencia (100 kΩ), no la de sensado. El procedimiento completo está en [Ajustes](05-ajustes-y-mediciones.md#3-ajustar-el-vref).

### Condensador de VMOT
El motor genera picos de voltaje al cambiar la corriente de sus bobinas. Un condensador de **100 µF** entre VMOT y GND, junto al driver, los absorbe. Es electrolítico, así que tiene polaridad: la pata marcada con **−** va a GND.

---

## Potenciómetro y ADC

### Potenciómetro y divisor de tensión
Es una resistencia con una pata del medio (el **cursor**) que se desliza al girar la perilla. Con 3.3 V en un extremo y GND en el otro, el cursor entrega un voltaje intermedio: 0 V en un extremo, 1.65 V al centro y 3.3 V en el otro.

### ADC (conversor analógico-digital)
`analogRead(A0)` mide un voltaje y lo convierte en un número. Con **12 bits** de resolución, el número va de **0** (0 V) a **4095** (3.3 V), porque 2¹² − 1 = 4095.

### Regla de tres (mapeo)
Para pasar de lectura a RPM:

```cpp
float fraccion = lectura / 4095.0;                   // 0.0 a 1.0
float rpm = -60.0 + fraccion * (60.0 - (-60.0));     // -60 a +60
```

### Ruido, histéresis y zona muerta
- **Ruido:** aunque nadie toque la perilla, la lectura "baila" unas unidades.
- **Histéresis:** el firmware ignora cambios menores a 40 unidades, para no reaccionar al ruido.
- **Zona muerta:** cerca del centro, cualquier velocidad menor a 1 RPM se trata como 0. Así es fácil detener el motor.

---

## Display de 7 segmentos

### Segmentos
Cada dígito son 7 LEDs con forma de rayita (**a** a **g**) más un punto (**dp**):

```
   aaa
  f   b
   ggg
  e   c
   ddd  dp
```

### LED
Un diodo que emite luz. Deja pasar corriente **en un solo sentido** y se quema si pasa demasiada: siempre va con una resistencia en serie.

### Cátodo común
En cada dígito, los 8 LEDs comparten su pata negativa: el **común**. Un segmento se enciende si su pin está en **HIGH** y el común de su dígito está en **LOW**.

### Multiplexado
Los 4 dígitos comparten los mismos 8 cables de segmentos. El truco es encender **un dígito a la vez**, 2 ms cada uno: el ojo no alcanza a ver el cambio (**persistencia de la visión**) y parece que los 4 están encendidos juntos. Así se usan 12 pines en vez de 32.

---

## Comunicación serie

El Nano y el computador se mandan texto por el cable USB, letra por letra. Ambos deben usar la misma velocidad: **115200 baudios**. Con el Monitor Serie puedes leer lo que imprime el programa (`Serial.println(...)`) y mandarle comandos: escribe `30` + Enter para ir a 30 RPM.

---

## Rampa de aceleración

Un motor paso a paso no puede saltar de 0 a 60 RPM de golpe, porque pierde pasos. Además, los tubos se agitarían bruscamente. El firmware cambia la velocidad **de a poco**: 20 RPM por segundo, así que pasar de 0 a 60 toma 3 segundos. Para invertir el sentido, la velocidad baja hasta 0 y recién entonces sube hacia el otro lado.
