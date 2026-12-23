# transistor-monitor

A RUBIK Pi 3 that runs an electronics bench: it controls a Tektronix oscilloscope and an Agilent signal generator over USB, logs measurements from every capture, records what changed and when, and writes a report for each test. A small neural network runs on the board's NPU to clean up waves for viewing.

![Oscilloscope, RUBIK Pi 3 and signal generator on the bench](docs/bench.jpg)

Status: working on one bench, still in progress.

## What it uses

Hardware:

| Part | What it does here |
|---|---|
| RUBIK Pi 3, Qualcomm QCS6490 | Runs everything: controls both instruments, measures, logs, writes reports, and retrains the neural network on its CPU |
| NPU of the QCS6490 | Runs the trained noise cleaner |
| Tektronix TBS1102 oscilloscope, 100 MHz, 2 channels | Reads the voltages. Sends 2,500 points per channel per capture, 8-bit, over USB |
| Agilent 33210A signal generator | Makes the test signals. Set over USB in the accuracy checks, by hand in the other tests |
| LM358P op amp on a breadboard, 5 V from an Arduino | The circuit under test, wired as a gain of 1 buffer |
| Multimeter | Checks for power and shorts when the circuit has a fault |
| Mac with a USB debug cable | Sends the code to the board and shows its terminal at 115200 baud |

Software on the board:

| Software | Version | What it does here |
|---|---|---|
| Ubuntu | 24.04.3 | Operating system |
| Python | 3.12 | Capture, measurements, reports and training |
| Bash | | The `lab` command, and keeping a recording running in the background |
| PyVISA, PyVISA-py, PyUSB | 1.16.2, 0.8.1, 1.3.1 | Send commands to the instruments and read the waves back over USB |
| NumPy | 2.5.5 | Wave fitting, noise, frequency, gain and delay, and the wave shape recognizer |
| h5py (HDF5) | 3.16.0 | Stores the original captures |
| Matplotlib | 3.11.2 | Draws the plots |
| TensorFlow | 2.22.1 | Retrains the noise cleaner and converts it to 8-bit |
| LiteRT (`ai-edge-litert`) | 1.3.0 | Loads the 8-bit model and runs it |
| Qualcomm QAIRT, with the QNN delegate | 2.49.0 | Lets LiteRT run the model on the NPU |

Neural networks:

| Model | Size | What it does here |
|---|---|---|
| Noise cleaner | 348,889 weights, 8-bit, 2,500 points in and out | A 1D convolutional network that removes noise from a wave, for viewing only |
| Shape recognizer | 6,570 weights | Names the wave from one cycle: sine, square, ramp and so on, or "not sure" |

## My part

- Set up the RUBIK Pi 3, its NPU, and the USB link to the instruments
- Decided what the system measures and reports, and what it must not claim
- Ran the bench tests below
- Found and fixed two faults in an LM358P op amp circuit with the oscilloscope and a multimeter

The code was vibe coded with Claude, an AI coding assistant.

## What it does

- Reads one or two channels, 2,500 points per capture, 8-bit
- Measures height, frequency, wave shape and noise from the raw capture
- Logs changes in the signal, rises in noise and lost triggers, with the time
- Compares two channels: gain and delay through a circuit
- Checks its own readings against the signal generator
- Retrains its noise cleaner on the board, and keeps a new model only if it does better on noise it was not trained on

## How it works

```mermaid
flowchart LR
    G[Agilent 33210A] -->|signal| C[Circuit under test]
    G -->|CH1| S[Tektronix TBS1102]
    C -->|CH2| S
    S -->|USB| M
    M -.->|USB, accuracy checks| G
    subgraph R [RUBIK Pi 3]
        M[Capture and measure] --> L[Log and lab report]
        M --> N[Noise cleaner on the NPU]
        N --> V[Cleaned waves, for viewing only]
        M --> T[Retraining on the CPU]
        T -->|only if better| N
    end
```

Measurements come from the raw capture and never from the neural network.

## Bench results

All recorded on real hardware on 2026-12-22.

### Accuracy against the generator

| | CH1 | CH2 |
|---|---|---|
| Settings that agreed | 34 of 34 | 34 of 34 |
| Height error, lowest to highest | -3% to +7% | -3% to +7% |
| Worst setting | 50 mV square, +7% | 50 mV square, +7% |

