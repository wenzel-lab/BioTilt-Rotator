# BioTilt Rotator — Guía para replicarlo

> 🇬🇧 **English version:** [english/README.md](english/README.md)

Un **rotador de tubos de laboratorio** hecho con un Arduino Nano ESP32, un motor paso a paso NEMA 17 y un driver A4988. Gira entre −60 y +60 RPM, acelera y frena suave, y muestra la velocidad en un display de 4 dígitos.

Este repositorio está pensado para **personas que recién empiezan en electrónica**. El código está comentado línea por línea, y la guía explica cada concepto a medida que lo necesitas.

> 💡 **¿Primera vez?** Antes de comprar o soldar nada, arma el circuito en el simulador del repositorio **BioTiltRotator_Simulation**. Te lleva cable por cable, explica cada concepto y no hay riesgo de quemar nada.

---

## Introducción

El hardware de código abierto se define como un objeto físico cuyo diseño se publica abiertamente para que cualquiera pueda estudiarlo, modificarlo, distribuirlo, fabricarlo y venderlo, lo cual requiere al menos documentación, archivos de diseño modificables y una licencia adecuada (Wenzel, 2023). Sus componentes suelen costar entre el 1 % y el 10 % del valor de un equipo comercial privado equivalente (Wenzel, 2023). En laboratorios con recursos limitados, la adquisición de equipamiento comercial resulta más lenta y onerosa debido a los gastos y tiempos de importación, con valores de mercado que alcanzan USD 419,99 para rotadores básicos de tubos y entre USD 589 y USD 3.352 para agitadores orbitales de mesón. Asimismo, su mantenimiento se vuelve frecuentemente insostenible por el valor de los repuestos, la falta de conocimiento técnico local y el costo de trasladar al personal de servicio del fabricante, dejando instrumentos fuera de operación.

En microbiología y cultivo celular, mantener los cultivos en suspensión mediante agitación constante y suave evita la sedimentación, la agregación celular, la adhesión a las paredes del recipiente, los gradientes de pH y temperatura y el desbalance de nutrientes. Mencionando sus ventajas, en líneas celulares adaptadas a suspensión, la agitación continua puede reducir a la mitad el tiempo de duplicación respecto del cultivo adherente inhibido por contacto, pasando de 24 a 12 horas, al homogeneizar la distribución de oxígeno en el medio y evitar zonas muertas (Baillargeon et al., 2022). No obstante, la transferencia de oxígeno y el crecimiento celular dependen estrechamente de la geometría del recipiente, el volumen de llenado y la velocidad de agitación (Muller et al., 2005), exigiendo evitar tanto la sedimentación por agitación insuficiente como el daño por cizallamiento en células animales sensibles que carecen de pared celular. Consideremos que en cultivos de células de mamífero en suspensión (HEK-293E y CHO-DG44) en botellas cuadradas de 1 L llenadas al 30–40 % sobre un agitador orbital de 2,5 cm de diámetro de órbita, el crecimiento y la viabilidad óptimos se alcanzan a 130 rpm; por debajo de 100 rpm las células sedimentan en el fondo, mientras que velocidades superiores a 130 rpm provocan formación indeseada de espuma y una caída en la viabilidad celular (Muller et al., 2005). De manera análoga, en cultivos a menor escala en tubos cónicos de centrífuga de 50 mL con 5 mL de suspensión celular, la agitación continua permite sostener la oxigenación y el equilibrio del sistema tampón bicarbonato mediante el intercambio de CO₂ con el espacio de cabeza del recipiente, alcanzando densidades y viabilidades comparables a las de biorreactores instrumentados (De Jesus et al., 2004). En el caso de cultivos bacterianos en tubos, protocolos microbiológicos estándar, como el mantenimiento de *Pseudomonas aeruginosa* en 3 mL de medio en tubos de 18 mm a 37 °C durante 16 a 24 horas, recurren a la incubación en tambor rotatorio o con agitación continua para sostener la homogeneidad y el intercambio gaseoso (LaBauve & Wargo, 2012).

