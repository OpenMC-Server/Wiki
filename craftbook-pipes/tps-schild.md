---
label: TPS sign
layout: default
order: 495
icon: pulse
---

# Redstone TPS sign

Available from **PipesRemastered 1.1.0**.

A TPS sign lets you enable a machine only while the server is running smoothly enough. Its output lever is **ON when the rolling average over the last 30 seconds is at least 15 TPS**. Below that threshold, it is OFF. Exactly 15 TPS still enables the output.

## Build the circuit

1. Place a solid block.
2. Attach a normal wall sign to its front and enter **`[TPS]` on line 2**.
3. Attach a lever to the opposite side of the same block. This lever is the redstone output.
4. Connect that output to your machine's enable input, for example through an AND gate with your normal on/off switch.

Side view: **Wall sign — Solid block — Lever**.

All four lines are filled automatically, using plain black text without glowing text:

```text
TPS-Check
[TPS]
19,97 TPS (30s)
>= 15 TPS
```

Line 3 shows the current 30-second average, using a decimal comma. Line 4 shows the server-wide threshold.

Leave lines 3 and 4 empty when creating the sign. Any numbers entered there are replaced by the display; they do not change the threshold. Standing signs and hanging signs are not supported for this circuit.

## Behaviour

- All TPS signs on a server share the same measurement and threshold. There are no individual TPS settings per sign.
- The output is binary: **strength 15 when ON**, otherwise **0**. Signal strength does not scale with TPS.
- The rolling window covers **30 real seconds**, rather than the last 600 ticks.
- After a server or plugin restart, output stays OFF for the first 30 seconds. Line 3 displays `--,-- TPS (30s)` during warmup.
- Display and output are reconciled approximately once per second. Processing many signs is spread over multiple ticks.
- Redstone cannot change while the server thread is completely stalled. Once ticking resumes, the pause is included in the measurement.
- The circuit only operates in loaded chunks; it never loads chunks itself.
- Removing or renaming a loaded TPS sign switches its existing output OFF.

The sign does not stop a machine by itself: your redstone wiring must actually use its enable signal.

## Server configuration

The shared threshold is configured in `plugins/PipesRemastered/tps-redstone.yml`:

```yaml
ThresholdTPS: 15.0
Sign:
  Title: 'TPS-Check'
  Average: '%tps% TPS (30s)'
  Warmup: '--,-- TPS (30s)'
  Threshold: '>= %threshold% TPS'
```

The measurement window is fixed at 30 seconds. Sign text is always rendered black; colour codes and formatting are stripped. Missing configuration entries are added automatically. Use `/pipe reload` to reload settings while preserving the existing measurement window.

The permission `pipesremastered.tps.create` allows players to create TPS signs and is enabled for players by default. Normal building and protection rules still apply.
