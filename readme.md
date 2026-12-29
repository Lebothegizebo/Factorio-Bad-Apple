# Factorio 2.0 Custom Video Player

A Python-to-Blueprint compiler that converts any video file into a working, circuit-network-driven video display inside **Factorio 2.0 / Space Age**—supporting up to **24-bit full color** at **60 FPS/UPS** without Lua screen-rendering mods.

### Showcase Demos
* **[inabakumori - Float Play (220×124 Display)](https://youtu.be/9-f30_1Vi8E?is=H32Yw-oawFom2e5F)** — 27,280 lamps in 24-bit color
* **[The Stranglers - Golden Brown (144×108 Full Color)](https://youtu.be/unNQ_6dJTWQ?is=RbggP0rWA72_EmSr)** — 15,552 lamps in 24-bit color

---

### How It Works
1. **Quality-Tier Multiplexing (`generate_signals.py`):** Factorio circuit wires only carry one value per unique signal. By leveraging Factorio 2.0's **Quality tiers** (and optional custom qualities via [new-qualitys-for-signals](https://github.com/Lebothegizebo/new-qualitys-for-signals)), each item/virtual signal is multiplied into parallel data channels on a single wire.
2. **Bitwise Packing & Decoder (`generate_decoder.py`):** For `2 bit` (B&W) and `256 bit` (palette) modes, vertical columns of pixels are bit-packed into 32-bit integers and unpacked in-game using arithmetic right-shift (`>>`), bitwise `AND` masks, and color lookup tables feeding Packed RGB lamps.
3. **Frame-Indexed Combinator ROM (`generate_memory.py`):** Uses FFmpeg and OpenCV to pre-process video frames and generate chunked decider-combinator blueprints where each combinator outputs an entire frame when triggered by signal `F`.

---

### Quick Start

#### Prerequisites
* **Python 3** with `opencv-python`, `pillow`, `numpy`, and `pyperclip`
* **FFmpeg** installed and available in your system PATH

#### Generating Blueprints
1. Configure your resolution and `colour_mode` (`2 bit`, `256 bit`, or `full colour`) in `config.ini`.
2. Map your available Factorio signals:
   ```bash
   python generate_signals.py
   ```
3. Generate and paste the **Display & Decoder** blueprint:
   ```bash
   python generate_decoder.py path/to/video.mp4
   ```
4. Generate and paste the **Frame Memory** blueprint chunks:
   ```bash
   python generate_memory.py path/to/video.mp4
   ```

#### Wiring & Playback
* **Multi-Chunk Memory:** If your video generates multiple memory chunks, daisy-chain **Green wires** along the back row and **Red wires** along the front row between chunks.
* **Frame Clock (`F`):** Build a simple counter combinator (e.g., `F < [total_frames]` wired back to itself with a constant combinator `F = 1`) and connect its output via **Green wire** to the back of the memory bank.
* **Memory to Screen:** Connect the front of the memory bank via **Red wire** to the input of the decoder (or directly to the lamps in `full colour` mode).
