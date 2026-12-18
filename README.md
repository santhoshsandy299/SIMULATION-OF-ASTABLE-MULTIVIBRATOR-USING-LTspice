# SIMULATION-OF-ASTABLE-MULTIVIBRATOR-USING-LTspice
# EXPERIMENT: SIMULATION OF ASTABLE MULTIVIBRATOR USING LTspice

## 1. AIM

To design and simulate an astable multivibrator circuit using LTspice and observe the generation of a continuous square wave output.

## 2. SOFTWARE REQUIRED

- LTspice

## 3. COMPONENTS REQUIRED

| S.No | Component | Value |
|---|---|---|
| 1 | Resistor R1 | 10 kΩ |
| 2 | Resistor R2 | 10 kΩ |
| 3 | Capacitor C1 | 10 µF |
| 4 | DC Voltage Source | 5 V |
| 5 | NE555 Timer IC | 1 |

## 4. THEORY

An astable multivibrator is an electronic oscillator that continuously switches between two states, HIGH and LOW, without requiring an external triggering signal.

The 555 timer IC is configured in astable mode to generate a continuous rectangular or square wave output.

The capacitor charges through resistors R1 and R2 until its voltage reaches two-thirds of the supply voltage. The output then changes from HIGH to LOW, and the capacitor discharges through R2 until its voltage reaches one-third of the supply voltage.

This charging and discharging process repeats continuously, producing a periodic square wave at the output.

## 5. CIRCUIT CONNECTIONS

The 555 timer is connected in astable mode with the following connections:

- Pin 1 (GND) is connected to ground.
- Pin 8 (VCC) is connected to +5 V.
- Pin 4 (RESET) is connected to +5 V.
- Pin 5 (CONTROL) is connected to ground through a 10 nF capacitor.
- Pin 2 (TRIGGER) and Pin 6 (THRESHOLD) are connected together.
- R1 is connected between VCC and Pin 7 (DISCHARGE).
- R2 is connected between Pin 7 and the joined Pins 2 and 6.
- C1 is connected between the joined Pins 2 and 6 and ground.
- Pin 3 (OUTPUT) is connected to the output node.

## 6. DESIGN CALCULATIONS

Given:

- Supply voltage, VCC = 5 V
- R1 = 10 kΩ
- R2 = 10 kΩ
- C1 = 10 µF

### A. HIGH TIME

\[
T_H=0.693(R_1+R_2)C
\]

\[
=0.693(10k+10k)(10\mu F)
\]

\[
\boxed{T_H=0.1386\ sec}
\]

### B. LOW TIME

\[
T_L=0.693R_2C
\]

\[
=0.693(10k)(10\mu F)
\]

\[
\boxed{T_L=0.0693\ sec}
\]

### C. TOTAL TIME PERIOD

\[
T=T_H+T_L
\]

\[
T=0.1386+0.0693
\]

\[
\boxed{T=0.2079\ sec}
\]

### D. FREQUENCY

\[
f=\frac{1}{T}
\]

\[
f=\frac{1}{0.2079}
\]

\[
\boxed{f=4.81\ Hz}
\]

### E. DUTY CYCLE

\[
D=\frac{R_1+R_2}{R_1+2R_2}\times100
\]

\[
D=\frac{10+10}{10+20}\times100
\]

\[
\boxed{D=66.67\%}
\]

## 7. SIMULATION PROCEDURE

1. Open LTspice software.
2. Create a new schematic.
3. Place the NE555 timer component using its available SPICE model.
4. Place resistors R1 and R2 and capacitor C1.
5. Connect the components in astable multivibrator configuration.
6. Apply a 5 V DC supply to the timer IC.
7. Connect the output terminal to Pin 3.
8. Connect ground to the required terminals.
9. Select Transient Analysis from the simulation settings.
10. Set the stop time to 1 second.
11. Run the simulation.
12. Select the output node to observe the waveform.
13. Measure the HIGH time, LOW time and frequency using the waveform viewer.

## 8. SIMULATION SETTINGS

| Parameter | Value |
|---|---|
| Analysis type | Transient |
| Stop time | 1 second |
| Supply voltage | 5 V |
| R1 | 10 kΩ |
| R2 | 10 kΩ |
| C1 | 10 µF |

## 9. OBSERVATION TABLE

| S.No | Parameter | Theoretical value |
|---|---|---:|
| 1 | HIGH time | 0.1386 s |
| 2 | LOW time | 0.0693 s |
| 3 | Time period | 0.2079 s |
| 4 | Frequency | 4.81 Hz |
| 5 | Duty cycle | 66.67% |

## 10. SIMULATION OUTPUT

The LTspice waveform viewer displays a continuous square wave at the output terminal of the 555 timer.

The output alternates between HIGH and LOW voltage levels. The capacitor voltage exhibits an exponential charging and discharging waveform between approximately one-third and two-thirds of the supply voltage.

**Insert the following screenshots:**

1. LTspice circuit schematic.
2. Transient analysis simulation settings.
3. Output voltage waveform.
4. Capacitor charging and discharging waveform.

## 11. RESULT

Thus, the astable multivibrator circuit was designed and simulated using LTspice. A continuous square wave output was obtained, and the theoretical frequency, time period and duty cycle were calculated successfully.
[<img width="1918" height="913" alt="image" src="https://github.com/user-attachments/assets/60c292e4-9011-4eff-bfb3-51d5729fd6be" />](https://github.com/dhanush3906/-SIMULATION-OF-ASTABLE-MULTIVIBRATOR-USING-LTspice/tree/main)



