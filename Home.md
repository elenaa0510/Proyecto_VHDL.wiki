# Generador de Colores RGB — Nexys4 DDR / A7 (VHDL)

## Descripción general

Sistema digital síncrono de generación y mezcla de color RGB implementado sobre la placa **Digilent Nexys4 DDR / A7** (FPGA Artix-7) y programado en **VHDL** mediante **Xilinx Vivado** (arquitectura modular estructurada en entidades `.vhd` coordinadas mediante una máquina de estados de Moore).

El usuario puede controlar de forma independiente el ciclo de trabajo PWM (16 niveles, 4 bits por canal) de los canales **Rojo (R)**, **Verde (G)** y **Azul (B)** mediante pulsadores (con sincronización y filtrado antirrebote), generando al menos $16^3 = 4096$ colores distintos en el LED RGB principal (`LED16`), visualizando el estado en los displays de 7 segmentos y mostrando de forma opcional el color complementario en el segundo LED RGB (`LED17`).

## Estado actual del proyecto

- **Avance general:** En fase de diseño arquitectónico y desarrollo modular individual en simulación.
- **Definido y acordado:**
  - Diagrama de bloques general e interfaces (`entity` y puertos) de todos los módulos VHDL.
  - Estructura del repositorio Git (`src/`, `sim/`, `constraints/`, `docs/`) y reparto cruzado de roles (Arquitectura, Programación y QA).
  - Tabla de estados y transiciones de la máquina de estados de Moore (`S_RED`, `S_GREEN`, `S_BLUE`).
- **En curso:**
  - Programación en VHDL de los componentes individuales (`input_cond`, `fsm_control`, `color_counter`, `pwm_gen`, `display_7seg`) y sus respectivos bancos de pruebas (`*_tb.vhd`).
- **Funcionalidades futuras / opcionales:**
  - Aceleración automática del incremento/decremento de brillo al mantener pulsado un botón de forma prolongada.
  - Tabla de búsqueda (LUT) de corrección gamma para adaptar el ciclo de trabajo a la respuesta no lineal del ojo humano.

## Equipo y reparto de responsabilidades

Siguiendo la normativa de la asignatura, las tres integrantes participan en los tres roles (Arquitectura, Programación de módulos VHDL y QA / *Testbenches*):

| Integrante | Rol principal | Módulos VHDL (`src/`) | Bancos de pruebas (`sim/`) |
| :--- | :--- | :--- | :--- |
| **Silvia** | Arquitecta del Sistema e Integradora | `TOP.vhd` (estructural), `display_7seg.vhd` y fichero de restricciones (`.xdc`). | `TOP_tb.vhd` y `display_7seg_tb.vhd`. |
| **Elena** | Programadora de Control y Entradas | `input_cond.vhd` (sincronizador y antirrebote) y `fsm_control.vhd` (FSM de Moore). | `color_counter_tb.vhd` y `pwm_gen_tb.vhd`. |
| **Sofía** | Responsable de QA y Ruta de Datos | `color_counter.vhd` (contadores R, G, B) y `pwm_gen.vhd` (modulador PWM). | `input_cond_tb.vhd` y `fsm_control_tb.vhd`. |

## Páginas de la Wiki

- **[Hardware y pines](Hardware-y-pines)** — Placa FPGA, periféricos utilizados, señales y tabla de asignación de pines (`.xdc`).
- **[Reglas y lógica del sistema](Reglas-y-lógica-del-sistema)** — Control de canales RGB, funcionamiento del PWM, displays y color complementario.
- **[Arquitectura y maquina de estados](Arquitectura-y-maquina-de-estados)** — Organización modular en `.vhd`, estados de Moore e integración estructural en `TOP.vhd`.
- **[Pruebas y funcionalidades futuras](Pruebas-y-funcionalidades-futuras)** — Plan de simulación en Vivado, pruebas en laboratorio y mejoras opcionales.