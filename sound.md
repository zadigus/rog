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

The modprobe `model=` quirk does **not** fix this. The muting is applied by
PipeWire's ALSA card profile logic on every boot, regardless of how the kernel
initialises the codec. The fixes below address the actual source of the problem.

### Option 1 — Save and restore ALSA mixer state (simplest)

Apply the temporary fix first, then persist the mixer state:

```bash
amixer -c 0 sset Headphone 100% unmute   # apply temporary fix if not already done
sudo alsactl store                        # write state to /var/lib/alsa/asound.state
```

The `alsa-utils` service calls `alsactl restore` on every boot, so the Headphone
element will be restored to 100% / unmuted before PipeWire starts.

Verify the service is enabled:

```bash
systemctl is-enabled alsa-utils          # should print "enabled"
sudo systemctl enable alsa-utils         # enable it if it isn't
```

> **Note:** On this machine `alsa-utils.service` is masked (`Failed to enable unit:
> Unit /usr/lib/systemd/system/alsa-utils.service is masked`). Option 1 does not
> work here — use Option 3 instead.

### Option 2 — Override the PipeWire card profile (cleanest)

This fixes the profile config that is causing the mute in the first place.

1. Find the offending file:

```bash
find /usr/share/alsa-card-profile /usr/share/pipewire -name "analog-output-speaker.conf" 2>/dev/null
```

2. Copy it to the user or system override directory and remove (or comment out) the
   `volume = off` line for the Headphone element:

```bash
# System-wide override (survives package updates only if path is truly an override dir)
sudo cp /usr/share/alsa-card-profile/mixer/paths/analog-output-speaker.conf \
        /etc/alsa-card-profile/mixer/paths/analog-output-speaker.conf

# Then edit the copy:
sudo nano /etc/alsa-card-profile/mixer/paths/analog-output-speaker.conf
```

In the `[Element Headphone]` section change:

```ini
[Element Headphone]
switch = off
volume = off        # ← remove or change this line
```

to:

```ini
[Element Headphone]
switch = off
volume = merge
required-any = any
```

Then restart PipeWire:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

### Option 3 — Systemd oneshot service (fallback)

If neither option above works, create a service that runs the fix after the sound
subsystem is ready:

```bash
sudo tee /etc/systemd/system/fix-headphone-dac.service <<'EOF'
[Unit]
Description=Unmute Headphone DAC for ASUS ALC282 internal speakers
After=sound.target pipewire.service
Wants=pipewire.service

[Service]
Type=oneshot
ExecStart=/usr/bin/amixer -c 0 sset Headphone 100% unmute
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now fix-headphone-dac.service
```

Verify it is active:

```bash
systemctl status fix-headphone-dac.service
# → should show: active (exited)
```
