# 🏠 Bhukampa-Ready Ghar — Earthquake-Safe Home Checker for Nepal

**Built by Prakash Saud — B.Arch. student at Far-Western University, Mahendranagar, Nepal**
🌐 Portfolio: https://www.saudprakash.com.np · 💼 LinkedIn: https://www.linkedin.com/in/prakashsaud

Describe your house — storeys, structure, roof, ground floor, shape, cracks, soil, seismic bands — and watch a live house elevation, a transparent earthquake-risk screening score, red-flag warnings, and a prioritized retrofit plan update as you answer. English / नेपाली toggle included.

> ⚠️ **Honest scope:** This is a homeowner **screening and awareness tool** based on general earthquake-safe construction principles. It is **not** a structural safety certification and cannot tell you your house is safe. Only a qualified structural engineer who inspects your house can do that. Cost bands are rough planning estimates, not quotations.

## Why this exists

After the 2015 Gorkha earthquake, Nepal learned the hard way which houses fall: open shop ground floors (soft storeys) under heavy walls, heavy RCC slab roofs on unreinforced stone/brick masonry, irregular shapes that twist, and masonry with no seismic bands tying the walls together. Homeowners in places like Mahendranagar and Darchula rarely get a plain-language way to look at their own house and ask "where are my weak points, and what do I fix first?" This tool is that first look — and it always points to a structural engineer for the real verdict.

It is deliberately different from my other projects: **Ghar Design Studio** generates new floor plans, **Suraksha Nepal** is a general disaster-preparedness kit, and **Bhukampa-Ready Ghar** screens the house you already live in.

## Features

- **Live visual house** — an SVG elevation that rebuilds itself as you answer: storeys stack, roof type changes, an open shop ground floor appears with shutters, cracks draw themselves, seismic bands show as green ties, the water tank gets anchor straps (or a ⚠️), slope/riverbank ground changes, and a mini plan-shape icon sits in the corner.
- **One-tap presets** — Mahendranagar 2-storey RCC home, Darchula stone-masonry home, old brick home with shop ground floor.
- **12 inputs** — storeys (1–5), structure type (RCC frame / brick / stone / mixed), roof type & weight, soft storey, plan shape, column/wall regularity, openings, age, visible cracks, soil & slope, seismic bands/tie beams, tank & parapet anchoring.
- **Transparent scoring, no black box** — start at 100; each weakness removes a share of the remaining score so weaknesses compound. Every factor's point deduction is listed with a bar. Grade A (Ready) to E (Very high risk), with interactions priced in: a heavy slab hurts far more on masonry than on an RCC frame, missing bands hurt masonry most, tall unreinforced masonry is penalized extra.
- **Red flags** — soft storey, heavy roof on weak walls, stone masonry without bands, irregular/twisting shape, structural cracks, unanchored tank/parapet, slope/riverbank site, 4+ storey masonry.
- **Prioritized retrofit plan** — *Do first / Do next / Engineer needed*, each item with plain-language detail and a rough NPR cost band (clearly labelled rough).
- **When to consult a structural engineer** — a concrete trigger list.
- **English / नेपाली (Devanagari) toggle** for the full UI, flags and plan.
- **Printable report** (print stylesheet → save as PDF) and **copy-summary** button for sharing with family, masons or an engineer.
- **Single self-contained `index.html`** — no external dependencies, works offline, mobile-first.

## How the scoring works

Each answer carries a weight = the share of the remaining score it removes (e.g. soft storey 22%, stone masonry 24%, diagonal cracks 18%, irregular plan 16%, unanchored tank/parapet up to 11%). Score = 100 × Π(1 − weight), rounded, clamped 1–100. Grades: **A ≥ 90, B 75–89, C 60–74, D 45–59, E < 45**.

Worked examples (the presets): regular 2-storey RCC with bands and anchored tank = **96 (A)**; 2-storey Darchula stone masonry, tile roof, slope, no bands = **37 (E)**; old 3-storey brick with open shop floor, heavy slab and diagonal cracks = **23 (E)**.

The weights are a screening heuristic reflecting well-known vulnerability patterns — they are **not** derived from a structural analysis of your house, and two houses with the same score can have very different real safety.

## Background & sources

- Seismic design in Nepal follows the **National Building Code, NBC 105 — *Seismic Design of Buildings in Nepal***, prepared by the Department of Urban Development and Building Construction (DUDBC); new designs need municipal building-permit (naksa pass) approval. Plain-language overview: https://amarnepal.com/topics/how-to-build-an-earthquake-resistant-house-in-nepal-nbc-105-guide
- DUDBC's homeowner guidebook, *Guidebook for Reconstruction of Earthquake Resistant Houses — Supporting Compliance with the National Building Code, Nepal* (June 2016), explains seismic bands, wall/roof detailing and house-owner checks: https://mitigation.eeri.org/wp-content/uploads/160622guidebook_houseowner_english.pdf

This tool intentionally cites no code clause numbers and does not reproduce code provisions — for design or retrofit decisions, use the official code and a licensed engineer.

## Honest limitations

- Screening only — no site visit, no material testing, no structural calculation, no soil investigation.
- Answers are self-reported; hidden defects (poor rebar detailing, weak concrete, bad foundations) cannot be seen by this tool.
- Cost bands are rough 2026 planning ranges for a typical house; real costs vary by size, materials and local rates.
- The model treats each factor generically; local seismic hazard, exact geometry and construction quality matter enormously in reality.

## Run it

Open `index.html` in any browser. That's it — no build step, no server, no internet needed.

## Roadmap

- Native inspection checklist mode (room-by-room walkthrough with photos)
- Photo damage log with crack-width reference and date stamps
- Municipality/engineer directory links for Sudurpashchim
- Printable Nepali one-page homeowner handout

## License

MIT — use it, share it, improve it. If it helps one family fix a soft storey or anchor a water tank before the next earthquake, it did its job.
