# Pruebas y funcionalidades futuras

## Plan de verificación y simulaciones (`sim/`)

Antes de descargar el diseño sobre la FPGA Nexys4 DDR / A7 en el laboratorio, cada módulo se valida individualmente y de forma integrada mediante simulación comportamental en **Xilinx Vivado**:

- **`input_cond_tb.vhd`:** simulación de rebotes mecánicos en los pulsadores para verificar que la salida genera un único pulso limpio de 10 ns.
- **`fsm_control_tb.vhd`:** comprobación del reset síncrono a `S_RED` y de las transiciones cíclicas entre canales ante cada pulsación de `BTN_SEL`.
- **`color_counter_tb.vhd`:** verificación del conteo ascendente/descendente, bloqueo cuando `enable = '0'` y saturación en los extremos (`0` y `15`).
- **`pwm_gen_tb.vhd`:** medición del ancho de pulso (*duty cycle*) para distintos niveles de brillo (`0`, `7`, `15`).
- **`display_7seg_tb.vhd`:** comprobación del barrido de ánodos (`AN`) y decodificación de caracteres en `SEG`.
- **`TOP_tb.vhd`:** simulación global del sistema completo integrando todos los módulos.

## Próximos pasos

- Completar los bancos de pruebas individuales (`*_tb.vhd`) y guardar las configuraciones de ondas (`*.wcfg`).
- Integrar todos los bloques en `TOP.vhd` y ejecutar `TOP_tb.vhd` en Vivado.
- Reservar turno en el laboratorio para descargar el fichero `.bit` en la placa **Nexys4 DDR / A7**, validar físicamente los pines del `.xdc` y comprobar el comportamiento visual de `LED16`, `LED17` y los displays.

## Funcionalidades futuras / optativas

- **Aceleración por pulsación larga:** incorporar un temporizador secundario en `input_cond.vhd` para que, al mantener pulsado `BTN_UP` o `BTN_DOWN` más de 1 segundo, el brillo aumente o disminuya de forma continua y rápida.
- **Corrección Gamma mediante LUT:** añadir una tabla de búsqueda (`gamma_lut.vhd`) que mapee los 16 niveles lineales de entrada a valores exponenciales de mayor resolución para compensar la percepción no lineal de luminosidad del ojo humano.