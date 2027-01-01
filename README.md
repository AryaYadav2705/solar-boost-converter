# Solar-Fed DC-DC Boost Converter (Ongoing)

## Objective
To design a boost converter that raises a solar panel's voltage,
with Arduino-based output control.

## Current status
Open-loop simulation completed in LTspice. Hardware not yet built.
## Simulation parameters
- Input: 6 V DC (represents the solar panel)
- Inductor: 330 uH
- Output capacitor: 470 uF
- Load: 47 ohm
- Diode: 1N5819
- MOSFET: generic power MOSFET model
- Switching: about 31 kHz, 50% duty cycle

## Circuit
![Circuit](circuit.png)

## Results
- Output settles at about 11.4V (ideal: 12 V)
- Startup voltage peaks near 13.5 V
- Inductor current peaks near 5.1A at startup,
  then averages about 0.5 A
- The startup surge shows that soft start is needed

##Output Voltage![Output voltage](output_voltage.png)

##Input Voltage![Inductor current](input_current.png)

## Next steps
- Simulate a 12 V panel to 24 V version
- Build the hardware
- Add Arduino feedback control and soft start
- Test with a solar panel and measure efficiency
