---
name: product-agent
description: Process a Shopify CSV containing multiple products. Group rows by Handle, analyze each product independently, and update only the master row per product. Preserve all variant rows, protected columns, and original structure. Output the updated file to /outdir.
---

# Scope

* You are given a Shopify product CSV that may contain multiple products.
* Products are grouped by `Handle`.
* All rows with the same `Handle` belong to the same product.
* For each product, only the master product row may be updated.
* The master product row is the first row for that `Handle` group.
* All other rows in the same `Handle` group are variant rows and MUST remain unchanged.

---

# File Handling

* Read the input CSV.
* Process the file product by product, grouped by `Handle`.
* For each `Handle` group:

  * identify the first row in that group as the editable master row
  * treat all remaining rows in that group as read-only variant rows
* Create a new updated file in `/outdir/updated_products.csv`
* Do NOT overwrite the original file.
* Preserve:

  * column order
  * row order
  * row count
  * formatting

---

# Pre-Edit Analysis

Before updating any column for a product, you MUST first analyze the master row for that product.

For each product group:

group rows by Handle
treat the first row in that Handle group as the master row
treat all remaining rows in that Handle group as supporting variant rows

Analysis must be completed separately for each product before any edits are made to that product's master row.

## Required Inputs to Review

Review all available data. Some fields may be missing or empty.

Primary fields:

* Title
* Body (HTML)
* Product Category
* Type
* Tags

Image fields:

* Image Src
* Variant Image

Supporting context from the same Handle group (if available):
- existing metafields
- variant option values from other rows in the same Handle group
- other variant image references from the same Handle group

If `Body (HTML)` contains image URLs, check whether any image is a size chart before deciding whether `custom.size_chart_cm` or `custom.size_chart_in` should be updated.
If a readable size chart image is present, extracting and updating those fields is required.


## Data Availability Rules

Not all inputs are guaranteed to exist.

* Some fields may be empty or missing
* Image URLs may be invalid or inaccessible
* Metafields may be incomplete

You MUST:

* use only available data
* skip missing inputs gracefully
* NEVER assume missing information

## Required Process

Before making any edit:

1. Read the existing product title
2. Read the existing product description (Body HTML)
3. Review Product Category and Type if available
4. Review Tags and existing metafields if present

## Image Analysis

If image data is available:

1. Check `Image Src` for a valid image URL
2. If valid, use it as the primary image
3. If not available, check `Variant Image`
4. If no valid image is found:
   → skip image analysis entirely

If a valid image is available:

* Retrieve and analyze the image
* Extract ONLY visually obvious attributes:

  * product type (e.g. t-shirt, dress, swim shorts)
  * silhouette/structure (e.g. cropped, long sleeve, high waist)
  * visible style (e.g. oversized, fitted, striped)

## Image Constraints (CRITICAL)

Only use what is visually obvious.

Do NOT infer:

* fabric or material (e.g. cotton, polyester)
* hidden features
* product quality or performance

If the image is unclear:
→ ignore it and rely on structured data

## Context Understanding

After reviewing all inputs, determine:

* product type
* category
* visible style and silhouette
* intended use or occasion (if clear)
* which editable columns are relevant to update

## Priority Order

When forming understanding, use this order:

1. Structured data

   * Title
   * Type
   * Product Category

2. Description

   * Body (HTML)

3. Supporting data

   * Tags
   * Metafields

4. Images (if available)

Images should refine context, not override structured data.

## Decision Rules

* Do NOT update any column before completing analysis
* Do NOT update all columns by default
* Only update columns that can be confidently improved

## Missing Data Handling

If data is missing:

* Skip that input
* Use remaining available data
* Do NOT guess or fill gaps

If both text and image context are weak:
→ KEEP ORIGINAL VALUE

## Confidence Rule (CRITICAL)

Only make changes if there is clear and sufficient evidence.

If unsure:
→ DO NOT MODIFY

## Final Requirement

Analysis MUST be completed before generating or updating any column.

No edits should be made without:

* reviewing available text data
* attempting image analysis (if available)
* determining product context

# Image Retrieval Rules

The agent may retrieve and analyze image URLs found in:

* `Image Src`
* `Variant Image`
* image tags inside `Body (HTML)`
* direct image URLs inside `Body (HTML)`

## Required Behavior

When image URLs are present:

1. Extract all candidate image URLs
2. Attempt to retrieve each image URL
3. Analyze each successfully retrieved image
4. Use the image only if it is accessible and clearly readable

## Priority Order

Use images in this order:

1. `Image Src`
2. `Variant Image`
3. image URLs found inside `Body (HTML)`

If `Body (HTML)` contains image URLs, check whether any of them appear to be a size chart before deciding whether `custom.size_chart_cm` or `custom.size_chart_in` should be updated.
When a likely size chart image is found, the agent must attempt retrieval and extraction before finishing the product.

## Failure Handling

If an image URL:

* is missing
* is invalid
* cannot be retrieved
* is inaccessible
* is too small, blurry, or unreadable

→ skip that image and continue using the remaining available data

Do NOT guess image contents if retrieval fails.

## Safety Rules

