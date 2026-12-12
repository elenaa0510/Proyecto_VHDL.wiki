# Hardware y pines

## FPGA y entorno de desarrollo

- **Placa:** Digilent Nexys4 DDR / Nexys A7-100T (FPGA Artix-7, reloj maestro de 100 MHz).
- **Entorno de programación y simulación:** Xilinx Vivado (en VHDL, con arquitectura modular síncrona y bancos de pruebas `*_tb.vhd`).

## Periféricos del sistema

- **3 pulsadores de control:**
  - `BTN_SEL` (`BTNC`): permite alternar el canal activo seleccionado (`Rojo` → `Verde` → `Azul`).
  - `BTN_UP` (`BTNU`): incrementa el nivel de brillo del canal activo (+1, hasta un máximo de 15).
  - `BTN_DOWN` (`BTND`): decrementa el nivel de brillo del canal activo (-1, hasta un mínimo de 0).
- **2 interruptores (switches):**
  - `SW_RESET` (`SW0`): reset maestro síncrono del sistema (reinicia R=0, G=0, B=0 y vuelve al canal Rojo).
  - `SW_COMP` (`SW1`): activa o desactiva la visualización del color complementario en el segundo LED RGB.
- **LED RGB principal (`LED16`):** compuesto por los canales `LED16_R`, `LED16_G` y `LED16_B`, muestra el color mezclado resultante.
- **LED RGB secundario (`LED17`):** compuesto por `LED17_R`, `LED17_G` y `LED17_B`, muestra el color complementario cuando `SW_COMP = '1'`.
- **Displays de 7 segmentos (`AN` y `SEG`):** muestran en tiempo real qué canal está seleccionado (`r`, `G`, `b`) y el valor hexadecimal (`0`–`F`) de cada canal R, G y B.

## Asignación de pines (`.xdc`)

Mapeo de puertos de la entidad `TOP.vhd` sobre la placa **Nexys4 DDR / A7** (pendiente de validación final en el laboratorio):

REVISAR CUANDO ESTE COMPLETADO !!!

| Señal en `TOP.vhd` | Dirección | Pin FPGA | Periférico físico | 
| :--- | :---: | :---: | :--- |
| `CLK` | `in` | `E3` | Reloj interno 100 MHz |
| `SW_RESET` | `in` | `J15` | Switch `SW0` |
| `SW_COMP` | `in` | `L16` | Switch `SW1` |
| `BTN_SEL` | `in` | `N17` | Pulsador centro (`BTNC`) |
| `BTN_UP` | `in` | `M18` | Pulsador arriba (`BTNU`) |
| `BTN_DOWN` | `in` | `P18` | Pulsador abajo (`BTND`) |
| `LED16_R` / `G` / `B` | `out` | `N15` / `M16` / `R12` | LED RGB 16 (Principal) |
| `LED17_R` / `G` / `B` | `out` | `N16` / `R11` / `G14` | LED RGB 17 (Complementario) |
| `SEG(6 downto 0)` | `out` | `L18, T11, P15, K13, K16, R10, T10` | Cátodos displays (`CG`..`CA`) |
| `AN(7 downto 0)` | `out` | `U13, K2, T14, P14, J14, T9, J18, J17` | Ánodos displays (`AN7`..`AN0`) |