Estos equipos operan dentro de incubadoras durante períodos que varían según el organismo cultivado y el protocolo experimental, abarcando desde ensayos bioquímicos o de viabilidad de unas pocas horas y cultivos bacterianos estándar de 16 a 24 horas hasta cultivos celulares en suspensión de 3 a 4 días por pasaje, o cultivos fúngicos y de microorganismos de crecimiento lento que se extienden durante varias semanas, además de acumular ciclos continuos de funcionamiento 24/7 a lo largo de meses o años en laboratorios compartidos. Asimismo, las condiciones ambientales cambian según el ensayo, desde cámaras refrigeradas e incubadoras microbiológicas secas o calefaccionadas de aire ambiente hasta cámaras multigas o anaerobias con desplazamiento de oxígeno por nitrógeno e incubadoras humidificadas de CO₂. Esto se traduce en tener precauciones dependiendo el dispositivo; a modo de ejemplo, el funcionamiento prolongado dentro de incubadoras de cultivo celular a 37 °C, 8 % de CO₂ y 80 % de humedad relativa somete a los dispositivos abiertos a fallas mecánicas y electrónicas recurrentes (Baillargeon et al., 2022; Hollingham et al., 2024). En la literatura se documenta la fractura de acopladores de motor impresos en 3D a lo largo de las interfaces entre capas, el aflojamiento de tornillería por vibración, la degradación de adhesivos y el deterioro de microcontroladores expuestos a calor y condensación (Baillargeon et al., 2022; Hollingham et al., 2024). Estas fallas exigen aumentar el espesor estructural, orientar la impresión a 45 grados respecto de la carga de tracción (dado que sustituir PLA por PETG por sí solo no evita la fractura), emplear insertos roscados térmicos y aislar la electrónica (Baillargeon et al., 2022; Hollingham et al., 2024). En consecuencia, diseñar un rotador de tubos de código abierto apto para operar en estas cámaras exige, dentro de otras cosas; proteger la electrónica frente a la humedad y la condensación, evitar uniones mecánicas frágiles sometidas a vibración continua y prescindir de cables externos de alimentación que comprometan el sello térmico o atmosférico de la incubadora.

Dentro del ecosistema de agitación abierta para incubadoras, el formato de matraces cuenta con antecedentes como la versión modificada del agitador orbital DIYbio desarrollada por Baillargeon et al. (2022), basada en un motor paso a paso NEMA 17 de 12 V, un controlador DRV8825, un microcontrolador Pro Micro de 5 V, una placa de circuito impreso personalizada y un potenciómetro, con un costo de ensamblaje de USD 80,58 y diez unidades puestas en operación. Otro antecedente es el sistema OpenHW3, publicado bajo licencia CC0 1.0 con certificación OSHWA, que incorpora pantalla LCD de control térmico y regulación seca entre 25 °C y 75 °C por USD 169, aunque su motor orbital opera directamente desde una fuente de 9 V sin lectura ni control digital de velocidad (Hollingham et al., 2024). Para el formato de tubos, el referente abierto es el rotador mezclador impreso en 3D diseñado por Dhankani y Pearce (2017); este dispositivo emplea un motor DC de 12 V con reductora de 60 rpm y una tasa de rotación medida de 1,4 s por vuelta (aproximadamente 43 rpm), ajuste angular sin herramientas mediante *O-rings* y alimentación por batería de 9 V por USD 30,17 (menos de USD 30 sin batería), con un ahorro del 92,8 % frente al equipo comercial equivalente. Además, incluye una variante programable con microcontrolador Adafruit Pro Trinket de 5 V y controlador L298N alimentada por un adaptador externo de 12 V por USD 49,39 (Dhankani & Pearce, 2017). No obstante, persisten limitaciones técnicas relevantes en estos antecedentes. Por un lado, la agitación orbital de cultivos en tubos cónicos —como el sistema TubeSpin en tubos estándar de 50 mL con 5 mL de medio— emplea gradillas verticales a velocidades elevadas (200 rpm con 25 mm de órbita) y requiere trabajar con tubos cerrados, ligeramente desenroscados en atmósferas humidificadas o provistos de tapas con filtro para contener la evaporación (De Jesus et al., 2004); adicionalmente, diseños orbitales abiertos como el de Baillargeon et al. (2022) carecen de una pantalla que informe la velocidad en tiempo real. Por otro lado, el rotador de tubos de Dhankani y Pearce (2017) tampoco dispone de indicador visual de revoluciones por minuto, opera sin rampas controladas de aceleración y frenado que eviten el desborde por inercia al girar tubos destapados, y depende de alimentación cableada de 12 V en su variante programable.

