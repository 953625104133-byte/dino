# Dinosaur & Dragon Virtual Gallery

An A-Frame / WebXR virtual gallery containing the eight GLB models supplied for this project.

## Included creatures
- Dragon
- Apatosaurus
- Baryonyx
- Utahraptor
- Carnotaurus
- Ornithocheirus
- Spinosaurus
- Indoraptor

## Run in Visual Studio Code
1. Extract this ZIP.
2. Open the `dinosaur-virtual-gallery` folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.
5. Click a creature panel to show its model and play its sound.

A local web server is required; do not open `index.html` directly with `file://`.

## Controls
- Desktop: click a creature panel; use mouse drag to look around and WASD to move.
- VR: use a compatible WebXR browser/headset and the controller laser to select a creature.

## Audio note
No creature audio recordings were included with the uploaded models. The `audio/` folder therefore contains original, computer-generated creature-style sound effects, one for each model. They are not authentic dinosaur or dragon recordings.

## Model animation note
The uploaded Utahraptor, Ornithocheirus, and Indoraptor GLB files contain embedded animations. The other uploaded GLB files do not contain embedded animation tracks, so the gallery uses a slow display rotation for those models.

## Files
- `index.html` — A-Frame gallery and click interactions
- `models/` — all eight supplied GLB models
- `audio/` — eight generated sound effects
