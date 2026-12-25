# Hafezi Optics Lab

[Explore the interactive lab](https://pranshoo.github.io/hafezi-optics-lab/) · [Watch the 40-second film](https://pranshoo.github.io/hafezi-optics-lab/tour.mp4)

A 3D interpretation of two parallel Bluefors stations and the shared laser table between them.

The viewer opens in Fly mode with night lighting. The delayed Chameleon and OPO beams meet on the lower table and feed A. M² feeds B. The FemtoWHITE probe starts off. Switch it on in **Optical paths** or click the fiber head. Press **L** to switch lighting. Choose **A** or **B**, then click a laser head or pick an output from the menu. Each table output feeds one station at a time. Click the [HeNe or W lamp](https://pranshoo.github.io/hafezi-optics-lab/#hene) to insert its mirror on A. Click again to restore the incoming beam. [Both local sources stay mounted even with paired OPAs](https://pranshoo.github.io/hafezi-optics-lab/#opa-sources).

Open **Optical paths → Experiment** to change the setup.

- [Paired OPAs on A](https://pranshoo.github.io/hafezi-optics-lab/#opa) · The 751 nm arm passes the CBG and SLM. The 710 nm arm takes the delay. They meet at the [lower beam splitter](https://pranshoo.github.io/hafezi-optics-lab/#opa-bs) and enter one periscope.
- [Two pumps and one probe on A](https://pranshoo.github.io/hafezi-optics-lab/#femtowhite) or [on B](https://pranshoo.github.io/hafezi-optics-lab/#probe-b) · The OPO pickoff comes before the split between the delay and FemtoWHITE. The three branches recombine on the lower table.
- Select a branch color to trace it through the combined path. White marks the common beam when all branches are visible.

## Navigation

- Choose **Walk** (G) to explore the aisles at eye level. Move with **W A S D** or the joystick and drag to look around. Open the **floor map** (M) and click an aisle to jump there.
- Choose **Fly** (V) to move freely above and below the tables. Use **Q** and **E** for height. Hold **Shift** for speed or **Z** for precision.
- Scroll or pinch toward an optic to zoom in. Double-click or double-tap it to **Orbit**. Move with **W A S D** to leave the orbit.
- Use **Share this view** (chain icon) to copy a link with the camera position, optics, delay stages and lighting. Try [the aisle](https://pranshoo.github.io/hafezi-optics-lab/#walk), [the shared bench](https://pranshoo.github.io/hafezi-optics-lab/#lasers) or [the SLM at B](https://pranshoo.github.io/hafezi-optics-lab/#slm).
- Press **P** to switch sources and view the optical schematics or **N** for component names. Drag during the film to enter the live scene.

The scene illustrates the optical layout. The modeled dimensions, mount positions, internal stages and travel ranges are approximate. Colors indicate optical functions.

The viewer runs in a browser with WebGL 2. The night tour uses live 3D. With standard paths, labels off and the room lights on, Play tour loads the daylight film on demand. This repository contains the web distribution, including the [Three.js license](THREE-LICENSE.txt).
