# AI-316 Lab 13 — Sensor Fusion & AI-Based Control

## Project continuation
This continues the Smart Light Indicator: Arduino Uno, potentiometer on A0, green LED D9 and red LED D10 (each LED through 220 ohm resistor).

### Two input streams — important limitation
1. A0 potentiometer: analog test input, 0–1023 ADC counts.
2. Python host context: `CTX,0` (unoccupied) or `CTX,1` (occupied), sent over USB serial.

The second stream is a software/context input, NOT a second physical sensor. The previous project has only one physical sensor/input in its known wiring. This avoids pretending an added or virtual input is a physical sensor. If your instructor strictly requires two physical sensors, add a relevant sensor and update wiring, pin map, firmware and report.

Potentiometer readings are not calibrated lux.

## Fusion rule (decision-level / late fusion)
- Unoccupied: both LEDs OFF.
- Occupied + ADC <= 350: green LED ON (LOW).
- Occupied + ADC 351–750: both OFF (MEDIUM).
- Occupied + ADC > 750: red LED ON (HIGH).
- Host context stale for >5 seconds: treat as unoccupied; outputs OFF.

Serial record: `DATA,sample_id,device_ms,adc,occupied,green,red,state`

## VS Code / PlatformIO
1. Extract ZIP and open folder in VS Code.
2. Install PlatformIO IDE extension.
3. Connect Arduino Uno or open the included Wokwi project (`diagram.json`).
4. Build/upload firmware.

## Wiring
Pot VCC->5V, GND->GND, SIG->A0.
D9 -> 220Ω -> green LED anode; cathode -> GND.
D10 -> 220Ω -> red LED anode; cathode -> GND.
Power down before changing wiring.

## Python serial acquisition (Windows)
Close Arduino Serial Monitor first. Find the correct COM port in Device Manager.
```powershell
python -m pip install -r python/requirements.txt
python python/lab13_fusion.py --port COM3 --occupied 1 --samples 60
```
Change COM3 to your actual port. Run again with `--occupied 0` to test the other context. Output CSV and PNG are saved under `data/`.

Wokwi Serial Monitor checks simulated output but does not automatically expose a local COM port to Python. Use a physical USB Arduino for this receiver unless a simulator bridge is separately configured.

## Notebook and AI honesty
Open `notebook/Lab13_Sensor_Fusion.ipynb` after collecting the CSV. This package implements the transparent rule-based baseline; it does not invent a trained AI model. The lab only calls for AI comparison when labelled data and a suitable trained model exist.
