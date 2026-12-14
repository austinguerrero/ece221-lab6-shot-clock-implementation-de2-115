# Shot Clock Implementation on the DE2-115
**ECE 221 Digital Logic Design · Lab 6 · Valparaiso University · Fall 2026**

> **Key result:** 13 / 13 simulation tests passed

Took the Design Project 5 shot clock from schematic to a working DE2-115 build. A 5-bit binary down counter feeding the customer's display adapter replaced the BCD logic, and splitting the design into blocks cut the top level from 100 symbols to 8. Added 24 and 20 second presets, pause, a manual set from the switches, a second display, flashing lights and a 1 s horn. All 13 simulation tests passed and the board was signed off by the instructor.

## Report
- [Full report (PDF)](Guerrero_ECE221_Lab6_Shot_Clock_Implementation_DE2-115.pdf)
- Revised December 2026; corrections are listed in the report’s Revision Notes.

## Figures

### Schematic: Final top-level schematic, version 10
![Final top-level schematic, version 10](Lab6_Shot_Clock_Top_Level.jpg)

### Schematic: Key encoder: load, set and the 30/24/20 preset
![Key encoder: load, set and the 30/24/20 preset](Lab6_Key_Encoder.jpg)

### Schematic: 5-bit down counter with borrow chain and bus-mux load
![5-bit down counter with borrow chain and bus-mux load](Lab6_Down_Counter.jpg)

### Waveform: Simulation run that exercises every control
![Simulation run that exercises every control](Lab6_Simulation_Waveform.jpg)

## Tools
Quartus Prime, DE2-115 FPGA, Hierarchical Design

---

**Austin Guerrero** · Electrical Engineering, Valparaiso University (Christ Honors College)  
Portfolio: [austinguerrero.dev](https://austinguerrero.dev) · LinkedIn: [in/guerrero-austin](https://www.linkedin.com/in/guerrero-austin)
