<h1 align="center">Fabfilter Pro Ds - De-Esser Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-06b6d4?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Fabfilter Pro Ds - sibilance reduction, vocal de-esser, mix mastering plugin, VST3 AAX</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Pro Ds on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://abigaildigital01.github.io/fabfilter-pro-ds/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Pro Ds

FabFilter Pro-DS is a de-esser plugin from FabFilter that detects and reduces sibilance in vocal and full-mix material. It runs as a VST, VST3, AAX, or CLAP plugin inside Windows DAWs and hosts, using single-band or all-around detection with adjustable filters and lookahead.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | SSE2-capable dual-core | Quad-core or higher |
| RAM | 4 GB | 8 GB or more |
| GPU | Any Direct2D-capable display adapter | Dedicated GPU, 1080p display |
| Storage | 150 MB free for plugin files | 500 MB free |
| Product | 64-bit VST2, VST3, AAX, or CLAP host | DAW with sidechain routing support |
​
## Recipes

### Recipe 1: Tame sibilance on a lead vocal

Insert the plugin on a vocal track and reduce harsh S sounds without dulling the take.

1. Insert Pro-Ds on the vocal insert slot and open the plugin window.
2. Set the Detection mode to Single and drag the Frequency band handle to the harshest syllable around 5 to 8 kHz.
3. Lower the Threshold until the gain reduction meter flickers on S sounds only, then set Range to about -3 to -6 dB.
4. Adjust Attack to around 1 to 3 ms and Release to 40 to 80 ms so reduction recovers between words.

**Gotcha:** A Range set too deep removes air along with the S, so A/B bypass often before committing.
​
### Recipe 2: Use the all-around mode on a full mix

Reduce sibilance across a stereo bus where the offending frequency shifts per source.

1. Place Pro-Ds on the master or mix bus insert and switch Detection to All-around.
2. Set the Frequency range to cover roughly 4 to 10 kHz using the wide band handle.
3. Raise Threshold until gain reduction shows on dense cymbal and vocal passages, keeping Range modest at about -2 dB.
4. Check mono compatibility by listening to the mix folded to mono after processing.

**Gotcha:** All-around mode reacts to broadband peaks, so cymbal-heavy sections can trigger reduction meant for vocals.

### Recipe 3: Split a vocal against a sidechain copy

Trigger de-essing from a duplicate vocal so the reduction follows only the vocal, not the whole track.
​
1. Duplicate the vocal track and mute its output, keeping the copy as a sidechain source.
2. Enable Sidechain Input in Pro-Ds on the main vocal and select the duplicate as the source.
3. Set Detection to Single and sweep Frequency to the sibilant peak.
4. Lower Threshold until reduction tracks the S sounds coming from the sidechain copy.

**Gotcha:** If the sidechain duplicate has its own inserts and EQ, its timing and level differ, so route it pre-FX for an accurate trigger.

### Recipe 4: Process a spoken-word podcast track

Even out harsh consonants in narration without audible lisping or pumping.

1. Insert Pro-Ds on the voice track and set Detection to Single with Frequency near 6 kHz.
2. Set Range to about -4 dB, then lower Threshold until only the sharpest consonants move the meter.
3. Reduce Release toward 60 ms and raise the split frequency so low speech stays untouched.
4. Print the processed file and listen on speakers and earbuds for lisping artifacts.

**Gotcha:** Aggressive Range on speech can create a lisp, so keep reduction shallow and re-check plosives separately.

### Recipe 5: Automate Frequency for a shifting source

Follow sibilance that moves as the performance changes register.

1. Open the host automation lane for Pro-Ds and arm the Frequency parameter.
2. Play the section and write automation during the brightest phrases, moving the band upward.
3. Smooth the lane in the host so the band glides rather than jumps between lines.
4. Stop playback, loop the segment, and confirm the gain reduction meter stays consistent.

**Gotcha:** Automation values are host-specific and may reset when the plugin is bypassed, so recheck the lane after toggling bypass.

### Recipe 6: Compare two de-essing setups on one vocal

Audition single-band against all-around detection without losing either setting.

1. Set up Single detection with your tuned Frequency and Range on the first plugin instance.
2. Save that state with the host preset dropdown in Pro-Ds.
3. Switch Detection to All-around, retune Threshold and Range, and save a second preset.
4. Flip between the two host presets during playback with the plugin window open.

**Gotcha:** Preset recall loads Frequency, Threshold, and Range together, so any host automation on those parameters is overridden.

## FAQ

### Does Pro-Ds add latency that needs compensating?

Pro-Ds reports its processing delay to the host, so most DAWs compensate automatically. Check manual delay offset if you route it parallel with dry tracks.
​
### Can I use Pro-Ds on a MIDI or instrument track?

Yes, insert it on the audio output of the instrument track. It works on any audio stream regardless of source.

### What is the difference between Single and All-around detection?

Single mode targets one adjustable frequency band, while All-around mode reacts to broadband sibilant content across a wider range.

### Does Pro-Ds support sidechain input in every host format?

Sidechain routing depends on the host, not the plugin format. VST3 and AAX hosts generally expose it, but some VST2 hosts do not.

## Notes

FabFilter and Pro-Ds are trademarks of FabFilter. Windows is a trademark of Microsoft. Plugin formats and host compatibility are determined by the vendor's current release notes.

<!-- m:8580765cf4 -->
