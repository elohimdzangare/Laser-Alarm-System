# Simple Laser Alarm System

A breadboard-based laser tripwire alarm system that triggers an audible and visual alarm when the beam is interrupted.

## How It Works

The circuit uses a voltage divider — consisting of an LDR and a 10kΩ resistor — connected to the base of a BC547 NPN transistor. When the laser beam hits the LDR, its resistance stays low, keeping the transistor OFF. When the beam is broken, the LDR's resistance increases sharply, turning the transistor ON and activating the buzzer and LED.

**States:**
- **Armed:** Laser intact → transistor OFF → buzzer silent, LED dark
- **Alarm:** Beam broken → transistor ON → buzzer sounds, LED illuminates

## Components

| Component | Quantity | Model | Purpose |
|---|---|---|---|
| Laser | 1 | — | Light source for the tripwire |
| LDR | 1 | DollaTek 5516 | Light intensity sensor |
| Buzzer | 1 | ZHIQIN Piezo Electric Buzzer | Audible alarm output |
| Red LED | 1 | AUKENIEN 5mm | Visual alarm output |
| NPN Transistor | 1 | BC547 | Switch to activate alarm outputs |
| Resistor | 1 | 10kΩ Metal Film | Voltage divider to bias transistor |
| Breadboard | 1 | ELEGOO 400 Pin | Prototyping platform |
| Power Supply | 4 | AA Batteries | Power source |
| Jumper Wires | 4 | — | Component connections |

## Circuit Diagram

<p align="center">
  <img width="600" alt="SLAS Schematic 1" src="https://github.com/user-attachments/assets/ee2a8947-112d-472c-a322-66f40a4c9630" />
  <br/>
  <em>Figure 1: Circuit Schematic</em>
</p>

<br/>

<p align="center">
  <img width="600" alt="Tinkercad Schematic" src="https://github.com/user-attachments/assets/b283f9fd-d01f-453b-b0dc-85150333f085" />
  <br/>
  <em>Figure 2: Breadboard Layout (Tinkercad)</em>
</p>

<br/>

<p align="center">
  <img width="600" alt="Physical Circuit 1" src="https://github.com/user-attachments/assets/397d088c-b3e4-4d5c-93f0-e41c2726a0e9" />
  <br/>
  <em>Figure 3: Physical Breadboard Layout</em>
</p>

- Tinkercad link: https://www.tinkercad.com/things/93H8RwSGfMq-simple-laser-alarm-system?sharecode=WUmpRAopIB4V9z8z6b7LAr5bN_f1WiA23MiEIyTUzGY


## Scope and Limitations
- Indoor, short-range use only
- Sensitive to ambient light changes
- Non-latching alarm — resets immediately when beam is restored

## Designer
Elohim Dzangare — 10.04.2026
