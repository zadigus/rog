# No Sound Fix — ASUS Laptop (Realtek ALC3229 / ALC282)

## System

- **Machine**: ASUS laptop (subsystem ID 0x1043119d)
- **Codec**: Realtek ALC3229 (OEM name for ALC282), driven by `snd_hda_codec_alc269`
- **Audio server**: PipeWire 1.6.2 + WirePlumber

## Root Cause

The ALC282 codec auto-configuration routes two internal speaker pins through different DACs:

| Speaker | HDA Pin | DAC |
|---|---|---|
| Bass Speaker (stereo) | Node 0x14 | Headphone DAC (Node 0x02) |
| Speaker (mono) | Node 0x17 | Speaker DAC (Node 0x03) |

The ALSA Card Profile path file `analog-output-speaker.conf` intentionally sets
`[Element Headphone] volume = off` when the internal speaker profile is active (to
prevent a pop when headphones are plugged in). Because the Bass Speaker shares the
Headphone DAC, this also silences the internal stereo speakers. The result is near-complete
silence — only the faint mono speaker (Node 0x17) remains active.

## Diagnosis

```bash
# Confirmed the Bass Speaker DAC was at minimum volume
amixer -c 0 sget Headphone
# → Front Left: Playback 0 [0%] [-65.25dB] [off]

# Temporary fix that immediately restored sound
amixer -c 0 sset Headphone 100% unmute
```

## Permanent Fix

Create `/etc/modprobe.d/snd-hda-intel.conf` with the ASUS model quirk so the kernel
driver assigns the internal speakers to the correct DAC on every boot:

```bash
echo 'options snd-hda-intel model=asus' | sudo tee /etc/modprobe.d/snd-hda-intel.conf
sudo update-initramfs -u
sudo reboot
```

If sound breaks after reboot, try `model=auto` instead of `model=asus`.
