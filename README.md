# DSA Roadmap

An interactive single-page app for working through the [NeetCode roadmap](https://neetcode.io/roadmap) one pattern at a time. Tracks your progress locally, surfaces a quick pattern refresher per topic, and links straight out to LeetCode.

![Stack: Vanilla JS + Vite](https://img.shields.io/badge/stack-vanilla%20js%20%2B%20vite-58a6ff)

## What's in it

- **12 patterns in order** — Arrays & Hashing → Two Pointers → Sliding Window → Stack → Binary Search → Linked List → Trees → Tries → Heap → Backtracking → Graphs → 1D DP
- **Problems sorted Easy → Medium → Hard** within each pattern, so you naturally ramp up
- **Pattern refresher card** on every topic — when to recognize the pattern, the canonical Python template, and the key insight
- **One-click LeetCode links** for every problem
- **Progress tracking** persisted in `localStorage` (no backend, no signup)
- **Sidebar progress bars** per topic + a global progress bar in the header

## Quick start

```bash
git clone https://github.com/marcohope/DSA-Roadmap.git
cd DSA-Roadmap
npm install
npm run dev
```

Then open <http://localhost:5173>.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload |
| `npm run build` | Build a static production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |

## How to use

1. **Pick a topic** from the left sidebar — they're listed in the order you should learn them.
2. **Open the Pattern Refresher** at the top of the topic page to see when to recognize the pattern, the canonical code template, and the key insight.
3. **Start with Easy problems**, click "Solve →" to open the problem on LeetCode.
4. **Check off problems** as you finish them — the circle on the left of each row.
5. Your progress is saved in your browser. Topic and global progress bars update as you go.

## Pairing with the Claude Code coach

The roadmap pairs with the DSA coach prompt template at the top of this project. After you check a problem on the roadmap, paste the template into Claude Code with the topic and difficulty filled in, and run a coaching session: pattern refresher → practice problem → review your code → follow-up variations.

## Tech notes

- Pure vanilla HTML / CSS / JS — no framework, no router, no state library.
- Served by Vite for fast iteration (`npm run dev`) and a one-command static build (`npm run build`).
- Problem data lives inline in [`index.html`](./index.html); add or reorder problems by editing the `TOPICS` array.

## Roadmap (the project, not the patterns)

- [ ] Spaced-repetition prompts for problems you marked done >2 weeks ago
- [ ] Export / import progress as JSON
- [ ] Dark / light theme toggle
- [ ] Keyboard navigation (j/k between problems, x to toggle done)

PRs welcome.

## License

MIT
