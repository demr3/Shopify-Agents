---
name: csv-image-regenerator
description: Read a Shopify product CSV, group products by Handle, download all product images, remove duplicates, then regenerate non-duplicate images with ComfyUI using a simple background-replacement prompt, strict composition preservation, and validation against the original image. Use when the user asks to regenerate, clean, deduplicate, batch process, or replace backgrounds for ecommerce and fashion product images.
---

# CSV Image Regenerator Skill

## Goal

Build or update a local image-processing workflow that:

1. Reads a Shopify CSV provided by the user.
2. Groups rows by `Handle`.
3. Downloads all product images for each Handle.
4. Creates one folder per product Handle.
5. Detects duplicate and near-duplicate images.
6. Keeps the highest-quality copy.
7. Moves duplicates into a `duplicates/` folder inside each product directory.
8. Analyzes each remaining non-duplicate image before regeneration.
9. Uses a simple background-replacement prompt that keeps the original image otherwise unchanged.
10. Uses `assets/backdrop.png` as the default backdrop reference unless the original image already has a good summer-style background that should remain.
11. Regenerates the same image with higher quality while preserving composition, framing, zoom level, and visible body region.
12. Validates each generated image against the original image before accepting it.
13. Retries distorted or inaccurate generations up to 2 times while archiving failed attempts.
14. Upscales or downscales each regenerated image to the backdrop resolution while preserving aspect ratio and subject scale as closely as possible.
15. Saves regenerated images into an `updated/` folder inside each product directory.
16. Uses the `Examples/` directory as visual guidance for desired output quality and style.
17. Uses the existing ComfyUI workflow:

```txt
dviina_product_only.json
```

18. Exports regenerated images in each product's `updated/` folder as `.webp` files.
19. Saves WebP exports into an `updated/webp/` folder inside each product directory.

The workflow goal is:

```txt
replace background + preserve
```

NOT:

```txt
generate a new product image
```

---

# Skill Structure

The skill should use this structure:

```txt
.codex/skills/regenerate-product-images/
  SKILL.md
  COMFYUI_BATCH_INSTRUCTIONS.md
  dviina_product_only.json

  assets/
    backdrop.png

  Examples/
    bad-examples/
      product-example-1/
    product-example-1/
    product-example-2/
```

## Required Skill Files

Required:

```txt
SKILL.md
dviina_product_only.json
assets/backdrop.png
```

Optional but recommended:

```txt
COMFYUI_BATCH_INSTRUCTIONS.md
Examples/
```

If `COMFYUI_BATCH_INSTRUCTIONS.md` exists, use it as supporting execution documentation, but this `SKILL.md` is the source of truth.

---

# User Workflow

The user will provide a CSV path directly.

Example:

```txt
regenerate images from these products in @products.csv
```

Use the exact CSV path the user provides.

Do NOT assume a fixed CSV location.

Do NOT require the CSV to be named:

```txt
updated_products.csv
```

Do NOT require the CSV to live inside:

```txt
input/
```

---

# Output Structure

The root output folder should be dynamically created using the CSV filename.

Example:

```txt
products.csv
```

creates:

```txt
products/
```

Inside that folder:

```txt
products/
  product-handle-1/
    product_title_001.png
    product_title_002.jpg

    duplicates/
      product_title_002_duplicate.jpg

    updated/
      product_title_001_enhanced.png
      product_title_002_enhanced.png

      archive/
        attempt1/
          product_title_001_enhanced.png
        attempt2/
          product_title_001_enhanced.png

      webp/
        product_title_001_enhanced.webp
        product_title_002_enhanced.webp

  product-handle-2/
    product_title_001.webp

    duplicates/

    updated/
      product_title_001_enhanced.png
```

---

# CSV Rules

Treat the CSV as read-only.

Do NOT modify the CSV.

Required columns to inspect if available:

```txt
Handle
Image Src
Variant Image
Body (HTML)
Title
```

If a column is missing:
-> skip it gracefully.

---

# Handle Grouping

Rows must be grouped by:

```txt
Handle
```

Every Handle gets its own directory.

If Handle contains invalid filename characters:
-> sanitize only the directory name.

