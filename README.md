# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Dhiya.S | **Reg. No.:** |26019086 |
|---|---|---|---|
| **Date:** |5/12/2026 | **Batch / Section:** |26ODJ102|

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1280" height="720" alt="WhatsApp Image 2026-12-05 at 9 21 26 PM" src="https://github.com/user-attachments/assets/6d0cc0c4-617d-4f61-a229-6d31192d0d55" />

**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="437" height="1280" alt="WhatsApp Image 2026-12-05 at 9 21 46 PM" src="https://github.com/user-attachments/assets/2e3c91ab-51b6-4458-a51d-7c0e15db4acd" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter


<img width="568" height="1240" alt="WhatsApp Image 2026-12-05 at 9 23 13 PM" src="https://github.com/user-attachments/assets/02a34d98-78c2-41b9-934a-4a8b939c2cbd" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 9 23 21 PM" src="https://github.com/user-attachments/assets/1b9b5b76-5599-4481-811f-b5105ed71042" />


**Figure 4:** Full wave bridge rectifier with filter
## TABULATION
## HALF WAVE RECTIFIER

<img width="400" height="1280" alt="WhatsApp Image 2026-12-05 at 9 22 01 PM" src="https://github.com/user-attachments/assets/d48b5f94-eb0d-46ab-ae62-72238eca7390" />

## FULL WAVE RECTIFIER

<img width="1280" height="471" alt="WhatsApp Image 2026-12-05 at 9 23 45 PM" src="https://github.com/user-attachments/assets/05736e64-03bd-471e-8153-5a69a6ad806a" />
## SIMULATION
Half wave rectifier without filter
<img width="1512" height="720" alt="Screenshot 2026-12-05 213319" src="https://github.com/user-attachments/assets/3d9e2dd0-0dd0-4841-b274-e53d0aa4b2cc" />

Half wave rectifier with filter
<img width="1537" height="862" alt="Screenshot 2026-12-05 213347" src="https://github.com/user-attachments/assets/1ac959b9-cd4e-4b66-b566-8a09c4fbedb5" />

Full wave bridge rectifier without filter
<img width="1213" height="652" alt="Screenshot 2026-12-05 213406" src="https://github.com/user-attachments/assets/e9d51f71-f9a0-425c-a3f3-c860361aeacd" />

Full wave bridge rectifier with filter
<img width="1242" height="722" alt="Screenshot 2026-12-05 213421" src="https://github.com/user-attachments/assets/110f700b-0ca0-4b9c-af1f-9b868db89458" />

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1665" height="800" alt="Screenshot 2026-12-05 213444" src="https://github.com/user-attachments/assets/fe9a1a65-6140-414e-99e9-eb1e190ba2f7" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="1632" height="771" alt="Screenshot 2026-12-05 213503" src="https://github.com/user-attachments/assets/c957dfd6-f881-4e2b-9211-a05fac1fe62a" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="1621" height="852" alt="Screenshot 2026-12-05 213526" src="https://github.com/user-attachments/assets/42f9407d-d349-42b0-b664-91a1c26346fc" />



**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="1637" height="827" alt="Screenshot 2026-12-05 213546" src="https://github.com/user-attachments/assets/72938f71-71f1-4fea-9fba-f66253da36d7" />



**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
