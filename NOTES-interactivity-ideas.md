# Site review — extra animation & interactivity ideas

Notes from a walk-through of the whole site (chemistry 34, physics 11, biology 18 topic pages + 3 maps + home + progress) on 2026-07-05, right after Biology L3 shipped. Grouped by effort. Nothing here is committed — it's a menu to pick from.

## A. Quick wins (site-wide, small effort, high polish)

1. **Animate the dependency edges on the three map pages.** Right now `chemistry/physics/biology` draw the "learn this first" lines as flat grey curves. On node hover: light up the upstream prerequisite path (animated dashed flow toward the hovered node) and dim unrelated nodes. Turns a static graph into a "what do I need first?" tool. — *map pages*
2. **Progress page: make the numbers move.** Count-up animation on the stats, an animated ring/donut per subject (chem/phys/bio % complete) instead of one flat bar, and a "recently visited / continue where you left off" strip. The data already exists in `progress-store.js`. — *progress.html*
3. **Completion micro-animation on map nodes.** When you finish a topic, the node's ✓ could stamp in (pop + settle) on next map visit. Small reward loop on top of the tracking that's already wired.
4. **Homepage wallmark motion.** The periodic-dragon hero is blocked on art, but the faded periodic-table background could get a slow, subtle element-highlight sweep so the hero isn't dead while we wait for the dragon PNG.
5. **Respect `prefers-reduced-motion` everywhere.** Many pages run always-on `setInterval`/canvas loops (bioenergetics bubbles, ecology cycles, electrolysis, orbits…). Add a global pause + manual-step affordance for reduced-motion users. Accessibility + laptop battery. (Pair with an IntersectionObserver to pause sims that scroll off-screen.)

## B. Per-page standouts (medium effort — add interactivity to pages that are currently "click to read")

### Biology
- **cells** — organelles are click-to-inspect but the cell is static. Add a "cell at work" toggle: mitochondria pulse, ribosomes travel the ER, cytoplasm streams; plus a drag-the-label quiz (animal vs plant).
- **genetics** — the Punnett square is a static calculator. Animate the allele shuffle (parent alleles split and drop into the grid), and add a "breed across generations" mode that shows the 3:1 ratio emerging from real simulated offspring counts. A dihybrid (two-trait) cross is the natural L4 step-up.
- **classification** — the dichotomous-key game is good; the long-flagged **zoomable taxonomy tree** (two-organism path + common-ancestor highlight) is the obvious next interactive.
- **food-webs** — removal ripple works; add pulsing energy-flow along the arrows and a population slider that propagates through the web.
- **reproduction** — animate the pollen tube growing down the style in the pollination stepper.
- **digestion** — overlay per-organ pH/enzyme state that animates as the bolus travels; a villus absorption zoom.

### Chemistry
- **word-equations / bonding** — a shared "reaction animator": reactant molecules drift, collide, and visibly rearrange atoms into products (currently equations are built but not enacted). Bonding could *play* the electron transfer/sharing as a sequence rather than a static frame.
- **periodic-trends** — bars jump instantly when you switch property; animate the transition and add hover tooltips with the real value.
- **periodic-table** — already rich; a small win is animating the electron shells filling when you move across a period.

### Physics (mostly already canvas-animated — these are upgrades)
- **sound** — add **mic input via the Web Audio API** so learners see their own voice on the oscilloscope. Probably the single highest-delight addition on the site.
- **electricity** — drag-to-build circuits (components onto a board) instead of preset modes. Bigger, but the sim engine is already there.
- **space / light-waves** — make the presets draggable: launch an orbit by setting mass+velocity; drag the mirror/object for reflection & refraction.

## C. Bigger builds (flagged, not committed — worth a conversation)

1. **Lab notebook / results capture.** Sims produce real results (your quadrat estimate, your Punnett cross, your enzyme optimum, your titration). A shared "notebook" that saves and lets learners compare runs would connect the progress system to actual work, not just page visits.
2. **End-of-topic 3-question checks** feeding completion + the progress %. Only periodic-table and a few biology pages have quizzes today; a reusable check engine would make "completed" mean "understood".
3. **Scrollytelling pieces** for a couple of narrative topics (evolution over deep time; the carbon cycle) — timeline-driven, scroll-scrubbed animation rather than a single interactive.

## D. Consistency observations (not animation, but noticed on the pass)
- The three subject maps share a visual system but each re-implements the graph layout in its own logic class. If we touch them for idea A1, consider extracting the map into one shared component.
- Sim loop patterns vary (some `setInterval`, some rAF). Standardising on one pausable loop helper would make the reduced-motion/off-screen work in A5 a one-place change.
