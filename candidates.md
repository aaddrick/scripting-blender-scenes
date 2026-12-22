# Candidate rules

Lessons that didn't pass the promotion gate in `skills/scripting-blender-scenes/learning-loop.md`: not yet confirmed by a result, seen only once at low cost, or research only. This file sits outside the skill folder, so harnesses don't load it. A later project promotes an entry into its topic file (and deletes it here) or drops it.

Each entry: the claim, its evidence count, and the result that would confirm it.

## Lighting and look

1. **Match exposure and white balance to the reference before touching albedo.** A shipped material read about 20 L\* darker and less yellow than the photo; research put the fix at about +0.8–1.0 EV and a warmer key light, at no render cost. Evidence: research only; the pass that would test it was stopped. Confirm: match exposure and white balance first, then show the albedo change needed shrinks, measured on the delivery rig over 3+ views. Target: `lighting.md`, "Materials against a reference photo".
2. **One photo is not a colour target.** Two single-photo readings of the same surface differed by about 14 L\*. Proposed fix: take the median Lab (sRGB to Lab, D65) over a mask on at least 3 views, each white-balanced on a known neutral in the frame, record the spread, and don't tune finer than it. Evidence: the disagreement is measured (seen once); the multi-view fix is not yet proven. Confirm: a look graded to a multi-view target with its spread, judged against the photos, beats one graded to a single-photo target. Target: `lighting.md`, "Materials against a reference photo".
3. **Product and jewellery lighting.** Tent lighting; gradient strip cards and black flags to draw clean edges on metal; a hidden, low-strength HDRI; lights parented to the camera for turntables; flicker fixes (motion blur, animated seed, Filter Glossy). Evidence: research only. Confirm: a measured improvement against a reference photo (edge contrast on metal, highlight shape) on a real small product. Target: a new section in `lighting.md`.
4. **Try adaptive sampling before raising the sample count.** More bounces (20/14/8/6) with adaptive sampling at 0.01 and OptiX denoising with albedo and normal passes rendered a hero still in 50 s against 61 s for the old preset, at equal noise. Evidence: seen once, measured, not costly. Confirm: a second scene with the same result. Target: `lighting.md`, rule 10.
5. **Thin-film tarnish on silver (8–103 nm film).** Probed against the photo: 90 nm came out bronze/teal and 35 nm steel-blue, so it shipped switched off. Evidence: one failed probe. Confirm or drop: a probe that matches a reference's tarnish hue on a matched crop, and the thickness that did it. Already promoted as an example of "probe recipes" in `research.md`.
6. **Mesh-density-independent masks for wear and grime.** SDF Grid Mean, ray-cast occlusion in a Repeat Zone, stored as named attributes the shader reads. Evidence: research with probe scripts; not shown to beat simpler masks on a delivered render. Confirm: same mask quality at two mesh densities, and a delivery-framing render that reads better than a pointiness or AO mask. Target: `lighting.md` or a new surfacing file.

## Small subjects

7. **Depth of field sells small scale.** A miniature with almost no blur read as a large prop (research citing Held et al., 2010). Evidence: research plus one observation; the change was never rendered and judged. Confirm: a blind A/B (`checks.md`) where readers judge size, with and without product depth of field. Target: `small-scale.md`, "Scale cues".
8. **Context of a known size sells scale** (a cloth weave, a coin). Every reference photo sat on a check cloth; the render sat on plain acrylic. Evidence: observation only. Confirm: the same blind size read with and without the context. Target: `small-scale.md`.
9. **Edge highlight width as a scale cue.** Evidence: research only, unverified. Confirm: as 6.
10. **Bump distance, displacement scale and volume density in a millimetre scene.** Listed as ignoring the unit scale; f-stop and light power are verified in the Cycles source, these are not. Confirm: read the source or measure a known bump at two unit scales. Target: `small-scale.md`, table.

## Process

11. **Show the owner every image as it lands, flaws first.** Several steers ("use Geometry Nodes", "capture the materials from the source", "shouldn't look brand new", the context cloth) came from the owner seeing sheets mid-stream. Evidence: seen several times in one project. Not promoted because it's about running an agent team, not Blender; it belongs in a team-direction skill.
12. **Keep the GPU busy; put every experiment behind a variant or environment switch.** Evidence: one project, worked. Partly covered by `modeling.md` rule 14 (default-off toggles) and `research.md` (research while the GPU renders).
13. **A `promote` command for this skill,** like directing-agent-teams' promote step, to run `learning-loop.md` at the end of a job. Evidence: proposal only.
