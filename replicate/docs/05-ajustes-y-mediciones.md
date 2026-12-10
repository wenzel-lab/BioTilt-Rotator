# 5 · Ajustes y mediciones

[← Cargar el programa](04-cargar-el-programa.md) · Siguiente: [Problemas frecuentes →](06-problemas-frecuentes.md)

## 1. Usar el multímetro

| Quiero medir… | Perilla en | Puntas | Notas |
|---|---|---|---|
| **Voltaje** de la fuente o de un pin | **V⎓** (V con línea recta), rango 20 V | negra en **COM**, roja en **VΩmA** | Si las inviertes, la lectura sale negativa (no pasa nada) |
| **Resistencia** (ej. bobinas) | **Ω**, rango 200 | igual | **Solo en circuitos sin energía** |
| **Continuidad** (¿están unidos?) | **·)))** (símbolo de sonido) | igual | Pita si hay conexión. A veces comparte posición con el diodo ▶\|: usa el botón SELECT o FUNC |

- En **Ω** y **continuidad**, el orden de las puntas **no importa**.
- **Nunca midas ohms en algo energizado**, como una fuente encendida.

### ¿El multímetro no marca nada?
1. Revisa que la roja esté en **VΩmA** y no en "10A".
2. Junta las dos puntas en modo Ω: debe marcar **~0**. Si no, cambia la pila o revisa el fusible.
3. Toca el **metal**, no la parte aislada del cable. Los cables de motor son delgados y es fácil tocar solo el plástico.
4. Para medir voltaje continuo, usa **V⎓**, no **V~** (alterna).

---

## 2. Identificar las bobinas del motor

Con el motor **desconectado** y el multímetro en **Ω (200)**, toca dos cables a la vez:

| Resultado | Cuántas veces de 6 | Significa |
|---|---|---|
| **≈ 1–5 Ω** (o pita) | 2 | misma bobina ✅ |
| **OL / "1"** | 4 | bobinas distintas |

- Las dos bobinas deben marcar **casi lo mismo** (ej. 4.8 Ω y 4.8 Ω).
- Si marca un poco más que lo que dice la etiqueta (ej. 4.8 Ω vs. 4.25 Ω), es normal, porque las puntas suman su propia resistencia. Junta las puntas, mira cuánto marcan y réstalo.
- **Colores típicos** (no siempre): negro + verde = una bobina, rojo + azul = la otra.

**Verificación extra:** con todo conectado y la fuente apagada, mide directamente en los pines **1A–1B** y **2A–2B** del A4988. Si da OL, hay un cable del motor con mal contacto en la protoboard.

---

## 3. Ajustar el Vref

El Vref fija la **corriente máxima** que el A4988 le da al motor.

### 3.1 Calcular el Vref objetivo
1. Lee la **corriente nominal** del motor en su etiqueta (ej. `1.0A`).
2. Apunta al **70 %** para que no se caliente: 1.0 A × 0.7 = **0.7 A**.
3. Mira las **resistencias de sensado**: dos rectangulitos negros junto al chip, con un código que empieza con **R**.

| Código | Fórmula | Ejemplo para 0.7 A |
|---|---|---|
| R100 / R10 | Vref = I × 0.8 | 0.56 V |
| R068 | Vref = I × 0.544 | 0.38 V |
| R050 | Vref = I × 0.4 | 0.28 V |

> **¿No encuentras el código?** Un "104" o "103" **no** es la resistencia de sensado (son 100 kΩ y 10 kΩ). Si no la encuentras, usa la fórmula de Pololu (la más conservadora) o parte con **0.45 V** para un motor de 1 A, y guíate por la temperatura.

### 3.2 Medir y ajustar
1. Motor **desconectado**, USB conectado y fuente de 12 V **encendida**.
2. Multímetro en **V⎓ (20 V)**.
3. Punta **negra** en cualquier **GND**.
4. Punta **roja** tocando el **metal del tornillito** del trimpot, el potenciómetro miniatura del A4988.
5. Gira el tornillito **muy despacio** con un destornillador pequeño hasta llegar al valor objetivo.
6. Apaga la fuente y conecta el motor.

**Tip:** sujeta la punta roja al destornillador con un caimán y así mides mientras giras.

### 3.3 Comprobar con la temperatura
Después de 5 minutos girando:
- **Chip y motor tibios** → bien ✅
- **Quema al tacto** → baja el Vref un poco.
- **El motor pierde fuerza o pasos** → sube el Vref de a poco, sin pasar el 100 % de la corriente nominal.

### Valores usados en el prototipo
| Motor | Vref | Resultado |
|---|---|---|
| NEMA 17, 1 A, 4.25 V, 17 N·cm | 0.45 V | gira bien, tibio |
| NEMA 17 más grande | 0.74 V | chip sin calentar, 0.21 A en la fuente |

---

## 4. Verificar la velocidad real

El display muestra la velocidad que **calcula el programa**. Para saber si el eje gira realmente así:

1. Pega un trozo de cinta en el eje.
2. Lleva la perilla a **60 RPM**.
3. Cuenta las vueltas durante **10 segundos**.

| Vueltas en 10 s | Qué pasa |
|---|---|
| **10** | correcto ✅ |
| **~20** | el driver está en paso completo: MS1 no llega a 3.3 V |
| **~2.5** | MS1 y MS2 a 3.3 V (1/8 de paso) |
| **~1.25** | MS1, MS2 y MS3 a 3.3 V (1/16 de paso) |
| Irregular, con zumbido | pierde pasos: ver [Problemas frecuentes](06-problemas-frecuentes.md#el-motor-zumba-y-vibra) |

---

## 5. Identificar las patas de un interruptor

1. Multímetro en **continuidad (·)))**.
2. Con el interruptor en **O**, prueba cada par de patas. Repite con el interruptor en **I**.

| Resultado | Significa |
|---|---|
| Pita **solo en I** | esas dos patas son el interruptor ✅ |
| Pita **siempre** | están unidas por dentro: son el mismo punto |
| No pita nunca | probablemente es la pata de la lucecita interna (si tiene) |

Un interruptor de enchufe (por ejemplo, `10(4)A 250V~`) sirve sin problema para 12 V y 0.2 A. Si tiene lucecita de neón, no se va a encender con 12 V, pero el interruptor funciona igual.

---

## 6. Medir la batería y la placa de potencia

Multímetro en **V⎓ (20 V)**, con la punta negra en el **−** de la celda 1 (poste **B−**):

| Punto | Debe marcar |
|---|---|
| Poste **B1** | ~3,7 V (máx. 4,2 V) |
| Poste **B2** | ~7,4 V (máx. 8,4 V) |
| Poste **B+** | ~11,1 V (máx. 12,6 V) |
| Cada celda por separado (B−→B1, B1→B2, B2→B+) | lo mismo en las tres (diferencia < 0,1 V) |
| Salida del cargador (BAT–GND, sin batería y con USB-C) | ~12,6 V |
| **P+ → P−** | voltaje del pack (0 V = BMS dormido o cortado) |
| **VIN del Nano → GND** (interruptor en I) | voltaje del pack |

Detalle en [Batería portátil](07-bateria-portatil.md).
