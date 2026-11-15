# ChromaKit — Curated Color Combinations, 5 Showcase Pages & AI Agent Skill

> Machine-readable color combinations, 5 production web page templates, 60-30-10 role allocation rules, UI unslop directives, and background recipes built for **human developers** and **AI coding agents** (Claude Code, Cursor, Windsurf, AI Studio).

## Live Showcase

**Production:** [chromakit-showcase.vercel.app](https://chromakit-showcase.vercel.app)

Full-page desktop screenshots (1440 px wide) are checked into [`screenshots/`](screenshots/):

- [Showcase gallery](screenshots/gallery.png)
- [Leica & Mono hardware](screenshots/leica-mono.png)
- [Guardbase AI security](screenshots/guardbase-security.png)
- [Motto electric mobility](screenshots/motto-mobility.png)
- [Olipop botanical beverage](screenshots/olipop-beverage.png)
- [Kontour & Arca lighting](screenshots/kontour-lighting.png)

![ChromaKit showcase gallery](screenshots/gallery.png)

## AI agent instruction discovery

`SKILL.md` is the canonical source for shared design instructions. Run `npm run sync-rules` after editing it to regenerate the maintained agent files. Discovery varies by tool; ChromaKit does not claim that every agent automatically reads every file.

| File | Intended use / discovery |
| --- | --- |
| `AGENTS.md` | Generic repository guidance for agents that support this convention. |
| `.agents/skills/chromakit/SKILL.md` | Reusable skill file for agents that load skills from `.agents/skills/`. |
| `CLAUDE.md` | Claude Code project instructions. |
| `.cursor/rules/chromakit.mdc` | Cursor project rule with MDC frontmatter. |
| `.cursorrules` | Legacy Cursor rules compatibility; kept synchronized. |
| `.devin/README.md` | Manual Devin reference only; no automatic discovery is claimed. |

These files are generated from the same skill content; existing Claude and Cursor files remain supported.

The five public HTML showcases take their palette mapping from `src/data/showcasePages.ts` and their colors from `src/data/palettes.ts`. After changing a canonical palette or its page mapping, run `npm run sync-showcases`; run `npm run check-generated` to verify both showcase and agent-rule outputs.

## Local validation

Run `npm run build`, `npm run typecheck` (strict TypeScript), `npm run lint` (source hygiene checks), `npm test`, and `npm run check-generated` before publishing changes.

---

## Included 5 Showcase Web Pages

1. [**Leica & Mono hardware**](https://chromakit-showcase.vercel.app/01-leica-mono-hardware.html) (`public/pages/01-leica-mono-hardware.html`): Precision optical & audio flagship (*Ice Blue `#D5E5F0` · Midnight Ink `#081D2B` · Vermilion `#EE4222`*)
2. [**Guardbase AI security**](https://chromakit-showcase.vercel.app/02-guardbase-ai-security.html) (`public/pages/02-guardbase-ai-security.html`): AI security console (*Paper White `#FFFFFF` · Ink Black `#0B0B0B` · Cornflower Blue `#5482FF`*)
3. [**Motto electric mobility**](https://chromakit-showcase.vercel.app/03-motto-electric-mobility.html) (`public/pages/03-motto-electric-mobility.html`): Urban electric cruiser (*Almond Cream `#F3ECC8` · Petrol Teal `#0D5258` · Electric Violet `#A862F7`*)
4. [**Olipop botanical beverage**](https://chromakit-showcase.vercel.app/04-olipop-zest-beverage.html) (`public/pages/04-olipop-zest-beverage.html`): Botanical beverage storefront (*Lemon Yellow `#F4E452` · Cobalt Blue `#0D32B8` · Hot Pink `#FF318C`*)
5. [**Kontour & Arca lighting**](https://chromakit-showcase.vercel.app/05-kontour-arca-studio.html) (`public/pages/05-kontour-arca-studio.html`): Architectural lighting studio (*Jet Black `#0B0B0B` · Soft White `#F3F3F2` · Flame Orange `#FF4D00`*)

---

## Core Color Philosophy: Give Every Colour a Job

1. **Decide the jobs before the hues (60-30-10 Split)**:
   - **60% Background (`--color-bg`)**: Dominant neutral or atmospheric canvas.
   - **30% Surface & Typography (`--color-surface`)**: High-contrast text, structural cards, and hairline dividers.
   - **10% Action (`--color-action`)**: Primary interactive focal point.
   - **Rare Accent (`--color-accent-rare`, optional)**: Sits outside the 60-30-10 split. No job? Cut it.
2. **Two Quiet Foundations + One Loud Focal Accent**:
   - The first two colors set the mood and structural legibility. The third color creates an unmistakable focal point.
3. **Spend the Action Colour Once**:
   - Put the 10% action color on everything and it stops meaning anything. Reserve it strictly for the single clearest next step per viewport.

---

## Attribution & Sources

The curated, growing catalog of color systems below was compiled from public color-system posts
by four TikTok creators: [@vixdesignz](https://www.tiktok.com/@vixdesignz),
[@toolandtea](https://www.tiktok.com/@toolandtea), [@bymarcoperez](https://www.tiktok.com/@bymarcoperez),
and [@asongstudio_](https://www.tiktok.com/@asongstudio_). Hex values, role allocations,
and the “Why It Works” paraphrased summaries are credited to the creators
by handle in each entry below. This repository's code, documentation structure, showcase pages, and
AI agent skill files are original and licensed under MIT (see LICENSE);
the cited palette curation itself is not claimed as original work.

> **Attribution note:** The “Why It Works” lines below are paraphrased summaries of each creator’s stated idea, credited to them by handle. They are not verbatim quotations.

---

## Complete Extracted Color Catalog (A Curated, Growing Catalog of Color Systems)

### 1. Vix Functional System (`vix-functional-system`) — *Tech & SaaS*
- **60% Background**: Ink (`#0E0E10`)
- **30% Surface / Text**: Bone (`#F4F1EA`) — Contrast: `17.1:1 (AAA)`
- **10% Action Accent**: Flame (`#FF4D1F`)
- **Rare Accent**: Volt (`#D4FF3A`)
- **Why It Works**: Decide the jobs before the hues. Spend the action colour once—put it on everything and it stops meaning anything. (concept via @vixdesignz)

### 2. Cairn Brand System (`cairn-story-system`) — *Industry Systems*
- **60% Background**: Charcoal (`#22252B`)
- **30% Surface / Text**: Quarry Cream (`#F3EFE6`) — Contrast: `13.38:1 (AAA)`
- **10% Action Accent**: Amber (`#FFB020`)
- **Rare Accent**: Deep Teal (`#1F5D50`)
- **Why It Works**: Amber is the signal glowing in low light; Charcoal is the foundation; Deep Teal is the resolved state; Quarry Cream is where the stone comes from. (concept via @vixdesignz)

### 3. Athletic Midnight & Lime (`mark-tennis-club`) — *Consumer & Playful*
- **60% Background**: Midnight Navy (`#132C48`)
- **30% Surface / Text**: Cloud White (`#F6F4F0`) — Contrast: `12.9:1 (AAA)`
- **10% Action Accent**: Electric Lime (`#D8FF00`)
- **Why It Works**: Midnight navy and cloud white look clean. Now add electric lime and the whole thing has energy. (concept via @toolandtea)

### 4. Kontour Editorial Black & Flame (`kontour-system`) — *Editorial & Luxury*
- **60% Background**: Jet Black (`#0B0B0B`)
- **30% Surface / Text**: Soft White (`#F3F3F2`) — Contrast: `17.73:1 (AAA)`
- **10% Action Accent**: Flame Orange (`#FF4D00`)
- **Why It Works**: Jet black and soft white already look premium, but add flame orange and now the whole thing is bold. (concept via @toolandtea)

### 5. Guardbase Paper & Cornflower (`guardbase-security`) — *Tech & SaaS*
- **60% Background**: Paper White (`#FFFFFF`)
- **30% Surface / Text**: Ink Black (`#0B0B0B`) — Contrast: `19.68:1 (AAA)`
- **10% Action Accent**: Cornflower Blue (`#5482FF`)
- **Why It Works**: Paper white and ink black is simple and clear. One touch of cornflower blue and some ASCII design—now you know exactly where to click. (concept via @toolandtea)

### 6. Olipop Lemon, Cobalt & Hot Pink (`olipop-sip-happy`) — *Consumer & Playful*
- **60% Background**: Lemon Yellow (`#F4E452`)
- **30% Surface / Text**: Cobalt Blue (`#0D32B8`) — Contrast: `7.42:1 (AAA)`
- **10% Action Accent**: Hot Pink (`#FF318C`)
- **Why It Works**: Lemon yellow and cobalt blue looks fun. Add a little hot pink—now the product jumps off the page. (concept via @bymarcoperez)

### 7. Leica Ice Blue, Ink & Vermilion (`leica-look-closer`) — *Editorial & Luxury*
- **60% Background**: Ice Blue (`#D5E5F0`)
- **30% Surface / Text**: Midnight Ink (`#081D2B`) — Contrast: `13.35:1 (AAA)`
- **10% Action Accent**: Vermilion (`#EE4222`)
- **Why It Works**: Ice blue and midnight ink: clean, but a little cold. Add vermilion—now it feels expensive. (concept via @bymarcoperez)

### 8. Afterhour Forest, Ivory & Coral (`afterhour-forest-coral`) — *Editorial & Luxury*
- **60% Background**: Forest Green (`#073B2B`)
- **30% Surface / Text**: Ivory (`#F7F6EE`) — Contrast: `11.6:1 (AAA)`
- **10% Action Accent**: Coral (`#FA7C67`)
- **Why It Works**: Forest green and ivory: nice and understated. Bring in coral—now the whole design feels warmer. (concept via @bymarcoperez)

### 9. Good Company Sky, Cloud & Vermilion (`good-company-sky-vermilion`) — *Tech & SaaS*
- **60% Background**: Sky Blue (`#0D84FF`)
- **30% Surface / Text**: Cloud White (`#F2F6FA`) — Contrast: `3.36:1 (AA Large)`
- **10% Action Accent**: Vermilion (`#E73E18`)
- **Why It Works**: Sky blue and cloud white looks clean right? Add a little bit of vermilion—now look where your eyes go. (concept via @bymarcoperez)

### 10. Offscript Red Orange, Snow & Acid Yellow (`offscript-red-acid`) — *Consumer & Playful*
- **60% Background**: Red Orange (`#F72D07`)
- **30% Surface / Text**: Snow White (`#FAF6F6`) — Contrast: `3.67:1 (AA Large)`
- **10% Action Accent**: Acid Yellow (`#D4FF1E`)
- **Why It Works**: Red orange and snowy white: nothing wrong with it. Add one touch of acid yellow—now it is something worth stopping for. (concept via @bymarcoperez)

### 11. Nightline Sapphire, Cyan & Neon Jade (`nightline-sapphire-jade`) — *Tech & SaaS*
- **60% Background**: Sapphire Blue (`#06299C`)
- **30% Surface / Text**: Ocean Cyan (`#00C0FA`) — Contrast: `5.5:1 (AA)`
- **10% Action Accent**: Neon Jade (`#5BFF62`)
- **Why It Works**: Sapphire blue and ocean cyan: you think it is finished. Add a bit of neon jade—now try imagining without it. (concept via @bymarcoperez)

### 12. Zest Mandarin, Forest & Crest Yellow (`zest-mandarin-forest`) — *Consumer & Playful*
- **60% Background**: Mandarin Orange (`#F25912`)
- **30% Surface / Text**: Forest Green (`#0D542E`) — Contrast: `2.67:1 (Decorative)`
- **10% Action Accent**: Crest Yellow (`#F2DA3A`)
- **Why It Works**: Mandarin orange and forest green looks good. Add a little crest yellow—now you know exactly where to click. (concept via @bymarcoperez)

### 13. Forma Onyx, Electric Indigo & Mint (`forma-onyx-indigo-mint`) — *Editorial & Luxury*
- **60% Background**: Onyx Black (`#0D0B12`)
- **30% Surface / Text**: Electric Indigo (`#6B17FA`) — Contrast: `2.91:1 (Decorative)`
- **10% Action Accent**: Tropical Mint (`#6BFCC4`)
- **Why It Works**: Onyx black and electric indigo: a bit forgettable. One touch of tropical mint—now you would recognize it anywhere. (concept via @bymarcoperez)

### 14. Prism Teal, Navy & Crimson Pink (`prism-teal-navy-crimson`) — *Tech & SaaS*
- **60% Background**: Teal Blue (`#D8ECF5`)
- **30% Surface / Text**: Navy Blue (`#071D42`) — Contrast: `13.64:1 (AAA)`
- **10% Action Accent**: Crimson Pink (`#F24182`)
- **Why It Works**: Teal blue and navy blue: you could leave it here. Add a little bit of crimson pink—suddenly the whole page comes together. (concept via @bymarcoperez)

### 15. Bonbon Sugar Violet, Cream & Cherry (`bonbon-violet-cream-cherry`) — *Consumer & Playful*
- **60% Background**: Sugar Violet (`#8752DE`)
- **30% Surface / Text**: Vanilla Cream (`#FAE8CA`) — Contrast: `4.07:1 (AA Large)`
- **10% Action Accent**: Cherry Red (`#DB1222`)
- **Why It Works**: Sugar violet and vanilla cream already feels playful, but add a little bit of cherry red—now it has got personality. (concept via @bymarcoperez)

### 16. Solar Pool Blue, Dark Cocoa & Solar Yellow (`solar-pool-cocoa-yellow`) — *Editorial & Luxury*
- **60% Background**: Pool Blue (`#B8E1EB`)
- **30% Surface / Text**: Dark Cocoa (`#3D1D14`) — Contrast: `10.84:1 (AAA)`
- **10% Action Accent**: Solar Yellow (`#F2C92E`)
- **Why It Works**: Pool blue and dark cocoa looks calm right? Add a touch of solar yellow—now it is impossible to ignore. (concept via @bymarcoperez)

### 17. Mono Porcelain, Carbon & Ultramarine (`mono-porcelain-carbon-ultramarine`) — *Editorial & Luxury*
- **60% Background**: Porcelain (`#F4F4F2`)
- **30% Surface / Text**: Carbon (`#171B1E`) — Contrast: `15.73:1 (AAA)`
- **10% Action Accent**: Ultramarine (`#1C30F2`)
- **Why It Works**: Porcelain and carbon: clean and precise. But add a little bit of ultramarine—now look where your eyes go. (concept via @bymarcoperez)

### 18. Motto Almond Cream, Petrol Teal & Electric Violet (`motto-almond-petrol-violet`) — *Consumer & Playful*
- **60% Background**: Almond Cream (`#F3ECC8`)
- **30% Surface / Text**: Petrol Teal (`#0D5258`) — Contrast: `7.46:1 (AAA)`
- **10% Action Accent**: Electric Violet (`#A862F7`)
- **Why It Works**: Almond cream and petrol teal looks clean right? But add a little electric violet—now look where your eyes go. (concept via @bymarcoperez)

### 19. Dotto Apricot, Mulberry & Pool Mint (`dotto-apricot-mulberry-mint`) — *Consumer & Playful*
- **60% Background**: Apricot (`#F7AC6F`)
- **30% Surface / Text**: Mulberry (`#4F1233`) — Contrast: `7.56:1 (AAA)`
- **10% Action Accent**: Pool Mint (`#5FF5C4`)
- **Why It Works**: Apricot and mulberry already feels playful. Add a touch of pool mint and see how the details pop. (concept via @bymarcoperez)

### 20. Arca Salt Grey, Deep Olive & Hibiscus Pink (`arca-salt-olive-hibiscus`) — *Editorial & Luxury*
- **60% Background**: Salt Grey (`#E6E8E8`)
- **30% Surface / Text**: Deep Olive (`#213321`) — Contrast: `10.94:1 (AAA)`
- **10% Action Accent**: Hibiscus Pink (`#F2407A`)
- **Why It Works**: Salt grey and deep olive: you would think it is finished. But add a little bit of hibiscus pink—try picturing the room without it. (concept via @bymarcoperez)

### 21. Veyra Tech Brand System (`veyra-tech-brand`) — *Industry Systems*
- **60% Background**: Midnight Navy (`#111A3A`)
- **30% Surface / Text**: Ice Blue (`#DCE4EC`) — Contrast: `13.27:1 (AAA)`
- **10% Action Accent**: Chartreuse (`#D4FF00`)
- **Rare Accent**: Electric Blue (`#1F51FF`)
- **Why It Works**: For a tech brand, try Midnight Navy, Ice Blue, Electric Blue, and Chartreuse. (concept via @asongstudio_)

### 22. Little Crumb Cafe & Bakery (`little-crumb-cafe`) — *Industry Systems*
- **60% Background**: Oat (`#F3E5AB`)
- **30% Surface / Text**: Toffee Brown (`#4A2511`) — Contrast: `10.62:1 (AAA)`
- **10% Action Accent**: Strawberry Pink (`#E8A598`)
- **Rare Accent**: Olive (`#706E2E`)
- **Why It Works**: For a cafe, try Toffee Brown, Oat, Strawberry Pink, and Olive. (concept via @asongstudio_)

### 23. Atelier Corporate & Law Firm (`atelier-law-firm`) — *Industry Systems*
- **60% Background**: Deep Teal (`#0D262A`)
- **30% Surface / Text**: Stone (`#DCD9D0`) — Contrast: `11.21:1 (AAA)`
- **10% Action Accent**: Burnt Orange (`#C6631B`)
- **Rare Accent**: Slate Blue (`#6A83A4`)
- **Why It Works**: For a law firm, try Deep Teal, Slate Blue, Stone, and Burnt Orange. (concept via @asongstudio_)

### 24. Oriel Botanical Skincare (`oriel-skincare`) — *Industry Systems*
- **60% Background**: Cream (`#F9F3E3`)
- **30% Surface / Text**: Terracotta (`#B36A46`) — Contrast: `3.74:1 (AA Large)`
- **10% Action Accent**: Gold (`#CEA243`)
- **Rare Accent**: Nude (`#DFBA94`)
- **Why It Works**: For skincare, try Terracotta, Nude, Cream, and Gold. (concept via @asongstudio_)

### 25. Kinetic Aqua & Obsidian Fitness (`kinetic-aqua-obsidian`) — *Consumer & Playful*
- **60% Background**: Midnight Obsidian (`#101422`)
- **30% Surface / Text**: Pure White (`#FFFFFF`) — Contrast: `18.39:1 (AAA)`
- **10% Action Accent**: Glacier Aqua (`#A8DCE7`)
- **Rare Accent**: Slate Navy (`#272B3B`)
- **Why It Works**: Deep midnight obsidian and slate navy establish a focused dark-mode training environment, while pure white surfaces and glacier aqua highlights keep workout telemetry and active session cards crisp and energizing. (@uiuxmanuel)

### 26. Delivr Emerald & Carbon Logistics (`delivr-emerald-carbon`) — *Tech & SaaS*
- **60% Background**: Carbon Matte (`#1D1D1D`)
- **30% Surface / Text**: Pure White (`#FFFFFF`) — Contrast: `16.92:1 (AAA)`
- **10% Action Accent**: Signal Emerald (`#25D162`)
- **Rare Accent**: Graphite Surface (`#2B2B2B`)
- **Why It Works**: Matte carbon and graphite layers separate map views from shipment cards without harsh borders, allowing signal emerald to guide the eye immediately to live transit checkpoints and primary actions. (@uiuxmanuel)

### 27. Smart Pot Botanical Teal & Lime (`smart-pot-teal-lime`) — *Consumer & Playful*
- **60% Background**: Botanical Teal (`#193940`)
- **30% Surface / Text**: Misty Steel Blue (`#BAC8D9`) — Contrast: `6.96:1 (AA)`
- **10% Action Accent**: Chlorophyll Lime (`#9BF272`)
- **Rare Accent**: Meadow Green (`#7ABF5A`)
- **Why It Works**: Deep botanical teal and misty steel blue create a calm, organic hardware backdrop, while chlorophyll lime and meadow green highlight live water-level and sunlight diagnostics. (@uiuxmanuel)

### 28. Nordic Spruce & Alabaster Furniture (`nordic-spruce-alabaster`) — *Editorial & Luxury*
- **60% Background**: Alabaster Ice (`#F0F5F7`)
- **30% Surface / Text**: Deep Pine Ink (`#162623`) — Contrast: `14.54:1 (AAA)`
- **10% Action Accent**: Spruce Teal (`#295255`)
- **Rare Accent**: Sage Slate (`#577877`)
- **Why It Works**: Airy alabaster ice and deep pine ink provide a quiet, gallery-like catalog environment where rich spruce teal and muted sage slate anchor promotional callouts and primary purchase buttons. (@uiuxmanuel)

### 29. Camp Haven Basalt, Sandstone & Terracotta (`camp-haven-basalt-terracotta`) — *Consumer & Playful*
- **60% Background**: Basalt Charcoal (`#272A2D`)
- **30% Surface / Text**: Sandstone Bone (`#E6E4DC`) — Contrast: `11.58:1 (AAA)`
- **10% Action Accent**: Campfire Terracotta (`#EB5B38`)
- **Rare Accent**: Alpine Sky Blue (`#347CCB`)
- **Why It Works**: Rugged basalt charcoal and warm sandstone bone mirror nocturnal and daylight terrain, while campfire terracotta and alpine sky blue create high-visibility focal points for expedition gear CTAs. (@uiuxmanuel)

---

## 20 Ways to Unslop AI Designs (@charles.unemployed)

| # | Rule | Before (AI Slop) | After (Production Grade) |
| :--- | :--- | :--- | :--- |
| 1 | **Delete filler badges** | Wrapping "NEW: Evals as deploy gates ->" in a glowing neon pill above every headline. | Lead directly with the bold headline ("Agents that survive production.") without a badge crutch. |
| 2 | **Drop redundant labels** | Putting an uppercase "FAQ" kicker directly above "Questions, answered." | Remove the redundant kicker; "Questions, answered." already communicates the section purpose. |
| 3 | **Unitalicize random words** | Setting "Small studio. *Wide-open* thinking." with arbitrary italic words for fake editorial flair. | Keep the entire headline in clean, consistent roman weight unless emphasis changes the literal meaning. |
| 4 | **Mono only where needed** | Setting marketing body paragraphs or subheadlines in monospace font. | Use proportional sans-serif for prose, reserving monospace strictly for CLI commands (`curl -fsSL...`), hex codes, and metrics. |
| 5 | **Use a design system** | Mixing mismatched neon purple buttons, cyan outlines, and arbitrary border radii in the same toolbar. | Standardize control heights, neutral surface fills, hairline borders, and a single semantic accent color. |
| 6 | **Show the actual product** | Placing a generic 3D glowing blue sphere or abstract orb on the right side of the hero section. | Show the real interface state—an interactive query card with cited papers and real product output. |
| 7 | **Enlarge the main feature** | Displaying 3 equal-width small columns where nothing commands primary visual hierarchy. | Give the primary value proposition ("Ship without the setup") a dominant 60% column and stack secondary points cleanly. |
| 8 | **Group with spacing** | Wrapping every single feature paragraph in its own heavy bordered card with internal dividers. | Remove the outer box borders and group related items using generous whitespace (`gap-12`) and clean alignment. |
| 9 | **Make headlines specific** | Writing vague poetic slogans like "Curiosity, meet clarity." | State exactly what the product does: "Cited answers from papers." |
| 10 | **Emphasize the CTA** | Giving both the "Pro" and "Business" pricing tiers identical high-contrast filled buttons. | Use the primary filled accent CTA on the recommended tier and a quiet outlined/secondary button on the other. |
| 11 | **Add an accent colour** | Rendering an entire settings modal in flat greyscale where "Save changes" blends into the background. | Introduce a decisive warm accent color (e.g., `#FF4D1F` or `#EA580C`) on the primary action button and focus ring. |
| 12 | **Keep icons consistent** | Mixing 3D emoji, filled solid icons, and thin 1px duotone icons inside the same habit grid. | Use a single icon family with identical stroke width (`stroke-width="1.75"`), optical size, and monochrome color. |
| 13 | **Remove embellishments** | Adding glowing purple gradients, floating "MOST POPULAR" ribbons, and neon borders to pricing cards. | Use clean hairline borders, subtle surface contrast, and quiet inline text for plan metadata. |
| 14 | **Inner radius = outer - padding** | Using the same `rounded-2xl` (16px) on both the outer card and the inner element with `p-2` (8px) padding, causing pinched corners. | Calculate nested border radius mathematically: `r_inner = r_outer - padding` (e.g., outer `16px` - padding `8px` = inner `8px`). |
| 15 | **Improve text contrast** | Setting body copy in washed-out light grey (`#9CA3AF`) on an off-white background. | Raise body copy contrast to meet or exceed WCAG AA (4.5:1 minimum, using deep charcoal `#27272A` on light surfaces). |
| 16 | **Wrap headlines properly** | Letting a centered headline break into "Simple pricing that scales with / you" with an orphan word on the last line. | Apply `text-wrap: balance` and sensible max-width so lines break into balanced semantic phrases. |
| 17 | **Align by eye, not pixels** | Centering a triangular play icon mathematically inside a circle, making it look shifted to the left. | Nudge asymmetric icons (like play triangles) 1–2px toward their narrower point for true optical centering. |
| 18 | **Use tabular nums** | Rendering live revenue counters, timers, or tables with proportional numerals that jitter horizontally as digits change. | Apply `tabular-nums` (`font-variant-numeric: tabular-nums`) so every digit occupies an identical horizontal advance width. |
| 19 | **Add loading states** | Showing an empty white box or layout jump while transaction rows fetch. | Render geometry-matched skeleton rows that preserve exact table row heights (`h-11`) while data resolves. |
| 20 | **Animate useful feedback** | Clicking "ADD TO CART" with zero state change, leaving the user unsure if the action registered. | Transition button state immediately (<= 200ms) to confirm completion ("ADDED ✓") using compositor properties. |

---

## 22 Backgrounds to Make Designs Less Flat (@charles.unemployed)

1. **Felt texture** (*Texture & Material*): Warm tactile storytelling cards, craft brands, and playful editorial canvases.
2. **Fluted glass** (*Texture & Material*): Fintech hero overlays, ribbed glass cards, and depth-separated modal backdrops.
3. **Thermal gradients** (*Gradients & Light*): AI compute benchmarks, biotech imaging, and high-energy event posters.
4. **Water ripples** (*Texture & Material*): Wellness apps, sleep trackers, acoustic products, and calm consumer hardware.
5. **Speckled graphite** (*Texture & Material*): EV charging networks, industrial hardware, and dark-mode developer consoles.
6. **Single-hue landscapes** (*Gradients & Light*): Climate tech, travel itineraries, and atmospheric hero sections.
7. **Blueprint grids** (*Grids & Geometry*): Aerospace, CAD tools, autonomous robotics, and architecture specifications.
8. **Halftone** (*Artistic & Digital*): Editorial zines, streetwear drops, music festivals, and bold consumer campaigns.
9. **Grainy gradients** (*Gradients & Light*): Creative tools, audio plugins, and modern design engineering landing pages.
10. **Grass texture** (*Texture & Material*): AgTech, botanical brands, outdoor sports clubs, and sustainability reports.
11. **Dithered images** (*Artistic & Digital*): Retro-futuristic developer tools, low-bandwidth documentation, and editorial tech blogs.
12. **Paper texture** (*Texture & Material*): Publishing platforms, research labs, stationery stores, and literary journals.
13. **Contour lines** (*Grids & Geometry*): Outdoor navigation, geospatial analytics, trail gear, and defense tech.
14. **Cloud sky** (*Gradients & Light*): Aviation, clean energy, mindfulness apps, and optimistic SaaS launches.
15. **Pixel mosaics** (*Artistic & Digital*): Cryptography, zero-knowledge proofs, generative art, and gaming infrastructure.
16. **Lens distortion** (*Gradients & Light*): Photography equipment, cinema lenses, and immersive architectural showcases.
17. **Stippled gradients** (*Artistic & Digital*): Editorial storytelling, nocturnal radio apps, and indie publishing.
18. **Square-dot grids** (*Grids & Geometry*): Uptime monitors, engineering telemetry, note-taking canvases, and pricing matrices.
19. **Blurred photos** (*Gradients & Light*): Hospitality, seasonal lookbooks, and ambient media players.
20. **Iridescent shapes** (*Gradients & Light*): Materials science, optics, next-gen hardware, and luxury skincare.
21. **Impressionist paintings** (*Artistic & Digital*): Cultural institutions, literary foundations, and human-centric AI research labs.
22. **ASCII and pixels** (*Artistic & Digital*): AI security platforms (like Guardbase), CLI tools, and developer infrastructure.

---

## 20 App Legal, Privacy & Accessibility Checks (@cooked_dev_)

- [ ] **1. Privacy policy** (*Legal Policies*): Mandatory under GDPR, CCPA, and app store guidelines whenever any user data or IP address is processed.
- [ ] **2. Terms of service** (*Legal Policies*): Defines acceptable use, liability limitations, governing law, and intellectual property ownership.
- [ ] **3. Refund policy** (*Legal Policies*): Prevents payment processor chargebacks and complies with consumer protection laws for SaaS and e-commerce.
- [ ] **4. Cookie policy** (*Legal Policies*): Discloses essential auth cookies vs. analytics/marketing storage under ePrivacy and GDPR rules.
- [ ] **5. Cookie consent banner** (*Privacy & Consent*): Requires explicit opt-in before firing non-essential analytics or tracking scripts in regulated jurisdictions.
- [ ] **6. Check form consents** (*Privacy & Consent*): Pre-ticked marketing checkboxes violate GDPR; consent must be freely given, specific, and affirmative.
- [ ] **7. Collect only needed data** (*Privacy & Consent*): Data minimization reduces breach liability and form drop-off.
- [ ] **8. Audit third-party SDKs** (*Privacy & Consent*): Embedded trackers, fonts, or unvetted scripts can leak user IPs and telemetry without disclosure.
- [ ] **9. Remove dark patterns** (*Honest UX & Claims*): FTC and EU Digital Services Act actively penalize roach-motel cancellations, confirmshaming, and hidden opt-outs.
- [ ] **10. No hidden fees** (*Honest UX & Claims*): Drip pricing (revealing mandatory platform or processing fees only at the final step) violates consumer law.
- [ ] **11. No fake reviews** (*Honest UX & Claims*): Fabricated testimonials, AI-generated avatars claiming to be customers, or invented star ratings trigger heavy FTC fines.
- [ ] **12. No unsupported claims** (*Honest UX & Claims*): Absolute medical, financial, or security guarantees without empirical proof create legal exposure.
- [ ] **13. Add alt text** (*Accessibility (WCAG)*): Screen readers rely on descriptive `alt` attributes; missing alt text is the #1 ADA / EAA web accessibility violation.
- [ ] **14. Fix color contrast** (*Accessibility (WCAG)*): Low-contrast grey text fails WCAG 2.1 AA (4.5:1 normal text, 3.0:1 large text/UI components).
- [ ] **15. Keyboard navigation** (*Accessibility (WCAG)*): All interactive controls, modals, and tabs must be operable via `Tab`, `Enter`, `Space`, and `Escape` with visible focus rings.
- [ ] **16. Business details** (*Legal Policies*): EU/UK e-commerce directives require clear legal entity name, contact email, and registered address in the footer or imprint.
- [ ] **17. Age consent for kids** (*Privacy & Consent*): COPPA and GDPR-K strictly regulate data collection from users under 13 (or 16) without verifiable parental consent.
- [ ] **18. Unsubscribe link** (*Privacy & Consent*): CAN-SPAM and GDPR require a one-click unsubscribe mechanism in every commercial or marketing email.
- [ ] **19. License stock images** (*Honest UX & Claims*): Hotlinking unverified images or scraping copyrighted photography exposes repositories to DMCA takedowns and statutory damages.
- [ ] **20. Data deletion option** (*Privacy & Consent*): Right to Erasure (GDPR Art. 17 / CCPA) and Apple App Store rules require a self-serve account & data deletion flow.

---

## Maintaining

`SKILL.md` is the single source of truth for all AI coding agent rules in this repository. Both `CLAUDE.md` and `.cursorrules` are auto-generated from `SKILL.md` (with YAML frontmatter stripped).

After editing `SKILL.md` by hand, propagate your changes by running:

```bash
npm run sync-rules
```

