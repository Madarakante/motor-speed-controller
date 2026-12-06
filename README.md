# PWM Fume Extractor

> A 555 timer-based PWM motor speed controller for a solder fume extractor. I was getting headaches from inhaling fumes during long soldering sessions, so I designed a board to control fan speed with a potentiometer. The PCB is done in KiCad, the enclosure is modeled in Fusion 360, and I still need to buy the parts and build it.

`PROJ-04 · PCB · Control · 2026`

**Tags:** `PCB` · `Control` · `Embedded`

![PWM Fume Extractor](images/motor-pcb-3d-view.png)

- **Type:** Personal build
- **Input:** 12V DC
- **Control:** 555 PWM + MOSFET
- **Status:** PCB designed · Awaiting parts

## The problem

I solder a lot. Small boards, headers, through-hole components, nothing fancy. But after a few hours the fumes build up and I end up with a headache. A fume extractor is the obvious solution, but the ones I found online either run at full speed (loud, wasteful) or cost more than I want to spend. I wanted something I could build myself, with speed control so I can turn it down for small jobs and crank it up when I am doing a lot of soldering.

> // goal: a simple PWM speed controller for a 12V DC fan, built on a custom PCB.

## Circuit design

The circuit is built around a 555 timer in astable mode. All the knowledge from my 555 timer blog post applied directly here: understanding how the RC charge and discharge cycles set the frequency, how a potentiometer can adjust the duty cycle, and how the output pin can drive a load. The 555 generates a PWM signal, and a potentiometer adjusts the duty cycle to control fan speed. Two diodes steer the charge and discharge paths through separate legs of the potentiometer, giving independent control over on-time and off-time. The output drives an N-channel MOSFET (IRF540N) which switches the fan motor.

The MOSFET gate has a pull-down resistor to keep the fan off when the 555 is not running, and a gate series resistor to limit switching current. A flyback diode across the motor protects the MOSFET from voltage spikes when the motor turns off.

![KiCad schematic of the 555 PWM motor speed controller](images/motor-schematic.png)

*FIG 1: KiCad schematic. The 555 generates PWM, diodes steer the charge paths, and the MOSFET drives the motor.*

## The simulation

I ran the circuit in Proteus before laying out the PCB. The oscilloscope shows the PWM output at different potentiometer settings. At low duty cycle the fan barely spins, at high duty cycle it runs at full speed. The 555 oscillates cleanly across the full range, and the MOSFET switches sharply without ringing.

![Proteus simulation of the 555 PWM circuit with oscilloscope](images/motor-simulation.gif)

*FIG 2: Proteus simulation. The oscilloscope shows the PWM output waveform at different duty cycles.*

## PCB layout

The PCB is a simple two-layer board designed in KiCad. I kept the power traces wide for the motor current and placed the screw terminals at the edges for easy wiring. The potentiometer is mounted on the board so the speed adjustment is accessible without opening the enclosure.

I am still practicing my CAD skills so the layout is a little rough. The traces work and the DRC passes, but the routing is not as clean as it could be. That is something I will improve with more practice.

![PCB top copper layer showing component placement and traces](images/motor-pcb-top-copper.png)

*FIG 3: Top copper layer with component placement*

![PCB bottom copper layer showing trace routing](images/motor-pcb-bottom-copper.png)

*FIG 4: Bottom copper layer with power traces*

## The enclosure

I modeled a simple enclosure in Fusion 360 to hold the fan, the PCB, and direct the fumes through a filter. The design is rough, I am still learning Fusion 360 and this is one of my first real models. The geometry works but the surfaces and fillets are not pretty. It will get the job done though, and I will refine it as I get better at CAD.

> // CAD status: functional but rough. Learning in progress.

![Fusion 360 model of the fume extractor enclosure](images/Fusion360_6j93ckauwH.png)

*FIG 5: Fusion 360 model of the fume extractor enclosure. Functional geometry, still rough around the edges.*

## What is next

The PCB is designed and the simulation works. The next step is ordering the parts and the PCB, then soldering everything together. Once the board is built and tested, I will refine the Fusion 360 enclosure and 3D print it. The end goal is a compact unit that sits next to my soldering station and quietly pulls fumes away from my face.

## Specifications

**Circuit**
- **Timer IC:** ICM7555xB
- **Mode:** Astable (PWM)
- **Control:** 10k potentiometer

**Power**
- **Input:** 12V DC
- **MOSFET:** IRF540N (N-ch)
- **Protection:** Flyback diode (UF4004)

**Board**
- **Layers:** 2
- **CAD:** KiCad
- **Simulation:** Proteus ISIS

**Enclosure**
- **CAD:** Fusion 360
- **Method:** 3D print (planned)

## Files
| File | Description |
| --- | --- |
| `.gitignore` | Git ignore rules |
| `Motor_Speed_Controller.kicad_pcb` | PCB layout |
| `Motor_Speed_Controller.kicad_prl` | Local editor settings |
| `Motor_Speed_Controller.kicad_pro` | KiCad project |
| `Motor_Speed_Controller.kicad_sch` | Schematic |
| `README.md` | This file |

---

*Source files for this project. The files in this repository are the source of truth — open them in the tool listed above to inspect or edit the design.*
