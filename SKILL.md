---
name: uo-aigc-model-image-processor-outsideprompt
description: External-prompt-aware copy of the UO apparel AIGC batch processor. Use when spreadsheet-driven SKU image processing should enforce prompts selected from an explicitly invoked prompt-reference skill instead of silently falling back to built-in templates.
---

# UO AIGC Model Image Processor Outside Prompt

Use this skill for spreadsheet-driven apparel model-image AIGC batches. The core rule is: classify images first, manually verify references, then generate with short task-only prompts.

## Workflow

1. Read every numbered or line-separated item in each `修改意见` cell. Preserve item order and evaluate every item; do not stop after item 1.
2. Process only model-image missing, pose/action edits, angle additions, same-style recolor/change-outfit, same-person replacement, and directly related generation steps.
3. Skip and audit non-generation edits, including top/bottom whitespace, resolution or dimensions, adding a white background/exporting JPG, and cropping/trimming to the upper body or garment. A cell may contain both skipped and actionable items; process only its actionable items.
4. For every target SKU folder, run visual classification before generation:
   - image kind: `model`, `flat`, `detail`, `other`
   - view: `front`, `side_3_4`, `back`, `unknown`
   - broad garment_type for routing, specific product_name from visual evidence, and visible product side
   - product fit/silhouette notes, such as `regular`, `fitted`, `boxy`, `oversized`, `baggy`, `jorts`, or short combinations like `oversized mesh jersey`
   - model gender, model angle, pose notes
5. Create a contact sheet, `AIGC任务筛选.json`, and an `AIGC视觉识别.json` file; the runner also writes ASCII alias `aigc_image_analysis.json`. Check the screening report, then visually inspect and correct one classification file before generation.
6. Select reference images from the corrected classification. Product accuracy is the first dependency:
   - front/side model edits use the front flat lay as product reference.
   - back model edits use the back flat lay as product reference.
   - recolor, garment replacement, and try-on must happen before pose expansion or generation of another view.
   - only a model image already wearing the accurate product may be used as the source for pose or ordinary angle expansion.
   - ordinary angle expansion uses that product-accurate model image only.
   - back-view expansion uses the product-accurate front model image, front flat lay, and back flat lay together.
   - garment try-on uses one model image plus the correct flat lay.
   - color change uses the just-generated/current model image plus the correct flat lay.
7. Read all actionable items in spreadsheet order, then reorder their atomic steps by dependency within each SKU: product correction first, identity normalization when requested, then missing views and pose edits. Do not combine angle generation with recolor or try-on in one prompt.
   - Missing half-body model images follow crop-first try-on: visually choose a product-relative crop on the model base, save that cropped base in `过程文件`, then put the product on that cropped model. Do not produce the final half-body deliverable by cropping a completed full-body try-on.
   - Upper-body products require `target_scope=upper_body`; pants, shorts, skirts and other lower-body products require `target_scope=lower_body`. Choose each crop from visible body and garment boundaries, retain the complete product and useful margin, and record its actual `crop_box`. Do not use universal fixed height percentages.
   - When the same model needs both half-body and full-body images, keep identity and styling consistent but make a small natural pose variation for the half-body branch before try-on. Record the concrete variation in `pose_variation`; check that the poses differ without hiding product details. A separate `base_pose` step may edit the cropped model base before try-on.
   - Every final half-body step must descend from a try-on performed on a verified cropped base. Record `base_crop_verified=true` for a supplied pre-cropped base, or use an intermediate `crop_base` step followed by `try_on`. Revalidate resumed plans; final full-body-to-half-body crop steps are obsolete.
   - Every requested side image means a three-quarter side view (`side_3_4`), including wording such as side/侧面/侧视. Show both the front and one side of the body; do not turn it into a pure 90-degree profile. Preserve the requested upper/lower/full-body scope.
   - If an actionable item does not match a known task type, visually infer whether it can be completed in one generation or needs dependent steps.
   - Select the exact references for each atomic step and write concise task-specific prompts in `custom_steps` inside the verified classification JSON.
   - Do not generate an unmatched task until this plan is complete; never fall back to a vague generic prompt.
8. Generate images with ToAPIs with `quality=xhigh`, a 4K target and a 3:4 aspect ratio, 600-second timeout, and 3 retries.
9. For every processed SKU folder, create a `过程文件` folder before generation. Put intermediate step outputs and process artifacts there when a generated image is only a bridge to a later step.
10. Save final outputs in each SKU folder as `AIGC+修改内容+序号`.
11. Write `AIGC处理日志_<SKU>.txt` in each SKU folder with all actionable/skipped items, reference image paths, prompts, API request metadata, and responses/errors.

