# 6 · Problemas frecuentes

[← Ajustes y mediciones](05-ajustes-y-mediciones.md) · [Volver al inicio](../README.md) · Siguiente: [Batería portátil →](07-bateria-portatil.md)

Todos estos problemas aparecieron durante el armado del prototipo real.

---

### El motor zumba y vibra
Está **perdiendo pasos**.

1. **Mal contacto en un cable del motor** (es lo más común). Con la fuente apagada, mide en Ω directamente en los pines del A4988: **1A–1B** y **2A–2B** deben dar los ohms de la bobina (≈ 4–5 Ω). Si alguno da OL, reacomoda ese cable en la protoboard.
2. **Bobinas cruzadas:** los dos cables de una bobina deben ir al mismo par (1A/1B o 2A/2B). Si se reparten entre pares, el motor solo vibra.
3. **Poca corriente:** sube el Vref de a poco (ej. de 0.45 V a 0.50 V).
4. **Demasiado rápido:** prueba a 20 RPM. Si ahí gira bien, baja `RPM_MAXIMO` o sube el Vref.

### El motor no se mueve ni hace ruido
- ¿La fuente está encendida y el interruptor en **I**? Mide 12 V entre VMOT y GND.
- ¿**RST y SLP** están puenteados y a 3.3 V?
- ¿**VDD** a 3.3 V y **GND común** entre el Nano, el driver y la fuente?
- ¿**EN** está conectado a D4? Si está a 3.3 V, el driver queda apagado.
- ¿Está cargado el programa correcto? Abre el Monitor Serie y mira los mensajes.

### El display dice 60 pero el motor va mucho más lento (o más rápido)
Los pines **MS1/MS2/MS3** no coinciden con `MICROPASOS` en el código. Cuenta las vueltas en 10 s y compara con la tabla de [Ajustes: velocidad real](05-ajustes-y-mediciones.md#4-verificar-la-velocidad-real). Revisa que **solo MS1** vaya a 3.3 V.

### El motor frena y acelera solo, de forma regular
Si frena y acelera **siempre en los mismos puntos de la vuelta**, es una función del programa, no una falla (por ejemplo, la versión con "puntos lentos" del prototipo original). Este firmware gira de forma continua.

Si en cambio **frena de forma irregular**, mira "El motor zumba y vibra".

### El motor cambia de velocidad solo
El pin **A0 está flotando**: falta el cable del cursor del potenciómetro, o hace mal contacto.

### La perilla funciona al revés
Intercambia los cables de las patas de los **extremos** del potenciómetro (3.3 V ↔ GND).

### El display no muestra el signo menos (solo 3 guiones en vez de 4)
El **dígito 1** no se enciende. Revisa el cable del común **DIG1** (pin 12 del display) → **D13**. Fue exactamente el error del prototipo real.

### Un dígito completo no enciende
Revisa su común: DIG1 → D13, DIG2 → A1, DIG3 → A2, DIG4 → A3. El programa del **paso 3** enciende un `8.` en cada dígito al arrancar, y sirve para encontrar cuál falla.

### Un segmento no enciende en ningún dígito (o los números se ven raros)
Revisa ese segmento y su resistencia. Si los números se ven "cambiados" (un 2 que parece un 5), hay dos segmentos intercambiados. Compara con la tabla de pines de [Armado: etapa 7](03-armado-paso-a-paso.md#etapa-7--display).

### El display se ve muy tenue
Usa resistencias de **470 Ω** en vez de 1 kΩ. No bajes de 330 Ω si los comunes van directo a los pines del Nano.

### El driver o el motor se calientan mucho
Baja el Vref. Un motor tibio o calientito (hasta ~50–60 °C, aguantable al tacto) es normal. Ponle un disipador al chip del A4988 si no tiene.

### El multímetro no lee
Ver [Ajustes: usar el multímetro](05-ajustes-y-mediciones.md#el-multímetro-no-marca-nada).

### Problemas con la batería, el BMS o el cargador
Ver [Batería portátil: problemas frecuentes](07-bateria-portatil.md#problemas-frecuentes-con-la-batería).

### El motor gira una vuelta hacia un lado y luego hacia el otro, sin parar
Está cargado el programa del **paso 1**, que hace justamente eso. Carga el programa completo: `pio run -e principal -t upload`.

### No puedo cargar el programa
Ver [Cargar el programa: problemas al cargar](04-cargar-el-programa.md#problemas-al-cargar).
