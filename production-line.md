# How a pacemaker is built, and where my tools check it

*A guide for readers without an engineering background.* [← Back to overview](README.md)

A pacemaker is a small battery‑powered device implanted under the skin. Thin wires (leads) run from it to the heart. When the heart beats too slowly or misses a beat, the pacemaker sends a tiny electrical pulse that makes the heart beat. It must work, without fail, for many years inside a person, so **every single unit** is tested many times before it leaves the factory.

## The journey of one pacemaker

```mermaid
flowchart TD
  A["1 · Battery arrives"] -->|"Battery Tester<br/>drain test: before and after<br/>at least 3 h on load"| B["2 · Electronic circuit is built"]
  B -->|"Circuit Tester · QC2<br/>up to 13 electrical tests + current draw"| C["3 · Circuit and battery joined"]
  C -->|"Pacemaker Tester · QC1<br/>stage 1"| D["4 · Metal case welded shut<br/>and leak‑tested"]
  D -->|"Pacemaker Tester · QC1<br/>stage 2"| E["5 · Connector header added<br/>(epoxy)"]
  E -->|"Pacemaker Tester · QC1<br/>stage 3"| F["6 · Burn‑in: several days<br/>in a 37 °C oven"]
  F -->|"Burn‑In System<br/>checks every device daily"| G["7 · Out of the oven"]
  G -->|"Pacemaker Tester · QC1<br/>stage 4"| H["8 · Sterilised, boxed, labelled"]
  H -->|"Final Pacer Logger<br/>label must match the device"| I["9 · Ships to hospitals"]
```

Two helper tools work alongside this line:

- **[Battery Tester](systems/battery-tester/)**: checks each batch of batteries under load before they are used.
- **[Device Log Converter](systems/log-converter/)**: turns archives of device log files into one Excel sheet that is easy to search.

## What each tool does, in one line

| Tool | One‑line explanation |
|---|---|
| [Circuit Tester (QC2)](systems/circuit-tester/) | Checks the bare electronic board before it is sealed in, and stops at once if the board draws too much current. |
| [Pacemaker Tester (QC1)](systems/pacemaker-tester/) | Checks the finished pacemaker four times as it is assembled: does every pulse have the right size, timing and shape? |
| [Burn‑In System](systems/burn-in-system/) | Keeps up to 128 pacemakers in an oven at body temperature and checks each one every day. Weak units show up here. |
| [Final Pacer Logger](systems/final-pacer-logger/) | Takes a photo of the box label, reads the device inside wirelessly, and confirms they match before shipping. |

## Why automate it?

| By hand | With these systems |
|---|---|
| An operator reads numbers off an oscilloscope screen | The computer reads the instrument directly |
| Values are written on paper forms, then typed in | Every value is saved straight into an Excel record ([see real examples](sample-reports/)) |
| Easy to skip a step or misread a value | Every test runs in the same order, every time |
| One device at a time inside the oven means opening the door | 128 devices are checked through relays, oven closed |
| A wrong label could reach a box | The label and the device must match, or the box fails |

<!-- TODO: add your measured time savings here -->

## Glossary

| Word | Meaning |
|---|---|
| **Single / dual chamber** | A single‑chamber pacemaker connects to one chamber of the heart; a dual‑chamber one connects to two (atrium **A** and ventricle **V**). |
| **Amplitude** | How strong (in volts) each pacing pulse is. |
| **Pulse width** | How long each pulse lasts, in milliseconds. |
| **Rate** | How many pulses per minute. |
| **Sensitivity** | How small a natural heartbeat the pacemaker can still notice. |
| **Impedance** | The electrical resistance of the lead and heart tissue; the tester simulates it with resistors. |
| **Magnet mode** | Doctors hold a magnet over the pacemaker to put it in a safe fixed mode; the tester moves a real magnet over it with a motor. |
| **Rate response** | Some pacemakers speed up when the patient moves; the tester shakes the device to check this. |
| **Interrogate / program** | Reading the pacemaker's settings, or changing them, wirelessly through a **programming wand**. |
| **Shipping mode** | Pacing switched off for storage and transport; every test ends by putting the device back in this mode. |
| **Burn‑in** | Running new devices for days under body‑like conditions so early failures show up in the factory, not in a patient. |