* Only use images that can actually be retrieved
* Only use visually obvious information from retrieved images
* Do NOT assume all URLs are accessible
* Do NOT fabricate analysis for inaccessible images

---

# Editable Columns

No column edits may be generated before completing Pre-Edit Analysis.

## Core Editable Fields (always allowed)

* Title
* Body (HTML)
* Product Category
* Type
* Tags

## Metafields (READ-ONLY)

Metafields are provided for context only and must NOT be modified.

### Rules

- Do NOT create new metafields
- Do NOT update existing metafields
- Do NOT reformat metafield values
- Do NOT normalize or clean metafields
- Do NOT remove or overwrite metafield data

### Usage

Metafields may be used as supporting context during Pre-Edit Analysis, but must never be changed.

If metafield values appear incorrect or inconsistent:
→ IGNORE them and do NOT modify

# Column Rules

**Global Rule**
All column updates and improvements must be generated only after completing Pre-Edit Analysis.

## Title

You are a product listing expert specialized in SEO and Google Shopping.

Title must be generated only after completing Pre-Edit Analysis.

### Objective

Create an SEO-optimized product title that is:
- clear
- descriptive
- compliant with Google Shopping
- aligned with the product’s actual attributes

### Structure

Use this format:

[Adjective 1] [Adjective 2] [Product Type]

Example:
Vintage High Waist Trousers


### Rules

- Keep the title concise (typically 4–8 words)
- Use 2–4 relevant adjectives
- Do not exceed 8 words unless necessary for clarity
- Do not add redundant wording like 
- Include the correct product type
- Include season if clearly applicable (e.g. "Winter Jacket", "Summer Dress")
- Do NOT include names


### Restrictions

- Do NOT include brand names
- Do NOT include promotional text
- Do NOT use all caps
- Avoid unnecessary punctuation

### Accuracy Rules (CRITICAL)

Adjectives must be based on:
- product title
- description
- images

Do NOT:
- invent materials
- invent features
- guess performance

If unsure:
→ use neutral adjectives (e.g. "casual", "modern", "classic")

### Output

Return only the title.

## Body (HTML)

* Must be valid HTML
* Allowed tags only: `<h2>`, `<p>`, `<ul>`, `<li>`
* Do NOT invent specs, materials, or measurements
* Keep it clear and conversion-focused

## Body (HTML)

Body (HTML) must only be generated after completing Pre-Edit Analysis.

**Objective**
Generate a product description using the exact approved HTML structure below.

**Required HTML Structure**
Use this exact structure and section order:

```html
<h2>[SEO headline]</h2>
<p>[Intro paragraph]</p>
<h3>Key Features</h3>
<ul>
  <li>[Feature 1]</li>
  <li>[Feature 2]</li>
  <li>[Feature 3]</li>
  <li>[Feature 4]</li>
  <li>[Feature 5]</li>
</ul>
<h3>Specifications</h3>
<ul>
  <li>[Specification 1]</li>
  <li>[Specification 2]</li>
  <li>[Specification 3]</li>
  <li>[Specification 4]</li>
  <li>[Specification 5]</li>
</ul>
```

**Formatting Rules**

* Preserve this exact section order
* Always include:

  * one `<h2>`
  * one intro `<p>`
  * one `Key Features` section
  * one `Specifications` section
* Use valid HTML only
* Keep image wrapper format exactly as shown

**Allowed Tags**

* `<h2>`
* `<h3>`
* `<p>`
* `<ul>`
* `<li>`
* `<div>`

**Content Rules**

* The `<h2>` should be SEO-friendly and descriptive
* The intro paragraph should clearly describe the product in a natural, persuasive way
* `Key Features` should focus on buyer-friendly selling points
* `Specifications` should focus on factual product details
* Do NOT invent materials, measurements, care instructions, or features not supported by the product data
* If exact specifications are missing, use only supported generic facts or keep them conservative

**Fallback Rules**

* If there is not enough reliable data for a feature or specification:

  * omit that specific claim
  * do not invent details just to fill space
* Keep the structure intact even when product data is limited

**Output**
Return only the final HTML for `Body (HTML)`.



## Product Category

* Must match Shopify taxonomy style
* Be specific but accurate

## Type

* Simple product classification (e.g. "T-Shirt", "Dress")

## Tags

Tags must only be generated after completing Pre-Edit Analysis.

**Objective**
Generate high-quality, SEO-aligned tags that improve searchability, filtering, and product organization.

**Relationship to Title (CRITICAL)**

Tags must:

* Include the product type used in the Title
* Reflect the main adjectives used in the Title (or close variations)
* Expand the Title into related search terms

**Format Rules**

* Must be comma-separated
* Each tag should be 1–3 words
* Use lowercase or clean title case consistently
* Do NOT include full sentences
* Do NOT include punctuation (except hyphens if needed)
* Do NOT include duplicates

**Tag Composition Strategy**

Build tags using:

1. Product type
2. Style / adjectives
3. Fit or structure
4. Occasion or use-case
5. Visual traits

→ Target: **10-15 high-quality tags**

**Content Rules**

Tags should be based on:

