<h1 align="center">Uad Studer A800 - Tape Machine Emulation Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><i>Uad Studer A800 - tape saturation, analog warmth, Studer emulation, mix bus processing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Uad Studer A800 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Windows Setup Button</h2>

<p align="center">
  <a href="https://southplu5997.github.io/uad-studer-a800/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Uad Studer A800

Uad Studer A800 is a Windows plugin from Universal Audio that emulates the Studer A800 multitrack tape machine, adding tape saturation and analog warmth to individual tracks or full mixes inside a DAW.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 / Ryzen 5 or better |
| RAM | 8 GB | 16 GB |
| GPU | Not required | Not required |
| Storage | 500 MB free space | 1 GB free space |
| Host | VST3 or AAX capable DAW | UAD-2 or UADx authorized system |

## Recipes

### Recipe 1: Load the plugin on a vocal track
​
Add tape character to a dry vocal take.

1. Open your DAW and select the vocal track.
2. Insert Uad Studer A800 from the VST3 plugin list.
3. Set Tape Speed to 15 IPS for a warmer low end.
4. Lower Input trim until the VU meter peaks around 0.

**Gotcha:** Driving Input too hard on a lead vocal adds audible distortion before saturation sounds musical.

### Recipe 2: Set the tape speed for a drum bus

Choose 15 or 30 IPS to shape the transients of a drum mix.

1. Insert Uad Studer A800 on the drum bus.
2. Select 30 IPS for tighter low end and cleaner highs.
3. Switch to 15 IPS if you want a thicker, rounder kick.
4. Adjust Bias slightly counterclockwise to soften cymbal harshness.

**Gotcha:** Changing tape speed mid-session alters the noise floor, so re-check your gain staging after the switch.

### Recipe 3: Use the Noise control for glue

Add low-level tape hiss to make a sterile mix feel cohesive.

1. Open the Noise section on the plugin faceplate.
2. Raise the Noise knob to roughly -60 dB.
3. Solo a quiet passage and confirm the hiss sits below the program material.
4. Bypass and A/B against the original to verify the effect helps.

**Gotcha:** Stacking Noise across many tracks compounds the hiss, so keep it on buses rather than every channel.

### Recipe 4: Automate Wow and Flutter for effect

Introduce pitch drift on a sustained pad or guitar.

1. Click the Wow and Flutter controls to enable modulation.
2. Increase Flutter for faster pitch movement.
3. Right-click the Wow knob and select Automate in your DAW.
4. Draw a curve that rises during a breakdown section.

**Gotcha:** Heavy Wow on bass or kick causes tuning clashes with other low-frequency instruments.

### Recipe 5: Print a track through the plugin

Render tape saturation permanently to free CPU.

1. Set the plugin as desired on the source track.
2. Route the track output to a new audio track input.
3. Arm the new track and record in real time.
4. Disable the plugin on the original and compare the printed file.

**Gotcha:** Real-time printing captures the plugin's noise floor, so trim the printed file if the hiss is too loud.

### Recipe 6: Save a custom preset for the mix bus

Store your go-to tape settings for repeated sessions.

1. Dial in your preferred Input, Speed, and Bias on the mix bus.
2. Click the preset menu at the top of the plugin window.
3. Choose Save Preset and name it for the project type.
4. Reload it from the preset list in future sessions.

**Gotcha:** Presets store Input gain but not your DAW fader position, so rebalance levels after recall.

## FAQ

### Does Uad Studer A800 run natively or require UAD hardware?

It runs as a native UADx plugin on Windows, and it also works with UAD-2 DSP hardware if you own an Apollo or Satellite.

### Can I use Uad Studer A800 on the master bus?
​
Yes. Many engineers place it last in the chain at low Input settings to add subtle glue across the full mix.

### What sample rates does the plugin support?

It supports common rates up to 192 kHz, and the internal modeling follows your session rate automatically.

### Why does the plugin sound different after I reopen a project?

Tape speed, Bias, and Noise are stored per instance, so check that the preset or saved state matches what you mixed with.

## Notes

Uad Studer A800 is a Universal Audio product. Studer is a trademark of its respective owner. This page is an independent guide and is not affiliated with or endorsed by Universal Audio or Studer.

<!-- m:f18bc12f66 -->
