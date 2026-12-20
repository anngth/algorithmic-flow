# Algorithmic Flow

## Prompt: **“The Magnetic Grid” – A Hypnotic Algorithmic Portfolio**

**Goal**
Build a single-page personal portfolio that feels **purely algorithmic** — no images, no illustrations, no flashy colors.
The entire experience is driven by **mathematics, motion, and interaction**, designed for people who love algorithms and systems thinking.

---

### Core Concept

The website background is a **dense, perfectly aligned grid** made of hundreds (or thousands) of tiny elements:

* Either short horizontal dashes `—` or minimal dots `.`
* Even spacing, strict geometry, visually calm at rest

All **content (text)** floats above this grid, remaining readable while the grid acts as a living, reactive system.

---

### Interactive Behaviors (Key Feature)

#### 1. Magnetic Cursor Field

* As the user moves the mouse, all grid elements within a certain radius **rotate and align toward the cursor**.
* Each dash behaves like a tiny iron filing being attracted by a magnet.
* Rotation angle is calculated using **`atan2`** for precise vector-based direction.
* The effect should feel smooth, subtle, and physically believable.

#### 2. Click Shockwave

* On mouse click, emit a **radial impulse** from the cursor position.
* Grid elements briefly:

  * Spin or oscillate
  * Break alignment
  * Then slowly settle back into their original orientation
* The motion should resemble a **wave of energy propagating through a field**.

#### 3. Morphing Grid (Projects Section)

* When scrolling into the **“Projects”** section:

  * Grid elements animate and reposition themselves
  * They **reassemble into meaningful shapes**, such as:

    * A logo
    * The project name
    * Large typographic letters
* After the animation, the grid smoothly returns to its default state.

---

### Visual Tone

* Ultra-minimal
* High-tech
* Hypnotic
* Feels like watching a **live mathematical simulation**

No gradients, no illustrations — just structure, motion, and logic.

---

### Technology Preferences

* Vanilla JavaScript (preferred)
* Angle calculations using vector math (`atan2`)
* Canvas API **or** DOM-based grid with transform animations
* Focus on performance and smooth motion (requestAnimationFrame)

---

## Variant: **“The ASCII Ripple” – Code as Matter**

A thematic variation using **programming symbols instead of abstract shapes**.

---

### Visual Style

* Background: pure black
* Foreground: dimmed gray ASCII characters
  Example character set:

```
+, <, >, /, \, 0, 1, {, }, [, ], =
```

* Perfect grid alignment, terminal-like precision

---

### Interaction Mechanics

#### 1. Cursor Ripple

* When hovering:

  * Characters do **not rotate**
  * Instead, they:

    * Increase brightness
    * Become bold or glow
    * Shift to a **neon green / cyan highlight**
* The highlight propagates outward as a **ripple wave**, like water disturbed by a drop.

#### 2. Decoding Effect

* When scrolling to a project title:

  * Random ASCII characters in that area **rearrange and “decode”**
  * They morph into readable text (e.g., project names or tech keywords)
* Example:

```
10</>1  →  R E A C T
```

---

### Emotional Impact

* Feels like a **Matrix / hacker interface**
* Cold, precise, intelligent
* Makes the visitor feel like they’re observing a **live system**, not a static website

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/d46fbb2c-e25f-400d-aa22-872cd619ccfb).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