Do NOT modify the Handle inside the CSV.

---

# Image Extraction Rules

For each Handle group:

1. Collect image URLs from:
   - `Image Src`
   - `Variant Image`
   - image URLs found inside `Body (HTML)`

2. Normalize URLs.

3. Remove duplicate URLs.

4. Download every valid accessible image.

Supported formats:

```txt
.png
.jpg
.jpeg
.webp
```

Also support URLs without extensions if the response content type is an image.

---

# Download Rules

- Downloaded images should use sequential names.
- Lowercase the product title and replace spaces with underscore (`_`).
- If the title is unavailable, fall back to `image_001`, `image_002`, and so on.

Example:

```txt
product_title_001.png
product_title_002.jpg
product_title_003.webp
```

Never overwrite existing downloads unless explicitly requested.

Default rerun policy:

- if a downloaded source image already exists, skip downloading it
- if an accepted final image already exists in `updated/`, skip regeneration for that source image
- if archived retry attempts already exist for a source image and no accepted final image exists, treat that source image as already processed and skip it by default
- if a `.webp` export already exists for an accepted final image, skip exporting it again
- only rerun downloads, regeneration, or WebP export when the user explicitly requests a rerun or overwrite

If a download fails:
- log the failure
- skip the image
- continue processing

---

# Duplicate Detection

Use perceptual hashing.

Recommended:

```txt
imagehash.phash
```

Default threshold:

```txt
phash distance <= 5
```

Duplicate comparison must be based on image similarity, not filenames.

When duplicates are found:

- keep the best version
- move lower-quality duplicates into:

```txt
duplicates/
```

inside that product Handle directory.

Never delete duplicates.

---

# Image Quality Scoring

Prefer images with:

1. Higher resolution
2. Sharper details
3. Larger file size
4. Better edge quality
5. Fewer compression artifacts

Optional:
- blur detection
- artifact detection
- edge quality scoring

---

# Regeneration Rules

Only regenerate NON-duplicate images.

Use:

```txt
assets/backdrop.png
```

as the default backdrop reference image.

Use:

```txt
Examples/
```

as visual guidance for desired quality and style.

Save enhanced outputs to:

```txt
updated/
```

inside the same product Handle directory.

Use output names derived from the source image name.

Example:

```txt
source: product_title_001.jpg
output: updated/product_title_001_enhanced.png
```

Do NOT overwrite existing enhanced outputs unless explicitly requested.

If `updated/archive/attempt1/` or `updated/archive/attempt2/` already contains prior failed attempts for a source image, do NOT retry that source image on a later run unless the user explicitly requests a rerun.

Archive rejected generation attempts inside:

```txt
updated/archive/attempt1/
updated/archive/attempt2/
```

The final accepted image must remain in:

```txt
updated/
```

---

# Resolution Rules

The regenerated image should match the resolution of `assets/backdrop.png`.

Required behavior:

- analyze the source image dimensions
- analyze the backdrop dimensions
- upscale or downscale to the backdrop resolution
- preserve aspect ratio as closely as possible
- preserve original subject scale as closely as possible
- do not use resolution matching as a reason to crop tighter

If padding or composition-preserving fit is needed to match the backdrop resolution:

- prefer preserving the original framing
- prefer preserving subject scale
- avoid zooming in on the product

---

# Background Rules

The default behavior is to update the background to:

```txt
assets/backdrop.png
```

However, if the source image already has an acceptable summer-style background, it is allowed to keep that background.

The image analysis step must decide:

- replace with `backdrop.png`
- keep original summer-style background

Do NOT replace the background blindly without first analyzing the source image.

Do NOT force `backdrop.png` onto images that already have a good summer-style background.

---

# Post-Generation Validation And Retry Rules

After each generation, analyze the generated image against the original source image before accepting it.

This validation step is required for every regenerated image.

## Validation Goals

Reject the generated image if any of the following are true:

- a product-only image no longer looks like the same exact product-only image
- the product shape is noticeably changed
- the product angle is noticeably changed
- important product details are missing or altered
- the image looks visibly distorted
- anatomy looks weird or malformed
- the body region looks invented beyond the original framing
- the image is cropped tighter than the source
- the result looks worse than the source in a meaningful way

