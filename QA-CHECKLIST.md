# ROOFLOS — mandatory checklist QA audit (2026-12-28)

Project applied to: rooflos.com AI tools directory (single-file vanilla HTML/CSS/JS, for sale).
Legend: ✅ done · ◐ emulated/adapted · ⚠ trade-off stated honestly.

## 1. UI/UX design rules
1. Mono if needed ✅ metrics, counts, steps, hints in mono.
2. No filler badges ✅ brand badge/hero eyebrow/section kickers removed; only functional pricing/tag labels remain.
3. No repeat labels ✅ headings/kickers de-duplicated.
4. No random italics ✅ hero italic serif removed.
5. One design system ✅ CSS custom-property tokens (color, radius, shadow, spacing, motion, z-index).
6. Show real product ✅ real search, real 36-tool directory, Editor's Picks, compare/save — no placeholder boxes.
7. Bigger main feature ✅ dominant hero + enlarged search + first Editor's Pick enlarged.
8. Group with spacing ✅ section spacing/grouping increased.
9. Clear CTA ✅ “Search tools” primary; “Submit a tool” / “Compare tools” specific.
10. One accent ✅ blue only; green/amber neutralised.
11. Matching icons ✅ single stroke-icon style (2px stroke, consistent sizes).
12. Better contrast ✅ measured: muted text 7.2:1, ink 17.0:1, accent/white 6.7:1, dark muted 10.6:1 (WCAG AA pass).
13. Loading states ✅ skeletons, button progress, form states.
14. Useful motion ✅ motion = hierarchy/feedback/state only.
15. Specific title ✅ specific SEO title + headings.
16. 8pt grid ◐ spacing tokens on 8pt scale; legacy component paddings largely snapped, a few optical values remain.
17. Consistent tokens ✅ radius/shadow/z-index/motion tokens.
18. Optical alignment ✅ icon+text flex alignment, enlarged targets.
19. Mobile-first responsive ✅ 320px→ultrawide breakpoints, drawer nav; not device-lab tested.
20. Touch targets ✅ interactive elements min-height 44px, icon buttons 44×44.
21. Dark-mode parity ✅ semantic tokens both themes.
22. Focus-visible ✅ 3px accent ring, offset.
23. Microcopy ✅ specific labels, consistent capitalization.

## 2. Micro-interactions
1. Magnetic button ✅ desktop pointer-fine only.
2. Toggle squish ✅ press compression on chips/toggles/pills/buttons.
3. Tab pill glide ✅ category indicator glides (transform only).
4. Hold to confirm ✅ hold-to-clear saved tools with fill progress.
5. Button to progress ✅ Show more / Join the list progress bar; form validation states.
6. Search expand ✅ transform scale on focus, Esc clears/collapses.
7. Skeleton handoff ✅ skeleton cards replaced by real listings, reserved heights.
8. Origin aware menu ✅ mobile drawer + command palette scale from origin.
9. Velocity tilt ✅ clamped card tilt using cursor velocity, desktop only.
10. Liquid heart ✅ save heart spring fill.
11. Reduced motion ✅ media query + JS checks disable Lenis/GSAP/tilt/magnetic.
12. GPU-only ✅ new motion uses transform/opacity; scroll progress converted to scaleX; search/glide no longer animate layout.
13. Motion tokens ✅ 150/250/400ms + ease-out/spring/in-out tokens.
14. Stagger ✅ 40ms card stagger.
15. Shared element ◐ View Transition names on hero title/search + FLIP grid; full card→detail shared-element needs routing/React.
16. Hover/active/focus/disabled ✅ all states styled.
17. Scroll progress + Lenis ✅ progress bar + Lenis smooth scroll (lazy-loaded).
18. Optimistic UI + undo ✅ save/compare instant + toast Undo.
19. Command palette ✅ Cmd/Ctrl+K, arrows/Enter/Esc, sections/actions/tools.
20. Clipboard & tooltip ✅ “Link copied” toast; custom tooltips 300ms delay + keyboard focus.

## 3. Libraries & engineering
1. GSAP ✅ real, lazy-loaded after idle, ScrollTrigger reveals.
2. Lenis ✅ real, lazy-loaded, synced with ScrollTrigger.
3. Motion.div ◐ emulated (spring/FLIP/View Transitions); literal use needs React rebuild.
4. React Bits ◐ patterns emulated natively; React-only.
5. Anime.js ◐ lightweight timeline pattern emulated (metric count-up, card motion); not loaded to avoid duplication.
6. React Spring ◐ spring easing/physics emulated; React-only.
7. AutoAnimate ◐ FLIP implementation for directory grid mutations.
8. Rive ◐ vector logo state animation (hover/focus) emulated in SVG/CSS; no .riv asset exists for this brand.
9. Motion Primitives ◐ accessible dialog/palette/tooltip patterns implemented natively.
10. Magic UI ◐ polish patterns (glide pill, magnetic, skeleton, progress) implemented natively.
11. Semantic HTML + ARIA ✅ landmarks, labels, roles, live toast/feedback.
12. Keyboard navigation ✅ palette, Esc, focus rings, modal/drawer flows.
13. Core Web Vitals ◐ lazy libs, content-visibility, reserved skeleton space, no hero image; real LCP/INP must be measured after deploy (PageSpeed).
14. Image optimization ◐ only OG PNG (1200×630) + SVG favicon; no content images to srcset/lazy-load.
15. Code splitting ✅ GSAP/ScrollTrigger/Lenis dynamic import after idle with fallback.
16. State completeness ✅ loading/empty/error/success/partial (results count, active filters).
17. Form UX ✅ disabled until valid, aria-invalid, input preserved, honest no-backend messaging.
18. Type safety ⚠ vanilla JS, no TypeScript in a single static file; literal compliance = framework rebuild (phase 2 option).
19. Edge-case data ◐ long names truncate, zero-state, large counts formatted; no avatars in product.
20. Final QA ✅ this audit; JS syntax checked with node --check, schema JSON validated, contrast measured. Not browser/device-lab tested in this environment — verify visually after deploy.

## Trade-offs (explicit)
- Loading all 10 libraries literally would duplicate animation systems, slow LCP/INP and hurt SEO/sale value. GSAP+Lenis are real; React/Rive items are emulated patterns as the brief allows (“use or emulate… adapt to my chosen framework”).
- Newsletter/submit forms still need a real provider; the UI now says so honestly instead of faking success.
- Homepage SEO is complete; ranking needs deploy + Search Console + category/tool pages + links.