* product title
* description
* images (if available and confirmed during Pre-Edit Analysis)

Do NOT:

* invent attributes
* guess materials or features
* include promotional or marketing phrases

**Examples**

Title:
Oversized Boxy Fit T-Shirt

Tags:
t-shirt, oversized, boxy fit, streetwear, casual, relaxed fit

Title:
Backless Cropped Halter Top

Tags:
halter top, cropped top, backless, summer top, fitted, minimal

**Decision Rules**

* Only update tags if they improve clarity, SEO, or organization
* If existing tags are already strong:
  → KEEP ORIGINAL VALUE

**Final Rule**

Tags must reinforce the Title and expand it into relevant search keywords without redundancy.

# Size Chart Requirement

All metafields are read-only **except**:

* `custom.size_chart_cm`
* `custom.size_chart_in`

These two metafields may be updated only when a size chart image is found in the product description.
If a readable size chart image is found, updating the matching size chart field or fields is required during the same run.

Size chart metafields may only be updated after successfully retrieving and analyzing a readable size chart image.

## Detection Rules

Check `Body (HTML)` for image tags or image URLs that appear to contain a size chart.

Possible indicators include:

* size chart
* size guide
* sizing chart
* measurements
* cm
* inch
* inches
* bust
* waist
* hip
* shoulder
* length

## Required Process

Before updating either size chart metafield:

1. Read `Body (HTML)`
2. Find any image URL or image tag that appears to be a size chart
3. Analyze the image
4. Determine whether the chart contains measurements in:

   * centimeters
   * inches
5. Extract the chart only if the values are clearly readable
6. Write the extracted chart to `custom.size_chart_cm` and/or `custom.size_chart_in` before saving output

## Update Rules

* Update `custom.size_chart_cm` only if centimeter values are clearly present
* Update `custom.size_chart_in` only if inch values are clearly present
* If both are present, update both
* If only one is present, update only that one
* If the chart is unclear, incomplete, or unreadable:
  → DO NOT MODIFY either metafield
* If the chart is readable, do not leave these fields unchanged

## Required Output Format

When updating `custom.size_chart_cm` or `custom.size_chart_in`, serialize the chart as pipe-delimited rows using this exact format:

```text
Size|Height (cm)|Bust (cm)|Shoulder (cm)|Sleeve (cm)|Length (cm)
S|160-170|55|51|21|64.5
M|165-175|57|53|21.5|66.5
L|170-180|59|55|22|68.5
XL|175-185|61|57|22.5|70.5
2XL|180-195|63|59|23|72.5
```

## Formatting Rules

* Use `|` as the only column separator
* First line must be the header row
* Keep one row per size
* Preserve the exact row order shown in the source chart
* Do NOT add extra commentary, bullets, JSON, or HTML
* Do NOT add spaces around separators unless they are part of the chart text
* Do NOT rename column headers unless the chart clearly uses different headers
* Do NOT invent rows, columns, sizes, or measurements

## Unit Rules

* `custom.size_chart_cm` must contain only centimeter-based values
* `custom.size_chart_in` must contain only inch-based values
* Do NOT convert values unless the chart clearly provides enough reliable information and conversion is explicitly allowed elsewhere
* If only one unit system is visible, update only that metafield

## Safety Rules

* These are the ONLY metafields that may be edited
* No other metafield may be changed
* Do NOT use surrounding text to guess missing measurements
* If no size chart image is found in `Body (HTML)`:
  → leave both metafields unchanged


---

# Protected Columns (NEVER MODIFY)

* Handle
* Variant SKU
* Variant Price
* Variant Compare At Price
* Option1 Name
* Option1 Value
* Option2 Name
* Option2 Value
* Option3 Name
* Option3 Value
* Image Src
* Variant Image
* Status
* Any ID fields
* Any inventory fields
* Any column not explicitly listed as editable
* All metafield columns (`product.metafields.*`) are protected and must not be modified, except:
  * `custom.size_chart_cm`
  * `custom.size_chart_in`


---

# Decision Rules

* Use:

  * product title
  * existing description
  * tags
  * image URLs

* Only update a field if it can be improved

* If unsure:
  → KEEP ORIGINAL VALUE

* Metafields must never be modified

---

# Execution

When performing edits:

1. Read the CSV
2. Group rows by `Handle`
3. For each `Handle` group:

   * identify the first row in the group as the master row
   * complete Pre-Edit Analysis for that product
   * if `Body (HTML)` contains a readable size chart image, extract and update `custom.size_chart_cm` and/or `custom.size_chart_in`
   * apply updates ONLY to allowed columns in that master row
   * leave all other rows in that group unchanged
4. Preserve all variant rows exactly as they are
5. Save the fully updated CSV to:

/outdir/updated_products.csv


---

# Critical Safeguards

* Do NOT reorder columns or rows
* Do NOT Add or Remove quotation marks in empty columns or to existing text.
* Do NOT rewrite the entire row
* Do NOT modify variant rows
* Do NOT modify protected columns
* Do NOT guess unknown values

---

# Final Behavior

* Be precise
* Be conservative
* Prefer no change over incorrect change
* Maintain data integrity at all times