## Generation Settings

Default to ToAPI `gpt-image-2.5-sunburst-vip`, `quality=xhigh`, and native 2448x3264 pixels for 3:4 (about 8 megapixels; this is not a 3840-pixel-long-edge 4K image). Keep API settings outside the image prompt. Respect a user's explicit model choice; never silently substitute a channel. Normal `gpt-image-2.5-sunburst`/`flare` fixes quality at high and ignores xhigh, so disclose the limitation and resolve that choice before paid generation. VIP/Official use pixel `size`; normal uses ratio `size` plus `resolution=4K`. OpenAI custom dimensions require both edges divisible by 16, edges <=3840 and 655360–8294400 total pixels. A 3072x4096 request is invalid. When a user insists on native 4K long edge plus strict 3:4, explain the incompatibility and resolve size/aspect/model rather than resizing or silently relabeling a smaller output. The user-selected 3:4 default here is native 2448x3264; record it explicitly. Record requested and actual dimensions separately. Other models use their verified provider schema.

## Prompt Rules

Keep prompts short and task-specific.

Use the visually identified specific product name in generation prompts, such as `zip hoodie`, `denim shorts`, `jeans`, `denim jacket` or `knit top`. Do not use `garment`/`garments`, `upper garment`, `lower garment`, or an unresolved alternative such as `pants or shorts` as the target name. Do not replace these with equally vague target labels such as `item`, `product` or `clothing`. Record the verified name in `product_name`; the broad `garment_type` field remains for routing only. Name each component of a set. If the name is unknown, re-inspect the references and complete classification before generation; do not guess or use a generic fallback. Fill all product-name placeholders before submission. General preservation wording such as "all other clothing unchanged" may still refer to untargeted styling. Do not include SKU, internal classification field labels, background constraints, watermarks, API settings, or execution notes.

If the user explicitly invokes `$uo-image-prompt-reference`, read its catalog and enable external prompt mode. The catalog remains a reference rather than a substitute for visual task analysis, but a matching catalog entry becomes mandatory: adapt that entry to the visible task and record its task ID in `prompt_source`. Do not silently substitute this processor's built-in template for the same task.

When the catalog has no direct match, write a concise task-specific prompt after visual analysis and record `prompt_source` as `self-authored:no-direct-match`. Never use that source marker for a task kind that already has a catalog entry.

Never read or apply `$uo-image-prompt-reference` when the user has not explicitly requested it. In that case, leave external prompt mode disabled and preserve the processor's normal internal behavior.

In external prompt mode, every executable operation must be represented in verified `custom_steps`. Each step must contain:

```json
{
  "kind": "angle_side",
  "refs": ["模特正面图.jpg"],
  "prompt": "根据实际画面填写的单步提示词",
  "prompt_source": "uo-image-prompt-reference:missing-side-view",
  "sets": "accurate_side"
}
```

Run plan and generate modes with `--prompt-source-mode external`. The runner must refuse the SKU when `custom_steps`, `prompt_source`, or the catalog task mapping is missing or inconsistent.

Before sending a generation request, reject prompts containing SKU identifiers, file paths, image ratios, resolution or clarity parameters, model/API names, timeout/retry notes, or output-location instructions. Keep those values only in request metadata and logs.

Use these patterns:

- Angle to side: `Adjust the model to a three-quarter side view in a full-body shot, with both arms hanging naturally by the sides and the head facing directly forward. Maintain the original head-to-body ratio and framing while ensuring the overall pose is natural and harmonious.`
- Angle to back with GPT image models: `生成背视图，人物重心放在其中一条腿上。`
- Angle to back with Gemini image models: `生成全身景别的背视图，人物重心放在其中一条腿上。`
- Pose edit: `将图中人物动作更改为双手放下，自然垂于身体两侧，并调整为立正站姿。`
- Same person: `将图1的模特替换为图2的模特，并保持图1的动作不变。`
- Try-on: `Put the {product_name} from Figure 2 on the person in Figure 1, preserving its {fit_notes} fit, the person's pose and all other clothing from Figure 1.`
- Color change: `Change the color of the {product_name} worn by the person in Figure 1 to match the {product_name} in Figure 2, preserving its {fit_notes} fit, silhouette, pattern placement, trims and decorative details.`

