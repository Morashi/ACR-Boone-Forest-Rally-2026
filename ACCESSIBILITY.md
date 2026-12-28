# Accessibility Statement — 2026 Boone Forest Rally (Assetto Corsa Rally)

## Commitment

**2026 Boone Forest Rally** aims to provide clear, legible documentation and comfortable, readable in-game visual and audio cues across all 6 stages (12 Forward and Reverse drives) within the capabilities of **Assetto Corsa Rally**.

---

## Supported Environments

- **In-Game Stage Mod:** Assetto Corsa Rally (PC / Steam, Unreal Engine 5.6 IoStore `.pak` / `.ucas` / `.utoc` stage containers installed under `~mods`).
- **Repository & Documentation:** GitHub web interface, screen readers, keyboard navigation, and plain-text Markdown viewers (`README.md`, `CREDITS.md`, `ss*/CREDITS.md`, and issue templates use descriptive alt text, semantic headings, and plain-text fallback instructions).

---

## Stage & Pacenote Accessibility Measures

Within the custom stage assets and configurations produced by this project:

- **Audio & HUD Co-Driver Pacenote Clarity:**
  - All 12 Forward and Reverse drives are tuned to prevent overlapping or rushed co-driver speech (`<= 6` spoken tokens per compiled utterance, including linked distance calls) so audio and on-screen HUD pacenote icons remain distinct and readable before braking zones.
  - Fast setup corners leading `<= 22 m` into tight braking corners link forward (`Into` / `And`), and tight-corner triggers advance into straight braking zones to give extra reaction time.
- **Visual Contrast & Shadow Legibility:**
  - Stage sky, fog, and skylight settings are normalized across all 6 courses to eliminate harsh blue shadow tinting and preserve road-edge contrast under dense Daniel Boone National Forest canopy.
  - High-contrast menu maps, elevation profiles, location emblems (`logo.png`), and rally plates (`plate.png`) are included for stage selection legibility.
- **Descriptive Documentation:**
  - Repository images include descriptive `alt` attributes, installation steps avoid image-only instructions, and all stage tables provide text equivalents for surface types, distances, elevations, and landmarks.

---

## Known Limitations (Base Game Engine Boundaries)

Because this project is an additive stage mod rather than a standalone game executable, certain accessibility features are controlled by **Assetto Corsa Rally** itself rather than by stage files:

- **HUD Scaling, Colourblind Filters & Subtitle/Icon Styling:** Controlled by Assetto Corsa Rally's built-in UI, graphics, and co-driver HUD settings.
- **Controller Remapping, Force Feedback & Assist Options:** Configured through Assetto Corsa Rally's input and driving-assist menus.
- **Co-Driver Voice Synthesis & Language Packs:** Spoken voice clips and HUD symbols come from Assetto Corsa Rally's native co-driver audio/token system.

---

## Reporting Accessibility Barriers

If you encounter an accessibility barrier in our stages or documentation — such as hard-to-read road/verge contrast in specific lighting conditions, confusing or late co-driver calls, low-contrast menu graphics, or inaccessible Markdown/alt-text in this repository — please let us know:

1. Open an issue on GitHub using the **`accessibility`** label:
   - <https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/issues/new?labels=accessibility&template=stage_improvement.md&title=%5BAccessibility%5D+>
2. Include the stage name (`SS1`–`SS11`), direction (`Forward` or `Reverse`), approximate distance or documentation section, and a brief description of the barrier.

Feedback is reviewed promptly so improvements can be incorporated into future updates.
