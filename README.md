# MathClavier

A web-based LaTeX mathematical expression composer, interactive formula calculator, and high-resolution image exporter conceptualized, designed, and created by **Frank Berrocal**.

## Features

- **Live LaTeX Viewport (`KaTeX`)**: Renders mathematical expressions in real time and automatically scales down wide formulas to stay cleanly within the viewport.
- **Categorized Mathematical Keypad**: Horizontally scrollable symbol tabs organized into 8 categories:
  - **Algebra**: Basic operators, powers (`x²`, `xⁿ`), subscripts (`xₙ`), square and nth roots (`√x`, `ⁿ√x`), fractions (`a/b`), parentheses, `\text{ }`, logarithms (`log`, `ln`), `±`, `≈`.
  - **MicroEconomics**: `P`, `Q`, `TC`, `MC`, `TR`, `MR`, `π` (Profit), `ε` (Elasticity), `U`, `MRS`, `MRT`, `L`, `K`, `ATC`, `AVC`, `AFC`.
  - **Trigonometry**: `sin`, `cos`, `tan`, `θ`, `π`, `rad`.
  - **Calculus**: `∫`, `∂`, `∇`, `∞`, `lim`.
  - **Statistics**: `μ`, `σ`, `x̄`, `Σ`, `P(A)`, `n!`, `σ²`, `λ`, `χ²`.
  - **Set Operations**: `∈`, `∉`, `⊂`, `∪`, `∩`, `∅`, `∀`, `∃`, complements (`Aᶜ`, `A'`), `U`, `∖`, `⊆`, `( )`.
  - **Greek**: Lowercase Greek alphabet (`α` through `ω`) plus `Δ`, `Σ`, `Ω`.
  - **Variables**: Common variables (`a`, `b`, `c`, `x`, `y`, `z`).
- **Guided Input & Assisted Bracket Closure**:
  - Inserts symbols at the active cursor position inside the **LaTeX Code Editor**.
  - Tracks nested multi-part expressions (fractions, roots, powers, subscripts, integral/sum limits, text blocks, parentheses, `log`, and `ln`) and counts unclosed `{ }` and `\left( \right)` pairs.
  - Displays a **Close Expression Part (`}`)** button and live status indicator until all open parts are closed, along with **Undo** and **Clear All** support.
- **Numeric & Operator Panel**: Calculator-style sidebar (`0–9`, `.`, `/`, `×`, `−`, `+`, `=`, `BACKSPACE`, `CLEAR ALL`, and `⍰` for unknown variables) that routes input to either the LaTeX editor or the focused calculator variable field.
- **Formula Calculation & Unknown Solver (`mathjs`)**:
  - Automatically detects variables (including multi-character symbols like `TC` or `MR`) from the LaTeX expression while ignoring `\text{...}` labels and math functions.
  - Evaluates numeric expressions, verifies equation balance (`LHS = RHS`), or solves for a single unknown variable marked with `?` (using direct evaluation or numerical bisection root-finding).
  - Displays step-by-step substitution and resolution details alongside contextual error messages.
- **High-Resolution JPG Export**: Captures the Composer Viewport—including the rendered formula, active variable values, and calculated result—as a 4× pixel-ratio `.jpg` file.
- **Privacy First**: Runs locally in the browser without storing user formulas or data on a server.

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 6, Tailwind CSS v4
- **Math & Rendering**: KaTeX, Math.js
- **UI & Export**: `lucide-react`, `motion`, `html-to-image`, `canvas-confetti`
- **Server**: Express 4 (`server.ts`) with Vite middleware in development and static file serving in production

## Project Structure

```text
.
├── index.html                                  # HTML entry point & optional Google Tag script
├── server.ts                                   # Express server (port 3000) & /api/v1/health endpoint
├── .env.example                                # Environment variable template
├── src/
│   ├── main.tsx                                # React entry point
│   ├── App.tsx                                 # Main workspace, guided bracket state, numeric panel, JPG export
│   ├── constants.ts                            # Symbol catalog & legal/disclaimer text
│   ├── index.css                               # Tailwind v4 & custom utility classes
│   └── components/
│       ├── calculator/FormulaCalculator.tsx    # Variable extraction, evaluation & unknown solver
│       ├── display/formula-display.tsx         # KaTeX renderer with auto-scaling & result overlay
│       ├── keyboard/keypad.tsx                 # Scrollable categorized symbol keypad
│       ├── common/header.tsx                   # Application header
│       ├── common/footer.tsx                   # Application footer
│       └── layout/disclaimer.tsx               # License & GDPR privacy disclaimer
```

## Getting Started

### Prerequisites

- Node.js (v18 or later recommended)
- npm

### Installation

```bash
npm install
```

### Environment Variables

Copy `.env.example` to `.env` if you want to enable Google Analytics (`gtag.js`):

```env
VITE_GOOGLE_TAG=G-XXXXXXXXXX
```

### Development

Starts the Express + Vite development server on `http://localhost:3000`:

```bash
npm run dev
```

### Production Build & Run

```bash
npm run build
NODE_ENV=production npm start
```

### Additional Scripts

- `npm run lint` — Runs TypeScript type-checking (`tsc --noEmit`).
- `npm run clean` — Removes the `dist/` build directory.

## API Endpoints

- `GET /api/v1/health` — Returns `{ "status": "ok", "version": "v1", "app": "MathClavier" }`.

## License

MIT License — Conceptualized, designed, and created by **Frank Berrocal** (2026).
