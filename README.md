# NeuroVerb

A reverb (VST3) with a simple signal path: the dry signal is never filtered or delayed. Free, non-commercial, part of the Neuro plugin family.

![NeuroVerb](NeuroVerb-screenshot.png)

## Features

- **PLATE / ROOM / HALL** algorithms on one engine (feedback delay network of 8 lines, diffusion, early reflections).
- **SIZE**, **PRE-DELAY** (ms or tempo sync), **MOD**, **WIDTH** (reverb only), **DECAY** 0.2 to 30 s with separate **LOW DECAY** and **HIGH DECAY**.
- **LOW CUT / HIGH CUT** and a **5-band tail EQ** (2 shelves and 3 bells) that work only on the wet signal, with a live spectrum of the wet signal under the curve.
- **MIX** and **OUTPUT**. **MASTER** mode keeps the dry signal at full level and makes the tail denser and calmer.
- At MIX = 0 the output is bit-identical to the input, zero latency.
- Resizable window. There is also a small hidden surprise at the longest decay.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroVerb-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroVerb.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
