# Reglas y lógica del sistema

## Modulación por ancho de pulso (PWM) y gama de colores

- Cada canal de color (**R**, **G** y **B**) dispone de una resolución de **4 bits** (16 niveles discretos de brillo, de `0` a `15`), lo que permite generar $16^3 = 4096$ combinaciones de color diferentes.
- Tres generadores PWM independientes trabajan a una frecuencia de portadora de ~1 kHz (obtenida mediante divisor de frecuencia desde el reloj de 100 MHz) para evitar cualquier parpadeo perceptible por el ojo humano.
- El ciclo de trabajo (*duty cycle*) de cada canal es proporcional a su valor numérico: `0` corresponde al LED completamente apagado (0%) y `15` a la máxima intensidad (100%).

## Funcionamiento e interacción con el usuario

1. Al activar o desactivar `SW_RESET`, el sistema parte del estado inicial: canal **Rojo** seleccionado y los tres canales a `0` (LED apagado).
2. El usuario pulsa `BTN_SEL` para ir rotando el canal que desea modificar (`Rojo` → `Verde` → `Azul` → `Rojo`). El canal activo se indica en el display de 7 segmentos.
3. Mediante `BTN_UP` y `BTN_DOWN` ajusta la intensidad del canal seleccionado paso a paso (con saturación en `0` y `15` para evitar desbordamientos bruscos).
4. Los displays de 7 segmentos actualizan al instante el valor hexadecimal (`0`–`F`) de los tres canales, mientras `LED16` muestra el color resultante.
5. Si el usuario activa el interruptor `SW_COMP`, el segundo LED RGB (`LED17`) muestra simultáneamente el **color complementario** (inversión lógica de los ciclos de trabajo de R, G y B).