Para abordar esta brecha técnica, en este trabajo se presenta el **BioTilt Rotator**, un rotador de tubos portátil de código abierto diseñado para proporcionar una agitación suave y de bajo estrés hidrodinámico, permitiendo operar de forma continua con tubos abiertos (sin tapa) dentro de incubadoras para favorecer el intercambio gaseoso directo entre el medio de cultivo y la atmósfera controlada de la cámara. A diferencia de la agitación orbital vigorosa o de los rotadores de ángulo fijo y arranque brusco, su rotación continua a baja velocidad renueva la película líquida sobre la pared del tubo sin generar oleaje brusco ni espuma, mientras que su eje inclinable, regulado mediante bisagra y perilla de fijación, y sus rampas controladas de aceleración y frenado de 20 rpm por segundo amortiguan las transiciones de inercia y permiten ajustar la inclinación al volumen de líquido para trabajar tanto con tubos cerrados como destapados sin provocar derrames. De este modo, facilita la transferencia de oxígeno, el equilibrio con CO₂ para amortiguar el pH o el intercambio en atmósferas modificadas empleando tubos cónicos estándar, sin requerir tapas permeables especializadas. En estrecha coherencia con esta función, su alimentación mediante una batería recargable de litio 3S (celdas 18650 con BMS y carga USB-C de 5 V) elimina el paso de cables por la puerta de la incubadora, preservando el sello térmico y atmosférico de la cámara y facilitando su traslado entre equipos. Si bien su autonomía de 8 a 12 horas restringe la operación inalámbrica continua a ensayos breves o jornadas diurnas y exige recarga intermedia en cultivos de 16 a 24 horas o incubaciones de varios días, cubre de manera autónoma los requerimientos de agitación en protocolos de corta duración. Asimismo, el sistema de control, basado en un microcontrolador Arduino Nano ESP32, un controlador A4988 y un motor paso a paso NEMA 17, entrega rotación bidireccional ajustable hasta 60 rpm e informa la velocidad en tiempo real mediante un display de cuatro dígitos con resolución de 0,1 rpm, asegurando la repetibilidad de las condiciones de agitación. Finalmente, tres discos impresos en 3D brindan triple apoyo a 22 tubos cónicos de 15 mL en un formato compacto perfectible de 194 por 190 por 74 mm, incorporando recubrimiento aislante interno contra la humedad y la condensación con un costo total de componentes cercano a CLP 80.000 (aproximadamente USD 85).

### Referencias

- Baillargeon, P., Fernandez-Vega, V., Ortiz, L., Shumate, J., Marques, N., Deng, L., Spicer, T. P., & Scampavia, L. (2022). Rapid deployment of inexpensive open-source orbital shakers in support of high-throughput screening. *SLAS Technology, 27*(3), 180–186. https://doi.org/10.1016/j.slast.2022.01.003
- De Jesus, M. J., Girard, P., Bourgeois, M., Baumgartner, G., Jacko, B., Amstutz, H., & Wurm, F. M. (2004). TubeSpin satellites: A fast track approach for process development with animal cells using shaking technology. *Biochemical Engineering Journal, 17*(3), 217–223. https://doi.org/10.1016/S1369-703X(03)00180-3
- Dhankani, K. C., & Pearce, J. M. (2017). Open source laboratory sample rotator mixer and shaker. *HardwareX, 1*, 1–12. https://doi.org/10.1016/j.ohx.2016.07.001
- Hollingham, M., Xiang, Y., Reed, T., & Gevaudan, J. P. (2024). OpenHW3 – An open-source, low-cost temperature-controlled orbital shaker. *HardwareX, 19*, e00570. https://doi.org/10.1016/j.ohx.2024.e00570
- LaBauve, A. E., & Wargo, M. J. (2012). Growth and laboratory maintenance of *Pseudomonas aeruginosa*. *Current Protocols in Microbiology, 25*(1), 6E.1.1–6E.1.8. https://doi.org/10.1002/9780471729259.mc06e01s25
- Muller, N., Girard, P., Hacker, D. L., Jordan, M., & Wurm, F. M. (2005). Orbital shaker technology for the cultivation of mammalian cells in suspension. *Biotechnology and Bioengineering, 89*(4), 400–406. https://doi.org/10.1002/bit.20358
- Wenzel, T. (2023). Open hardware: From DIY trend to global transformation in access to laboratory equipment. *PLOS Biology, 21*(1), e3001931. https://doi.org/10.1371/journal.pbio.3001931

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
├── docs/                    ← la guía, en orden (01 a 07)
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
