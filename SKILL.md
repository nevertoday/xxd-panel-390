---
name: xxd-panel-390
description: "XXD Panel 390｜Crayon Side-Eye Doodle: keeps the photograph in the upper half and turns its subject and one characteristic object into a small, single-colour crayon doodle on warm white below. The subject becomes a few large simplified shapes, half hidden behind the object, with a tiny anthropomorphic prop conveying its disgust; wobbly broken outlines, heavy shadow-side hatching and pale off-register fills use the brightest saturated colour in the photo with a pale tint. A centred cluster leaves broad empty margins, with more space above than below, and one heavy short line of deadpan inner speech beneath the drawing, named after a concrete object, action or place in the photo. Text may be in any language, with Chinese in simplified characters. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-390 or asks for a crayon doodle, a disgusted subject-and-prop drawing or a sparse two-part humour poster from a photo."
---

# XXD Panel 390

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph; the lower half turns the subject and one characteristic object into a small, single-colour crayon doodle on warm white. Reduce them to a few large shapes, with the subject half hidden behind the object and an anthropomorphic little prop showing disgust. Draw with single-line crayon contours, wobbly broken strokes and heavier hatching on the shadow side. Place pale flat fills under only part of the drawing and shift them away from the line work. Use the brightest high-chroma colour in the photograph for both line and lettering, with only a pale tint of that colour alongside it. Keep the composition balanced on the centre axis and gather the drawing and text into a small cluster in the middle of the lower half. Leave broad margins, more space above than below, and keep the blank areas free of decoration. Beneath the drawing, set one heavy short line as the subject’s dismissive inner voice; make it the largest element in the cluster without letting it exceed the drawing’s width. Take the title from a concrete object, action or place in the photograph, not a reflection. Text may be in any language, with Chinese in simplified characters. Reject full-scene detail, added decoration in empty space, realistic redraws, extra colours, long copy, reflective captions and titles unrelated to the photograph.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-390/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-390-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