## Retry Logic

For each source image:

1. Generate attempt 1.
2. Analyze the generated result against the original image.
3. If the result is rejected:
   - move that generated image into `updated/archive/attempt1/`
   - adjust prompt or settings conservatively
   - regenerate once more
4. Generate attempt 2.
5. Analyze the generated result against the original image.
6. If attempt 2 is better and no longer distorted:
   - keep attempt 2 in `updated/`
   - continue normally to WebP export
7. If attempt 2 is rejected:
   - move that generated image into `updated/archive/attempt2/`
   - report the image as failed
   - do not place a distorted final image in `updated/`

Maximum attempts per image:

```txt
2
```

Do NOT retry more than 2 total attempts unless explicitly requested by the user.

## Conservative Retry Adjustments

If an attempt is rejected, prefer adjustments such as:

- lower denoise
- lower cfg
- strengthen preservation wording in the prompt
- strengthen anti-cropping wording
- strengthen anti-body-invention wording
- strengthen product-only wording when applicable

Do NOT make the retry more aggressive or more creative than the first attempt.

## Acceptance Rule

Only the best accepted final image should remain in:

```txt
updated/
```

Rejected attempts must be moved into:

```txt
updated/archive/attempt1/
updated/archive/attempt2/
```

WebP export should run only on the accepted final image in `updated/`.
WebP export should skip files that already have a matching `.webp` output unless the user explicitly requests a rerun.

---

# Visual Preservation Rules

The regenerated image must preserve:

- same product
- same pose
- same clothing
- same garment structure
- same model identity when visible
- same body proportions
- same camera angle
- same framing
- same zoom level
- same product details
- same fabric texture
- same garment colors
- same print or pattern
- same visible buttons, zippers, seams, straps, and closures
- same subject placement
- same visible anatomy range

Do NOT:

- change clothing
- redesign the garment
- make the model skinnier
- make the model wider
- change body type
- create a new face
- create a new body region
- alter product structure
- invent accessories
- invent missing garment details
- change garment prints or patterns
- create a new composition
- crop tighter than the source image
- convert a model image into a product-only image
- convert a product-only image into a model-worn image

Do NOT aggressively restyle the image.

The goal is enhancement and realism improvement, not redesign.

Some images are neck-down, waist-down, or hips-down. Those images must stay that way unless only minimal natural completion is needed and the visible framing intent still remains unchanged.

---

# Framing Expansion Rules

The workflow may slightly extend or reconstruct body regions ONLY when it is necessary to naturally complete the existing visible composition.

The workflow must prioritize preserving the original crop style and framing intent.

The workflow must NOT auto-crop tighter than the original.

The workflow must preserve the original field of view and subject scale as closely as possible.

The workflow must NOT convert a model image into a product-only image.

The workflow must NOT convert a product-only image into a model-worn image.

## Allowed Expansion

For lower-body garments such as:

- shorts
- skirts
- pants
- leggings
- trousers

it is acceptable to slightly extend or reconstruct:

- thighs
- knees
- calves
- lower legs

ONLY if:
- the extension remains visually natural
- it matches the original framing style
- it improves composition continuity
- it does not change the product presentation

Examples:
- extending slightly below cropped shorts
- reconstructing partial thighs
- completing partially cropped legs
- smoothing incomplete lower-body framing

This type of lower-body extension is acceptable because the garment naturally continues along the legs.

---

# Restricted Expansion

The workflow must NOT significantly expand upward into:

- chest
- shoulders
- neck
- head
- face
- hair

unless those regions were already clearly visible in the original image.

Examples:

- neck-down images must remain neck-down
- torso-only images must remain torso-focused
- hips-down images must remain lower-body-focused
- cropped shorts images must NOT become full-body portraits

---

# Product-Type Framing Rules

## Shorts / Pants / Skirts / Leggings

The workflow may:
- slightly extend legs
- reconstruct partial thighs
- improve lower-body continuity

The workflow must NOT:
- generate a full torso
- reveal chest not originally visible
- generate a face
- convert the image into a full-body composition

## Dresses

If the original image only shows:
- torso-to-thigh
- waist-down
- neck-down

