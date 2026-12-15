<h1 align="center">Site Director</h1>

<p align="center"><strong>Your agent gets an art director.</strong></p>

<p align="center">
  <a href="assets/site-director-launch-16x9.mp4"><img src="assets/demo.gif" alt="Site Director: a cursor-reactive headline, one hero restyled through 10 art directions, an interview turning into a creative brief, and a live 3D demo" width="100%"></a>
  <br><sub>Click for the 30-second video · <a href="https://mdashfaqh14.github.io/site-director/">Live website</a> · made by <a href="https://x.com/mdashfaqh07">@mdashfaqh07</a></sub>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-ff3b00">
  <img alt="Works with Claude Code, Codex, Cursor" src="https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor-0b0b0b">
  <img alt="GSAP, Lenis, Three.js" src="https://img.shields.io/badge/stack-GSAP%20%C2%B7%20Lenis%20%C2%B7%20Three.js-f4f4f0">
</p>

Site Director is an open-source skill that gives Claude Code, Codex, Cursor and any `SKILL.md` agent a design studio's process: it interviews you, writes a creative brief, builds with tested motion and 3D recipes, and checks its own work before it calls the site done.

## Install

**Claude Code** (one line each, inside Claude Code):

```text
/plugin marketplace add mdashfaqh14/site-director
/plugin install site-director@site-director
```

**Any agent** (Claude Code, Codex, Cursor and others), with the skills CLI:

```bash
npx skills add mdashfaqh14/site-director
```

<details>
<summary>Or clone it yourself</summary>

```bash
git clone https://github.com/mdashfaqh14/site-director .claude/skills/site-director
```
</details>

## Try it in 3 steps

1. Ask your agent: **"Use site-director to build a website for my pottery studio."**
2. Answer four quick questions about feeling, personality, assets and ambition.
3. Approve the creative brief. The agent builds the site, runs the quality gate, and records the design so the next site comes out different.

## Why not just ask your agent?

Ask a plain agent for a website and you get the page everyone gets: a purple gradient, three cards, fade-up on everything. Site Director changes the process, not just the prompt:

1. **It interviews you** with a few sharp questions instead of guessing.
2. **It writes a creative brief** with one art direction, one hero concept and one *signature moment* people will remember.
3. **It builds** with a tested recipe library: line reveals, clip-path wipes, pinned chapters, horizontal scroll, scroll-scrubbed video, magnetic cursors, preloaders, shader backgrounds and Three.js heroes. Every recipe respects reduced motion and touch devices.
4. **It checks its own work** against an anti-slop, craft, performance and accessibility quality gate.
5. **It never repeats itself:** every site's fingerprint is recorded, and the next one must be meaningfully different.

### How it compares

| | Site Director | [unslop](https://github.com/heydamir/unslop) | [GSAP skills](https://github.com/greensock/gsap-skills) |
|---|---|---|---|
| Main job | Plans and builds a new site from a brief | Audits and restyles UI you already have | Teaches the agent the GSAP API |
| Interview and creative brief | Yes | Sets a direction from your product | No |
| Art directions | 10 complete design languages | One direction per product | No |
| Motion and 3D recipes | Tested library (GSAP, Lenis, Three.js) | No | GSAP API guidance |
| Memory of past designs | Yes, so sites don't repeat | No | No |

They work well together: unslop for an app you already have, GSAP skills for API detail, Site Director when you start a site from zero.

## Gallery

Five demo sites, each built by following the skill. Same tool, five different results:

| Demo | Direction | Signature moment |
|---|---|---|
| **[Tidewright](https://mdashfaqh14.github.io/tidewright/)**, writers' residency ([repo](https://github.com/mdashfaqh14/tidewright)) | Organic Warm, illustrated, with sound | a dotted rain cloud and a cursor-following lamp beam written in tiny letters |
| **[KALK Studio](https://mdashfaqh14.github.io/kalk-studio/)**, design studio ([repo](https://github.com/mdashfaqh14/kalk-studio)) | Brutalist Raw | a wall of code-designed posters you can grab, throw and stack |
| **[Aurel](https://mdashfaqh14.github.io/site-director/examples/aurel-cinematic-3d/)**, fragrance house | Cinematic Luxury + 3D | a liquid-gold sculpture turns in front of a giant title |
| **[Tracewell](https://mdashfaqh14.github.io/site-director/examples/tracewell-dark-signal/)**, developer tool | Dark Signal | an agent session replays and its false "fixed" claim gets caught |
| **[Nordform](https://mdashfaqh14.github.io/site-director/examples/nordform-swiss/)**, architecture studio | Swiss Precision | a project index where a composition follows the cursor |

<p align="center"><a href="https://mdashfaqh14.github.io/tidewright/"><img src="assets/tidewright.gif" alt="Tidewright demo: a lighthouse at night; its beam and a rain cloud are written in tiny letters" width="100%"></a></p>

Each demo has its `BRIEF.md` next to it, and `examples/.site-director/history.json` shows the anti-repetition fingerprints. The [project website](https://mdashfaqh14.github.io/site-director/) was built with Site Director too (direction: Kinetic Type); its signature moment restyles one hero live through all 10 art directions.

## How it works

**10 art directions:** Swiss Precision · Cinematic Luxury · Dark Signal · Editorial Serif · Immersive Spatial · Kinetic Type · Soft Tech Minimal · Brutalist Raw · Retro-Futurist Terminal · Organic Warm. Each is a complete design language: free font pairings, colour rules, grid, motion personality, 3D usage, signature moves, and a list of things it forbids.

**Built on data, not vibes:** award-winning sites from Awwwards, Godly, Dark.design, Land-book and MaxiBestOf were opened in a real browser and measured: libraries, type scales and letter-spacing, colour restraint, masking, blending and pacing. See [`knowledge/reference-analysis.md`](knowledge/reference-analysis.md).

**What's in the repo:**

- `SKILL.md`: the workflow the agent follows.
- `knowledge/`: the interview, the 10 art directions and the reference analysis.
- `recipes/`: the tested motion and 3D library.
- `examples/`: demo sites with their briefs.

## Principles

- Learn from references; never copy them.
- One signature moment per site.
- Motion must respect `prefers-reduced-motion`.
- Premium means restraint, not more effects.

## Roadmap

v1.0 is out (see [CHANGELOG](CHANGELOG.md)). Next: a visual quality gate that records the agent's own scroll animations and fixes jank, Framer-level interaction patterns, a Next.js starter, and more art directions.

Built something with Site Director? Open an issue with the link and it may join the gallery.

## License

MIT
