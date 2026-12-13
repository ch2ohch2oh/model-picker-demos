# model-picker-demos

Hand-built recreations of two AI model-picker components, each one a single dependency-free HTML file:

| Demo | File | What it is |
|---|---|---|
| **Effort picker** | [`codex-mode-selector.html`](codex-mode-selector.html) | A model + reasoning-effort slider in a sidebar chat panel, with Fast mode and a rocket-launch animation for the top "Ultra" level |
| **Model selector** | [`index.html`](index.html) | A ChatGPT-style model dropdown (Auto / Instant / Thinking / Pro) with a celebratory animation when Pro is picked |

Open either file in a browser. There's no build step or server.

## Reference recording

This is the original component the effort picker is modeled on, recorded in VS Code:

![Recording of the reference effort picker](reference/codex-picker-recording.gif)

Full-quality video: [`reference/codex-picker-recording.mov`](reference/codex-picker-recording.mov)

## Effort picker

- **Popover:** a pill in the composer opens a popover with the current effort level, the model name, and a six-stop slider (Light, Medium, High, Extra High, Max, Ultra).
- **Slider:** you can click, drag, or use the arrow keys. A blue fill tracks the knob, and the knob eases into each stop without overshooting.
- **Fast mode:** the lightning button turns on Fast mode. The stop dots inside the fill slide away and particles stream out from behind the knob.
- **Ultra:** this level gets the full launch sequence:
  1. The knob charges up. Its glow builds, it rumbles, and energy motes are pulled in.
  2. A small rocket lifts off out of the popover, trailing exhaust and smoke. Hyperspace streaks fill the track, and a purple burst and shockwave rings go off.
  3. The track sweeps to an indigo-to-violet gradient and the particles rush. The subtitle briefly shows a usage warning.
- **Theme:** light and dark themes follow the system setting, and the **Theme** button can force either one.
- **Demo:** **▶ Play demo** runs a scripted tour: it steps through every level, turns on Fast mode, then lands on Ultra. Touching the picker hands control back to you.
- **Reduced motion:** the animations are skipped when the system's reduce-motion setting is on.

Colors and timings were sampled from the reference recording. The effects are drawn on a full-page canvas overlay, so they never shift the layout.

## Notes

This is an unofficial fan recreation for learning and demonstration. It is not affiliated with or endorsed by OpenAI. All code and artwork, including the rocket, are original. No code from the original product is included. Product and model names are used only to describe what the demos imitate.
