# Arquitectura y máquina de estados

El proyecto está implementado en **VHDL** dentro de **Xilinx Vivado**, dividido en entidades síncronas independientes gobernadas por el reloj de 100 MHz e interconectadas de forma estructural en `TOP.vhd`.

## Módulos del proyecto (`src/`)

- **`TOP.vhd`:** entidad principal de nivel superior (VHDL estructural). Instancia y conecta todos los componentes mediante señales internas (`signal`) y sentencias `port map`, e implementa la lógica de selección del color complementario para `LED17`.
- **`input_cond.vhd`:** módulo de acondicionamiento de entradas (instanciado 3 veces, uno por cada pulsador). Incorpora una cadena de sincronización de 2 biestables, un filtro antirrebote (*debouncer*) de ~20 ms y un detector de flanco de subida para generar un pulso limpio de 1 ciclo de reloj por pulsación.
- **`fsm_control.vhd`:** máquina de estados finitos de **Moore** que controla qué canal RGB está habilitado para ser modificado.
- **`RGB.vhd`:** contador síncrono reversible de 4 bits con saturación (`0` a `15`) y entrada de habilitación `enable` (instanciado 3 veces, uno por cada canal R, G y B).
- **`PWM.vhd`:** modulador PWM parametrizable con divisor de frecuencia interno (~1 kHz), contador de pulsos y comparador de ciclo de trabajo (instanciado 3 veces, uno por canal).
- **`display_7seg.vhd`:** controlador de multiplexación de ánodos a ~1 kHz y decodificador hexadecimal de 4 bits a 7 segmentos para visualizar el canal activo y los niveles R, G y B.

## Flujo de la máquina de estados (Moore)

La unidad de control `fsm_control.vhd` dispone de tres estados cuyas salidas dependen exclusivamente del estado actual:

| Estado | Canal activo | `sel_r` | `sel_g` | `sel_b` | Código display | Siguiente estado (`pulse_sel = '1'`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`S_RED`** | Rojo (R) | `'1'` | `'0'` | `'0'` | `"00"` (`r`) | `S_GREEN` |
| **`S_GREEN`** | Verde (G) | `'0'` | `'1'` | `'0'` | `"01"` (`G`) | `S_BLUE` |
| **`S_BLUE`** | Azul (B) | `'0'` | `'0'` | `'1'` | `"10"` (`b`) | `S_RED` |

- **Estado de reset (`reset = '1'`):** `S_RED`.
- Mientras `pulse_sel = '0'`, la máquina permanece en el estado actual.