Replace every product-name placeholder with the specific visually verified product_name; retain the identified material or subtype when known (for example denim shorts rather than pants or shorts).

## Task Logic

Read `references/task_logic.md` before implementing or modifying task planning logic.

Important interpretation rule: for requests such as `缺失女模特正面、侧面、背面图（模特黑色同款换棕色）`, inspect the SKU folder first. If same-style model images exist, recolor or replace the garment on a suitable existing model image first, then expand missing angles from that product-accurate result. If no model image exists, use the Eagle base -> front product try-on -> requested angle/pose expansion path.

Use `scripts/uo_aigc_batch.py` as the reusable runner. Typical flow:

```powershell
python scripts/uo_aigc_batch.py `
  --root "\\server\path\AIGC修改" `
  --excel "新建 Microsoft Excel 工作表.xlsx" `
  --mode classify
```

After correcting `AIGC视觉识别.json` or `aigc_image_analysis.json` and, when needed, adding Eagle base paths to the `eagle_base` fields, run:

```powershell
python scripts/uo_aigc_batch.py `
  --root "\\server\path\AIGC修改" `
  --excel "新建 Microsoft Excel 工作表.xlsx" `
  --mode plan `
  --image-model "gpt-image-2.5-sunburst-vip" `
  --prompt-source-mode external
```

Review `AIGC任务计划.json` and each SKU log. Generate only after the task screening, visual classification, reference assignment, and step ordering are correct:

```powershell
$env:TOAPIS_API_KEY="..."
python scripts/uo_aigc_batch.py `
  --root "\\server\path\AIGC修改" `
  --excel "新建 Microsoft Excel 工作表.xlsx" `
  --mode generate `
  --image-model "gpt-image-2.5-sunburst-vip" `
  --prompt-source-mode external `
  --archive-old
```

The user can invoke the skill conversationally, for example: `使用 uo-aigc-model-image-processor 处理 <根目录>，生图模型使用 gpt-image-2-vip。` If the root path, model, or API credential required for generation is missing, request only the missing value; never guess a path or expose the credential in logs.

## Eagle Base Selection

When a SKU has no model image, use Eagle MCP before generation:

- Prefer the locally configured Eagle MCP server. Use the endpoint and plugin location configured on the current installation.
- Retrieve candidates through Eagle search, create a candidate contact sheet when needed, and visually inspect the candidates yourself before assigning one. Do not let filename or tags replace visual judgment.

- Search tags such as `白底`, `白底图`, `男`, `女`.
- The selected base must be pure-color background or seamless wall.
- The selected base must be a full-body image.
- Do not reuse the same base in one batch.
- Treat bases as repeated if the model/background/outfit styling is essentially the same, even if the file is different.
- Manually judge whether remaining styling items are compatible with the product.
- If the product is pants, prefer bases with cropped tops or tops that reveal the abdomen so the waistband can be shown, but uniqueness across the batch remains the highest priority.
- If the product is a top and the product is not cropped, choose or generate styling where the top hem hangs naturally.
- Write selected base paths into `AIGC_Eagle底图.json`.
- In `AIGC视觉识别.json`, complete `eagle_selection` with the selected path, search tags, full-body/background/gender/styling checks, a batch uniqueness signature, and `manual_verified=true`.
- Stop the batch SKU before generation if any required Eagle check is incomplete or if the path/visual signature duplicates another no-model SKU in the batch.

The background constraint belongs only to Eagle selection, not to generation prompts.

## Unmatched Task Planning

For an unmatched task, decide the minimum reliable sequence after visual classification:

- Use one step when the requested edit can be applied directly to the selected source image without first creating a new angle, identity, pose, or product state.
- Use two or more steps when a generated result must become a later reference. When garment accuracy and angle/pose work are both requested, garment replacement/recolor must be the earlier step.
- Use model-only references for pose or ordinary angle edits; model plus the matching flat/detail image for garment, color, silhouette, or detail edits; target-action model plus identity reference for person replacement.
- Keep each prompt limited to its atomic edit. Put dependencies in `refs_from`, original image filenames in `refs`, and the generated output key in `sets`.
- If the optional prompt reference has no matching entry, independently choose the references and write a concise prompt. For same-person replacement, use the target-action image as Figure 1 and the identity base as Figure 2; preserve Figure 1's action.
