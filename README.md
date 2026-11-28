# Animator + Trace Walk

An in-browser animator for program-generated drawings, written in
[Gleam](https://gleam.run). You write a small `draw` function, and the app
animates the lines it returns, live, as you type. On top of that sits
**Trace Walk**, a memory game: watch a drawing animate, see it vanish, then
trace it from memory in a single stroke and get a score out of 100.

**▶ Play it live: [aarusharya1.github.io/animator](https://aarusharya1.github.io/animator/)**

No install needed. Open the link, click **Choose a Level**, and start
tracing. Or write your own drawing in the editor and press **Play Trace
Walk**.

Built as a project for UC Berkeley's CS 61A.

## Features

### The animator

- **A live code editor.** The CodeMirror editor has Gleam syntax highlighting,
  and the drawing re-renders on every keystroke.
- **Its own interpreter.** Draw functions are written in a subset of Gleam,
  which the app parses (with [glance](https://hex.pm/packages/glance)) and
  evaluates in the browser. Errors are reported with line numbers.
- **Animated paths.** Each line has its own start and end time, so drawings
  build up over time.
- **Controls.** A shape slider is passed to `draw` as `shape_slider`, and a
  speed slider plays the animation faster, slower, or backward. There are
  also play/pause and restart buttons.
- **A drawing library.** You can create, name, and switch between drawings,
  and everything is saved in your browser's `localStorage`.

### Trace Walk

1. **Watch closely.** Your drawing (or a ready-made level) animates from the
   start. The editor and controls lock so the target can't change.
2. **It vanishes.** The finished drawing stays up for a moment, then fades
   out.
3. **Your turn.** Press and drag to trace it from memory, in one continuous
   stroke. Your trail shows as glowing violet footsteps, and letting go ends
   the attempt.
4. **The reveal.** The real drawing reappears on top of your trail, and your
   score counts up to its final value, with a verdict and your best score.

**Levels.** If you'd rather not write code, the *Choose a Level* menu has
four levels. Each one opens its source in the editor, so you can see how the
shape is made:

| Level          | Shape                                   |
| -------------- | --------------------------------------- |
| Easy           | Square                                  |
| Medium         | Five-pointed star                       |
| Hard           | Square spiral                           |
| Extremely Hard | Recursive fractal tree (31 branches)    |

**Scoring.** The target's lines and your trail are both sampled into evenly
spaced points, in the canvas's 1000-unit world coordinates.

- **Coverage** is how much of the drawing lies near your trail.
- **Precision** is how much of your trail lies near the drawing.

Points within a tolerance get full credit, and the credit fades to zero at
three times the tolerance. The score is the harmonic mean of coverage and
precision, so both must be high. It is also reduced if your trail is more
than twice as long as the drawing, so random scribbling scores near 0. Best
scores are saved for each drawing.

The game uses the animator's dark navy and gold look, and a raven emblem
whose eye changes with each phase of the round.

## Running it locally

The [live version](https://aarusharya1.github.io/animator/) is the easiest way
to try the app. To run or change it yourself, you'll need [Gleam](https://gleam.run/getting-started/installing/) 1.14 or
later and [Node.js](https://nodejs.org).

```sh
gleam dev          # serve the app at http://localhost:8000, rebuilding on changes
gleam dev 8001     # ...or on another port
gleam dev publish  # put the files to deploy in public/
gleam test         # run the tests
```

The editor loads CodeMirror from a CDN, so it needs a network connection the
first time it opens.

### Deploying to GitHub Pages

The live site is a static build hosted on GitHub Pages. To publish your own
copy, run `gleam dev publish` and serve the files it puts in `public/` from
your repository's Pages site. For example, push them to the branch or folder
that Pages is set to deploy from. Your drawings and best scores are kept in
each visitor's own browser, so the site needs no server.

## Writing a drawing

Every program defines `draw`, which takes the shape slider's value (0 to 100)
and returns a list of paths:

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  fan(30, Point(-200, -200))
}

fn fan(n: Int, start: Point) -> List(Path) {
  case n > 0 {
    True -> [Path(Line(start, Point(n * 10, 200)), 0, 30, 3), ..fan(n - 1, start)]
    False -> []
  }
}
```

| Built-in                                            | Meaning                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------- |
| `Point(x, y)`                                       | A point. (0, 0) is the centre, x and y run from -500 to 500, and y grows downward. |
| `Line(start, end)`                                  | A straight line.                                                              |
| `Path(shape, start, end, thickness)`                | Draws `shape` between times `start` and `end`, in tenths of a second.         |
| `random(min, max)`                                  | A random integer in `[min, max)`.                                             |
| `abs(n)`                                            | Absolute value.                                                               |
| `list.map`, `list.filter`, `list.append`, `list.length`, `list.flatten` | The usual list functions.                         |

Integer arithmetic, comparisons, `&&` / `||`, `let`, `case` (including list
patterns like `[a, b, ..rest]`), anonymous functions, and recursion all work.

## Project layout

```
src/
  app.gleam         The Lustre app: model, update, and view (including Trace Walk's UI)
  parser.gleam      Converts glance's syntax tree into the interpreter's expressions
  evaluator.gleam   The interpreter
  builtins.gleam    Built-in functions and constructors
  drawing.gleam     Runs draw and checks that its result is a list of paths
  render.gleam      Bridge to the canvas renderer
  canvas.mjs        The requestAnimationFrame loop that draws paths on the canvas
  trace.gleam       Trace Walk: scoring, best scores, and stroke-capture bindings
  trace_ffi.mjs     Trace Walk: pointer capture, trail drawing, and timers
  levels.gleam      Trace Walk's four levels
  editor.gleam      The CodeMirror editor panel
  data.gleam        The drawing library saved in localStorage
animator.css        All styling
index.html          The page that loads the app
```

Built with [Lustre](https://hex.pm/packages/lustre) for the UI and
[glance](https://hex.pm/packages/glance) for parsing.

## Credits

- The project framework and the animator's design come from CS 61A at UC
  Berkeley.
- Trace Walk's gameplay was inspired by the trace-walking challenges in
  *Super Mario Odyssey*. All of its artwork, levels, and code are original.
