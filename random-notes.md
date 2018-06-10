- Programming in raw gcode vs. correct-by-construction
- Some kind of syntax tree with validation, execution, profiling - raw gcode leaves as an option
- instaparse or equivalent for typing
- paper.js 
- see also: JSX
- Ruby syntax - or Tidal-like pipelining
- Acrylic painting metaphors - working in 3D
- Timelines for printing - easing functions - automation
- Python - timing source
- Browser
- Live code the visuals via React or Vue
- Graham Wakefield: PEG: ratheer like BNF
- JS.js, acorn JS
- CNC js: previsualise gcode

## What goes in

- JS as live coding language
- A N other high-level scripting language
- gcode
- Any combi of the above
- Reference to custom functions - APIs for extension, embedding etc.
- Feedback from printer server and other clients

## What comes out

- gcode (scheduled)
- browser DOM updates

## What lives inside

- Some universal AST for printer driving, with embedded gcode

## TO DO

- Look at particular parser generators - spike tests
- Look at gcode generation - spike tests
- Look at github pages - for main liveprinter.github.io