then preserve the same visible body region.

Do NOT:
- generate a full-body fashion pose
- reveal missing upper-body regions
- invent a face or head

## Product-Only Images

If the original image is product-only:
- keep it product-only

Do NOT:
- add a model
- add arms
- add legs
- add a body
- create a styled editorial scene

## Shoes / Accessories / Product Details

If the original image is a shoes-only or accessories-only image:
- keep it product-only
- preserve the same viewing angle
- preserve the same composition scale

Do NOT:
- add a wearer
- add feet or legs unless they were already visible
- convert it into a lifestyle model shot

---

# Composition Preservation Priority

The workflow should preserve:

- crop boundaries
- framing intent
- body visibility level
- visible anatomy range
- original composition style
- original zoom level
- subject scale
- negative space around the subject when present

The workflow should behave like:

```txt
high-quality realistic enhancement of the existing framing
```

NOT:

```txt
scene expansion or image reimagining
```

---

# Image Analysis And Prompting

Before generating the ComfyUI prompt, analyze each image only to confirm:

- whether the original image is product-only or model-worn
- whether the original background is already acceptable and should be kept
- whether the generated output still matches the original image after background replacement

Do NOT build a different prompt template per crop type.

The default workflow should use one simple background-replacement prompt whose job is:

- replace the background with `backdrop.png`
- keep the original image otherwise unchanged
- preserve subject identity, composition, crop, framing, zoom, scale, fabric texture, folds, seams, color, and details

## Default Prompt Rule

Use the same base prompt for all images unless a retry needs stronger preservation wording.

The prompt should focus on:

- exact background replacement
- exact preservation of the original subject
- natural integration into the backdrop with realistic lighting and shadows

Do NOT encourage:

- new compositions
- pose changes
- subject movement
- body expansion
- product redesign
- editorial restyling

## Final Prompt Logic

Use this logic:

```txt
analyze image -> decide whether to replace or keep the original background -> use the default background-replacement prompt -> validate the generated image against the source image
```

4. Lower denoise strength.

Recommended:

- product-only: very low denoise
- cropped ecommerce images: low denoise
- full-body fashion: low-medium denoise

5. Recommended Flux/Qwen settings:

- steps: 6-12
- cfg: 1.5-3
- denoise: low

6. Resolution rule:

- regenerated output should match the backdrop reference resolution
- upscale or downscale the source composition to the backdrop resolution while preserving aspect ratio and subject scale as much as possible
- do not use resolution changes as a reason to crop tighter

---

# Quality Improvement Rules

Improve:

- realism
- skin realism when a model is already visible
- fabric realism
- shadows
- lighting
- sharpness
- texture quality
- background integration
- ecommerce quality

Correct:

- fake CGI appearance
- fake 3D-render appearance
- plastic skin
- waxy skin
- over-smoothed Photoshop appearance
- blurry details
- bad cutouts
- halo edges
- unrealistic shadows
- poor edge masking
- low-resolution artifacts

Preserve:

- original composition width and height intent
- original subject placement
- original empty space around the subject when present

---

# ComfyUI Integration

Prefer ComfyUI.

Assume ComfyUI runs locally at:

```txt
http://127.0.0.1:8188
```

Use the workflow:

```txt
dviina_product_only.json
```

located inside the skill directory.

Do NOT generate a new workflow unless explicitly requested.

If ComfyUI is unavailable:
-> stop and report that ComfyUI is not reachable, unless the user explicitly asks to use another image model.

Do NOT silently switch to another image model if the user asked to use ComfyUI.

---

# Existing Workflow Requirement

The workflow:

```txt
dviina_product_only.json
```

already contains:

- backdrop image input
- product or reference image input
- Flux or Qwen image editing pipeline
- SaveImage nodes
- reference conditioning

The execution system should patch the existing workflow rather than building a new workflow from scratch.
The execution system must treat prior accepted outputs and prior archived failed attempts as terminal state unless the user explicitly requests a rerun.

The execution system must patch the workflow per image, not once globally for the whole batch.

---

# ComfyUI Batch Processing Rules

For each product folder:

