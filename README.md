# DIY e-HandPan

[![HardwareX article e00871](https://img.shields.io/badge/HardwareX-e00871-B9470A?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1016/j.ohx.2026.e00871)
[![Zenodo archive 21903068](https://img.shields.io/badge/Zenodo-21903068-176BA0?style=flat-square&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.21903068)
[![arXiv preprint 2608.10185](https://img.shields.io/badge/arXiv-2608.10185-A33136?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.10185)

**DIY e-HandPan** is a low-cost, open-source electronic handpan. Build it as a USB-MIDI controller with an Arduino or play it as a standalone instrument with an ESP32-S3.

Piezoelectric sensors detect how hard you strike each pad. In practice mode, the next pad lights up in red for your right hand or green for your left. The MIDI sequence advances only when you play the indicated note.

[![Assembly guide (PDF)](https://img.shields.io/badge/Assembly_guide-PDF-08776C?style=flat-square&logo=readthedocs&logoColor=white)](instructions/instructions.pdf)
[![Construction tutorials in French](https://img.shields.io/badge/YouTube-Build_tutorials_(FR)-B82025?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PL_k3PczvzYDb-f5t7U6dC4wk6cq4hSw6F)
[![Watch the 14-note Arduino demonstration](https://img.shields.io/badge/YouTube-Performance_demo-B82025?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/22MzmoRZ-XM)

## Citation

If you use DIY e-HandPan in your work, please cite the published article.

> Benoît Collin, Dominique Fourer, and Eric Genotelle (2027).
> **DIY e-HandPan: A new Low-Cost Handpan Interface based on Arduino and ESP32 Microcontrollers**.
> *HardwareX*, **29**, e00871. <https://doi.org/10.1016/j.ohx.2026.e00871>

The article was first published online on 14 December 2026 and appears in the March 2027 volume of *HardwareX*.

```bibtex
@article{collin2027diyehandpan,
  author  = {Collin, Benoît and Fourer, Dominique and Genotelle, Eric},
  title   = {{DIY e-HandPan: A new Low-Cost Handpan Interface based on
              Arduino and ESP32 Microcontrollers}},
  journal = {HardwareX},
  volume  = {29},
  pages   = {e00871},
  year    = {2027},
  month   = mar,
  issn    = {2468-0672},
  doi     = {10.1016/j.ohx.2026.e00871},
  url     = {https://doi.org/10.1016/j.ohx.2026.e00871}
}
```

To reproduce the instrument described in the paper, use the [Zenodo archive](https://doi.org/10.5281/zenodo.21903068). It contains the hardware designs, firmware, audio samples, and assembly instructions for both builds. The [original preprint](https://arxiv.org/abs/2608.10185) is also available.

## Choose a build

| Board | Pads | How you play | What you need |
| --- | ---: | --- | --- |
| [Arduino Uno](Arduino/) | 6 | USB-MIDI controller | A computer or other MIDI host with a synthesizer |
| [Arduino Mega](Arduino/) | 14 | USB-MIDI controller | A computer or other MIDI host with a synthesizer |
| [ESP32-S3](ESP32/) | 14 | Standalone audio or USB-MIDI | The interface PCB and headphones or an amplified speaker for standalone use |

Both builds support velocity-sensitive notes and LED guidance. The ESP32-S3 adds low-latency polyphonic playback, several sample banks, and a 3.5 mm audio output. Connect to its Wi-Fi network to adjust sensor thresholds, choose playback settings, and upload MIDI files from a browser. No internet connection is required.

## Build the instrument

Start with the [illustrated assembly guide (PDF)](instructions/instructions.pdf). The [French video tutorials](https://www.youtube.com/playlist?list=PL_k3PczvzYDb-f5t7U6dC4wk6cq4hSw6F) show how to mount the playing surfaces, fit the sensors and LEDs, solder the wiring, assemble the DB25 connector, install the firmware, and test the instrument.

The build in the paper uses two wooden salad bowls, recycled CDs for the playing surfaces, and foam spacers between the CDs and the piezoelectric sensors. Each pad has a two-color LED. The estimated parts cost is **US$80–120**, depending on the board and the materials you reuse.

Watch the [14-note Arduino build in action](https://youtu.be/22MzmoRZ-XM) or open the [demo video in this repository](handpan.mp4).

### Arduino firmware

Start with [`Arduino_firmware.ino`](Arduino/Arduino_firmware.ino) for the Uno or Mega. It reads the sensors, sends MIDI notes with velocity, and uses incoming MIDI messages to control the LEDs.

| File | Purpose |
| --- | --- |
| [`handpanpiezo.ino`](Arduino/HandPanPiezo/handpanpiezo.ino) | Test the piezoelectric sensors and MIDI output. |
| [`handpantestled.ino`](Arduino/HandPanLED/handpantestled.ino) | Check the LED wiring using the digital outputs. |
| [`handpanled.ino`](Arduino/HandPanLED/handpanled.ino) | Drive the LEDs from incoming MIDI messages. |
| [`Arduino/MidiLEDPlay/`](Arduino/MidiLEDPlay/) | Play MIDI files and send messages over a serial connection using Python. |

On compatible Uno and Mega boards, [MocoLUFA](tools/MocoLufa/) turns the USB interface into a MIDI device. The [`dfu-programmer` tools](tools/dfu-programmer/) let you flash the USB interface firmware.

### ESP32-S3 firmware

The [ESP32-S3 firmware](ESP32/src/) uses FreeRTOS for sensor input, audio playback, MIDI, and the web interface. You can use the [precompiled images](ESP32/firmware/) and [flashing files](ESP32/flash/) or build from source with [PlatformIO Core](https://docs.platformio.org/en/stable/core/installation/methods/index.html).

From the repository root, build the standalone audio firmware for the ESP32-S3 N16R8 board.

```bash
cd ESP32
pio run -e esp32_s3_N16R8
```

Connect the board over USB and run the upload command from the same directory.

```bash
pio run -e esp32_s3_N16R8 -t upload
```

For USB-MIDI support, replace `esp32_s3_N16R8` with `esp32_s3_N16R8_MIDI` in both commands. The MIDI build is the default in [`platformio.ini`](ESP32/platformio.ini).

## Repository guide

| Path | Contents |
| --- | --- |
| [`instructions/`](instructions/) | Assembly guide in [PDF](instructions/instructions.pdf) and [LaTeX](instructions/instructions.tex) |
| [`Arduino/`](Arduino/) | Controller firmware, test sketches, and Python tools |
| [`ESP32/`](ESP32/) | PlatformIO project, firmware, and web interface |
| [`ESP32/boards/`](ESP32/boards/) | Schematics, PCB layouts, and manufacturing files |
| [`ESP32/doc/`](ESP32/doc/) | Hardware documentation, measurements, and development notes |
| [`AudioSamples/`](AudioSamples/) and [`ESP32/wav/`](ESP32/wav/) | Handpan sample banks |
| [`MidiLEDPlay/`](MidiLEDPlay/) | Example MIDI files for guided practice |
| [`projet_ardour8/`](projet_ardour8/) | Ardour 8 project with the Sfizz sampler and an SFZ instrument |
| [`tools/`](tools/) | USB-MIDI firmware and programming utilities |

## Contributing

[Open an issue](https://github.com/dfourer/eHandPan/issues) to report a bug or suggest a change. For hardware or firmware problems, include your board model and the steps to reproduce the issue. Pull requests for firmware, hardware revisions, sound banks, and documentation are welcome.

## Authors and licenses

DIY e-HandPan was created by **Benoît Collin, Dominique Fourer, and Eric Genotelle**.

| Material | License or terms |
| --- | --- |
| Arduino and ESP32 firmware | [MIT License](LICENSE) |
| Electronic schematics, PCB layouts, and hardware design files | [CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)](https://spdx.org/licenses/CERN-OHL-P-2.0.html) |
| Original assembly instructions, tutorials, and project documentation | [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) |
| Audio samples | Check the license and attribution supplied with each sample before reuse or redistribution. |

Copyright © 2026 Benoît Collin, Dominique Fourer, and Eric Genotelle.