- Range: sine, square and ramp, 50 mV to 10 V peak to peak, 300 Hz to 10 kHz
- "Agreed" means within the two data sheets added together, 6% to 9% depending on the setting
- This shows agreement with one generator. It does not show high precision

Full table for CH1 ([CH2](docs/accuracy-ch2.png)):

![Accuracy table for CH1](docs/accuracy-ch1.png)

### Live recording

| Test | Captures | Failed |
|---|---|---|
| Generator only, two runs, 40 minutes | 1,726 | 12 |
| LM358P circuit, chip power fixed during the run | 710 | 0 |
| LM358P circuit working | 223 | 0 |

A line is logged for every capture. Full waves are saved when something changes and at set times.

### Faults found in an LM358P circuit

The circuit is a gain of 1 buffer, so the output should match the input. The input was a 1 kHz square wave.

| | Input | Output | Cause |
|---|---|---|---|
| Fault 1 | pulled down to 1.1 V | 48 mV | Cleared when the chip was reseated |
| Fault 2 | 2.4 V | 79 mV spikes after each edge | No chip power. The power wire was in the wrong place |
| Working | 2.4 V | 2.4 V | |

These runs were made before the accuracy check. In fault 1 the multimeter also beeped between the two supply pins with the power off. In fault 2 it showed no voltage between them.

### Neural network on the NPU

An 8-bit model was retrained on the board three times with noise recorded on this bench. The noise left was graded on recorded noise kept out of training, added to computer-made waves.

| Training | Noise left, old model | Noise left, new model | New model used |
|---|---|---|---|
| 1 | 34% | 32% | yes |
| 2 | 31% | 28% | yes |
| 3 | 28% | 28% | no, not better |

- Each training was graded on a different set of noise, so compare within a row only
- This small model runs in about 1 ms on either processor, and the NPU was not faster than the CPU
- For a larger photo model, the NPU took 121 to 138 ms and the CPU 391 ms

## Limits

- The scope is rated at 3% and the generator at 2% plus 1 mV, so nothing here is shown to be closer than that
- It is not suitable for precision measurements at millivolt level
- The noise cleaner has not been shown to help on a real circuit
- No single transistor has been measured on the bench yet
- Some features have only run on a simulated scope. They are listed under Status in [COMMANDS.md](COMMANDS.md)

## Try it without hardware

A simulated scope is included. This needs numpy and h5py:

    pip install numpy h5py
    FAKE=small PYTHONPATH=tests/fake python3 logger.py 1.1 4 practice

It takes four captures of a computer-made wave, measures them and files the run under `~/projects`. The run is marked as simulated.

## Setup on a RUBIK Pi 3

These steps have not been tried on a blank board. Tested with Ubuntu 24.04 and Python 3.12.

1. Create the Python environments on the board:

       python3 -m venv ~/scope
       ~/scope/bin/pip install pyvisa pyvisa-py pyusb numpy h5py matplotlib
       python3 -m venv ~/npu/v
       ~/npu/v/bin/pip install ai-edge-litert==1.3.0 pillow numpy h5py pyvisa pyvisa-py pyusb matplotlib

   The NPU also needs Qualcomm's QAIRT libraries. Version 2.49.0 was used here, and the board needed a restart after installing it.

2. Send the code from a Mac over the debug cable. Log in to the board with `screen` first, then quit `screen`:

       python3 transistor-monitor/send_to_board.py

3. On the board, allow the instruments. Then unplug their USB cables and plug them back in:

       cd ~/transistor-monitor
       bash lab usb

4. Optional: set up training. It needs 8 GB of free disk:

       bash lab learn setup

First test:

    bash lab quiet              # noise with no signal, generator output off
    bash lab accuracy           # compare with the generator, no circuit connected
    bash lab start my test      # start recording
    bash lab watch              # live view, Ctrl+C to leave
    bash lab stop               # stop and file the test
    bash lab report 1           # open the newest report

## Safety

- Never connect a person to the bench equipment
- The accuracy check drives up to 10 V peak to peak, and `accuracy big` up to 20 V. Remove every circuit first

## More

- [COMMANDS.md](COMMANDS.md): every command and setting
- [DATA.md](DATA.md): opening the recordings in Python
- [FILES.md](FILES.md): what each file does

## Credit

The noise cleaner that comes with the code was trained on simulated waves and on the NASA IGBT Accelerated Aging data set (Celaya, Wysocki, Goebel, 2009).
