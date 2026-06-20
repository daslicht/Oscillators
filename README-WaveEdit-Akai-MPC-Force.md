# WaveEdit Wavetables for Akai MPC & Force 3.9

A free collection of **WaveEdit Online** wavetables converted for use with the new user-wavetable support in **Akai MPC 3.9** and **Akai Force 3.9**.

The original WaveEdit files use:

- 256 samples per single cycle
- 64 single cycles
- 16,384 samples per WAV

Akai MPC/Force requires at least 512 samples per single cycle, so every original cycle was resampled separately from 256 to 512 samples.

The converted files use:

- 512 samples per single cycle
- 64 single cycles
- 32,768 samples per WAV
- Mono WAV
- 44.1 kHz
- 16-bit PCM

## Installation

Copy the included library folders to the root of your MPC/Force storage device:

```text
<Drive>/
└── Oscillators/
    └── Wavetables/
        ├── WaveEdit 1/
        │   ├── format.json
        │   └── *.wav
        └── WaveEdit 2/
            ├── format.json
            └── *.wav
```

Do not add nested subfolders inside the library folders.

Each library folder must contain only:

- the converted `.wav` files
- one `format.json` file

The supplied `format.json` contains:

```json
{
  "formatInfo": {
    "numSamplesPerSingleCycle": 512,
    "numSingleCycles": 64
  }
}
```

## Important: lowercase `.wav`

The MPC/Force wavetable scanner is case-sensitive.

Files ending in uppercase `.WAV` may not appear in the wavetable menu. Keep all file extensions lowercase:

```text
correct:   Example.wav
incorrect: Example.WAV
```

## Loading the wavetables

On MPC or Force:

1. Create or select a Drum or Keygroup track.
2. Open Track Edit.
3. Go to Samples/Oscs.
4. Change a layer from Sample to OSC.
5. Open the Oscillator source menu.
6. Open Wavetables.
7. Select a wavetable from the installed WaveEdit folders.

A restart or reconnect of the storage device may be required after copying new content.

## Source and license

Original wavetable collection:

- WaveEdit Online
- https://github.com/smpldsnds/wavedit-online

The original wavetables are released under the **Creative Commons CC0 1.0 Universal Public Domain Dedication**.

This converted collection may therefore be copied, modified, redistributed, and used in commercial or non-commercial projects.

Attribution is not required under CC0, but credit to the original WaveEdit contributors is appreciated.

## Conversion notes

Each original 256-sample cycle was resampled independently to 512 samples before the 64 cycles were joined again. This preserves the original wavetable frame structure.

The conversion does not add new harmonic detail; it only adapts the frame size to the minimum supported by MPC/Force 3.9.

## Troubleshooting

If a library does not appear:

- confirm that all extensions are lowercase `.wav`
- confirm that each WAV is mono
- confirm that each WAV contains exactly 32,768 samples
- confirm that `format.json` is present and valid
- remove nested folders
- remove hidden files such as `.DS_Store` and `._*`
- keep no more than 512 WAV files in one library folder
- safely eject and reconnect the drive
- restart the MPC or Force

Example verification with `ffprobe`:

```bash
ffprobe -v error -select_streams a:0 \
  -show_entries stream=channels,sample_rate,bits_per_sample,duration_ts \
  -of default=noprint_wrappers=1 Example.wav
```

Expected output:

```text
sample_rate=44100
channels=1
bits_per_sample=16
duration_ts=32768
```

## Disclaimer

This is an unofficial community conversion and is not affiliated with or endorsed by Akai Professional, inMusic, or the original WaveEdit project.