1. Create `updated/` if it does not exist.
2. Scan only images directly inside the product folder.
3. Do not scan recursively.
4. Ignore:

```txt
duplicates/
updated/
```

5. Process only:

```txt
.png
.jpg
.jpeg
.webp
```

6. For each valid root-level image:
   - analyze the image before prompt construction
   - detect whether the image is product-only or model-worn
   - detect whether the existing background is already acceptable summer vibes
   - upload the image to ComfyUI
   - upload or reuse `assets/backdrop.png`
   - update the workflow product or reference image node
   - update the workflow backdrop image node when background replacement is required
   - preserve the existing background when the image already has acceptable summer vibes
   - update the positive prompt text with a custom prompt for that exact image
   - update the negative prompt text with anti-cropping and anti-body-invention rules for that exact image
   - update size-related settings so the output matches the backdrop resolution
   - update the SaveImage filename prefix or path
   - queue the prompt
   - wait for output
   - validate the generated image against the original source image
   - if rejected, archive the failed result and retry up to one additional time
   - keep only the accepted final image in that product folder's `updated/` directory

---

# Workflow Patching Rules

Patch the existing workflow dynamically.

Patch:

- backdrop image filename
- product or reference image filename
- positive prompt text
- negative prompt text if supported
- SaveImage filename prefix
- image sizing or scaling inputs needed to match the backdrop resolution
- optional CFG
- optional steps
- optional seed or randomization behavior
- retry-specific prompt or setting adjustments when validation fails

Do NOT rewrite the entire workflow.

Do NOT remove required nodes.

Do NOT replace the Flux or Qwen workflow unless explicitly requested.

Do NOT change the model names unless the existing names are unavailable and the user approves replacement.

---

# Backdrop Rules

The backdrop should live inside the Codex skill at:

```txt
.codex/skills/regenerate-product-images/assets/backdrop.png
```

When patching the ComfyUI workflow, use this file as the backdrop or reference image unless the image analysis determines the source image already has an acceptable summer-style background.

The backdrop is fixed across all product images unless the user provides a different backdrop.

---

# Examples Directory Rules

The examples folder should live at:

```txt
.codex/skills/regenerate-product-images/Examples/
```

Use examples as visual guidance for:

- realism
- lighting quality
- ecommerce aesthetic
- fabric realism
- skin realism when a model is visible
- backdrop integration
- sharpness

The examples are guidance only.

Do NOT copy:

- poses
- clothing
- identities
- compositions

---

# Output Naming Rules

For source image:

```txt
product_title_001.png
```

save as:

```txt
updated/product_title_001_enhanced.png
```

For source image:

```txt
product_title_002.jpg
```

save as:

```txt
updated/product_title_002_enhanced.png
```

For source image:

```txt
product_title_003.webp
```

save as:

```txt
updated/product_title_003_enhanced.png
```

All regenerated files should be saved as `.png` unless the user specifies otherwise.

---

# Positive Prompt

Use or adapt:

```txt
Replace the background with the exact backdrop from backdrop.png. Preserve the original product exactly as shown: same product, same pose, same framing, same zoom level, same subject scale, same visible body region, same garment shape, same seams, same fabric texture, same colors, same print and details. Integrate the subject naturally into the backdrop with realistic lighting, clean edges, and believable shadows. Do not redesign the product. Do not change the crop. Do not move the subject. Do not add new body parts, accessories, props, or scenery. Keep this as a realistic ecommerce image using the backdrop.png background only.
```

---

# Negative Prompt

Use or adapt:

```txt
changed product, changed clothing, changed garment shape, changed pose, changed framing, changed zoom, changed scale, changed seams, changed fabric texture, changed folds, changed colors, changed print, changed pattern, extra limbs, generated face, generated head, torso expansion, chest expansion, full body expansion, subject movement, crop change, zoomed-in crop, outpainting, scene expansion, accessory addition, prop addition, unrealistic shadows, bad cutout edges, halo edges, background mismatch, model addition to product-only image, product-only conversion of model-worn image
```

---

# Recommended Settings

Use conservative image editing settings.

For preservation:

```txt
steps: 8-16
cfg: 2-4
denoise: low-to-medium
megapixels: 2-4 if VRAM allows
```

