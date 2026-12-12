# Feature: client-content-mascot-energy

Locator: `odd/tasks/client-content-mascot-energy.md` · Engram mirror: `odd/client-content-mascot-energy/tasks`
Branch: `feat/client-content-mascot-energy` (from `feat/phone-and-modern-redesign`)

## Objective
Add client-requested content: a new featured product (Tartaleta Nobleza Viva) and two new standalone pages, "Nuestra Mascota" and "Energía que deja huella", linked from the navigation on every page.

## Constraints
- Static HTML/CSS/JS site, no build step; header/footer are duplicated per page.
- New sections are **separate pages** (user decision 2026-12-12).
- Client copy is used verbatim (only "¡Hola!" opening mark added).
- Media must be optimized (previous perf work); no new heavy assets.
- Parallel work requested by the user: agents own disjoint file sets; the parent commits.

## Media (final paths)
| Asset | Source | Target |
|---|---|---|
| Tartaleta | client image 1 (PNG 1254²) | `matrial_piscaheritos/tartaleta_nobleza_viva.jpg` (1000×1000) |
| Mascot | client image 3 (PNG 1254²) | `matrial_piscaheritos/mascota/pistacherito_mascota.jpg` (1000×1000) |
| Energy video | `WhatsApp Video 2026-12-05 at 2.43.36 PM.mp4` (716×1274, 6 MB) | `matrial_piscaheritos/energia/energia_huella.mp4` (540×960, 2.4 MB) + `energia_huella_poster.jpg` |
| Energy photo | client image 4 (PNG 900×1600) | `matrial_piscaheritos/energia/momentos_energia.jpg` (900×1600) |

## Tasks
- [x] T1 Media prep — route: delegated (agent A, owns `matrial_piscaheritos/{tartaleta*,mascota/,energia/}`)
- [x] T2 Tartaleta card in Destacados — route: delegated (agent C, owns `index.html`, `styles.css`)
- [x] T3 Page `nuestra-mascota.html` — route: delegated (agent B, owns new pages)
- [x] T4 Page `energia-que-deja-huella.html` — route: delegated (agent B)
- [x] T5 Nav + footer links on the 6 existing pages, desktop nav fit — route: delegated (agent C, owns existing HTML + `styles.css`)
- [x] T6 Browser verification mobile/desktop — route: parent

Route evidence: 3 disjoint write sets across 9+ files → writer trigger; parallelism explicitly requested.

## Acceptance criteria
- Nav order on all 8 pages: Inicio, Catálogo, Asesoría, Nosotros, Nuestra Mascota, Energía que deja huella, Encuentranos.
- New pages reuse existing components (`.product-detail`, `.variant`), work on mobile, no console errors.
- Tartaleta card has a working WhatsApp "Cotizar" button.
- Each image ≤ ~300 KB, video ≤ ~2.5 MB.

## Checks
No automated test runner exists (static site) → test-first exception; structural checks + browser verification.

## Progress
- 2026-12-12: branch created, plan approved with separate pages.
- 2026-12-12: agents A/B/C finished in parallel (disjoint files). Parent added `.variant-image--portrait|--square` modifiers (portrait media was cropped by `object-fit: cover`) and a video poster.
- Deviations: video scaled to 540×960 (full-res could not reach ≤2.5 MB); hamburger breakpoint raised 860→1100px so the 7-item nav fits; `.featured-card-centered` removed (unused).

## Verification evidence (T6, Chrome, localhost:8765)
- Desktop 1440px: nav 7 items, no overflow; featured grid 2 rows × 4; mascot and energy pages render media uncropped; video readyState 4, 41.3 s; no console errors.
- Mobile 390px (iframe): hamburger shows 7 links; no horizontal overflow on index, mascota, energía.

## Commits
- 9cd171e feat(catalog): add Tartaleta Nobleza Viva featured product (T2)
- next: feat(pages): mascot and energy pages + nav (T1 media, T3, T4, T5)

## Next step
User reviews; push/PR are the user's decision. Untracked source video in repo root is not committed.
