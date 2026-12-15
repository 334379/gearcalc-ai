# GearCalc AI

A single-file gear design tool for mechanical engineering students and makers — built for the Merry Shipmas hackathon (Open build + Shelled AI power-up).

**Live demo:** https://334379.github.io/gearcalc-ai/

**What it does**

- **Gear Calculator** — module, teeth, face width, pressure angle, speed and torque in; pitch/tip/root/base diameters, whole depth, circular pitch, rack travel per revolution, pitch-line velocity, tangential & radial force out, with undercut, face-width, velocity and contact-ratio warnings.
- **Gear Pair Designer** — center distance, ratio, output speed/torque, transverse contact ratio εα, and a live SVG meshing animation drawn to scale.
- **Saved Designs** — save designs to localStorage and compare any two side by side.
- **AI Explain panel** — plain-language explanation of your numbers. Answers run through a small Cloudflare Worker proxy that keeps the API key server-side and falls back across several free OpenRouter models, with a built-in offline explainer as the last fallback, so the panel never stays blank.

Standard involute geometry (ha* = 1, c* = 0.25). Verify critical designs per ISO 6336 / GB/T 3480.

Open `index.html` in any browser — no build step, no dependencies.