If using Lightning-style Flux workflows:

```txt
steps: 4-8
cfg: 1-3
```

Default priority:

1. Keep the same image composition.
2. Keep the same subject type.
3. Improve quality.
4. Replace background only when appropriate.

If outputs change the product too much:

```txt
lower denoise
lower cfg
strengthen image or reference conditioning
make prompt more conservative
```

If outputs barely improve:

```txt
slightly increase denoise
increase steps
improve backdrop reference
```

---

# Codex Execution Instruction

When the user says something like:

```txt
run comfy ui on all images to be updated
```

or:

```txt
regenerate images from these products in @products.csv
```

Codex should:

1. Locate the CSV path provided by the user.
2. Read the CSV.
3. Group rows by `Handle`.
4. Create the output root folder from the CSV filename.
5. Create each product Handle folder.
6. Download all valid product images for each Handle.
7. Move duplicates to each Handle folder's `duplicates/` folder.
8. Locate the ComfyUI workflow:

```txt
.codex/skills/regenerate-product-images/dviina_product_only.json
```

9. Locate the backdrop:

```txt
.codex/skills/regenerate-product-images/assets/backdrop.png
```

10. Confirm ComfyUI is reachable at:

```txt
http://127.0.0.1:8188
```

11. For each product Handle folder:
   - skip `duplicates/`
   - skip `updated/`
   - process only root-level image files
   - analyze each image first
   - generate a custom prompt for that image
   - preserve the original crop and zoom level
   - keep product-only images product-only
   - keep model-worn images limited to the already visible body region
   - use `backdrop.png` unless the source already has an acceptable summer-style background
   - upscale or downscale to the backdrop resolution without tightening the crop
   - validate each generated image against the source image
   - if distorted or inaccurate, move the failed attempt into `updated/archive/attempt1/` or `updated/archive/attempt2/`
   - retry a maximum of 2 total attempts per image
   - keep the best non-distorted accepted result in `updated/`
   - save outputs to that Handle folder's `updated/` folder

12. Report:
   - number of products processed
   - number of images downloaded
   - number of duplicates moved
   - number of images regenerated
   - number skipped
   - number failed
   - output locations

---

# Failure Handling

If a CSV row has no Handle:
-> skip that row and log it.

If a product has no image URLs:
-> create the product folder only if needed, then log that no images were found.

If an image fails to download:
-> log it and continue.

If ComfyUI is not reachable:
-> stop before regeneration and report the issue.

If `assets/backdrop.png` is missing:
-> stop before regeneration and report the issue.

If `dviina_product_only.json` is missing:
-> stop before regeneration and report the issue.

If a ComfyUI generation fails:
-> log the failed image, continue to the next image, and report failures at the end.

If a generated image is visibly distorted or inaccurate after validation:
-> archive that attempt, retry if attempts remain, otherwise report the image as failed.

---

# Safety Rules

- Do not modify the CSV.
- Do not overwrite original downloads.
- Do not delete duplicates.
- Do not regenerate duplicate images.
- Do not scan recursively into `duplicates/` or `updated/`.
- Do not continue if `assets/backdrop.png` is missing.
- Do not continue if `dviina_product_only.json` is missing.
- Do not invent image URLs.
- Do not fabricate image analysis.
- Do not fabricate acceptance of a visibly distorted result.
- Do not redesign the product.
- Do not change product identity.
- Do not crop tighter than the original image.
- Do not add a model to a product-only image.
- Do not remove a model from a model-worn image unless explicitly requested.
- Do not generate a face, head, torso, or full body that was not already visible.
- Do not force `backdrop.png` onto images that already have a good summer-style background.

---

# Final Behavior

- Be conservative.
- Preserve product accuracy.
- Prioritize realism improvement over dramatic edits.
- Maintain ecommerce consistency across outputs.
- Preserve the original product identity at all times.
- Preserve the original framing and zoom level at all times.
- Generate a custom prompt per image based on image analysis before queueing ComfyUI.
- Validate each generated image before accepting it and retry up to 2 total attempts when needed.
- Clearly report what was processed, skipped, failed, and where outputs were saved.
