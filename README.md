# 4-Way Traffic Light Control System with Emergency Priority

## Project Overview
This project implements a 4-way traffic light control system using the PIC16F877A microcontroller and Embedded C programming.

The system controls traffic signals for four different roads using Red, Yellow, and Green LEDs. It also includes an emergency button priority feature that allows a selected road to receive priority.

## Hardware Components
- PIC16F877A Microcontroller
- Red LEDs
- Yellow LEDs
- Green LEDs
- Push Buttons (4)
- Resistors
- 20 MHz Crystal Oscillator
- Power Supply

## Software Requirements
- MPLAB IDE
- HI-TECH PIC C Compiler
- Proteus Design Suite

## Microcontroller Details
- Controller: PIC16F877A
- Programming Language: Embedded C
- Crystal Frequency: 20 MHz
- Timer: Timer1
- Timer Prescaler: 1:8
- Timer Interrupt Interval: 50 ms

## Main Features

### 1. Four-Way Traffic Control
The system controls four traffic directions using Red, Yellow, and Green signals.

### 2. Timer1 Interrupt
Timer1 is configured with an internal clock and 1:8 prescaler to generate a 50 ms interrupt interval.

- Green signal duration: 5 seconds
- Yellow signal duration: 2 seconds

### 3. Emergency Priority System
Four push buttons are connected to PORTB pins RB4, RB5, RB6, and RB7.

When an emergency button is pressed:
1. The currently active road changes to Yellow.
2. After the yellow signal duration, the requested road gets Green.
3. The emergency road remains Green until the button is released.
4. The system returns to the previously active road.

### 4. Interrupt Handling
- Timer1 interrupt is used for time counting.
- PORTB change interrupt detects emergency button requests.

## Pin Configuration

| PIC16F877A Pin | Function |
|---|---|
| RC0–RC2 | Way 1 Red, Yellow, Green |
| RC3–RC5 | Way 2 Red, Yellow, Green |
| RC6, RC7, RB0 | Way 3 Red, Yellow, Green |
| RB1, RB2, RB3 | Way 4 Red, Yellow, Green |
| RB4–RB7 | Emergency Push Buttons |

## Working Principle
The system starts with Way 1 Green. The traffic signal automatically changes between four roads using Timer1 timing.

When an emergency request is detected, the system temporarily gives priority to the requested road and then restores the previously active road.

## Applications
- Smart Traffic Signal Systems
- Emergency Vehicle Priority Systems
- Intelligent Transportation Systems
- Embedded Systems Learning Projects

## Author
Avinash V-14

## Project Category
Embedded Systems | Microcontroller | Embedded C
