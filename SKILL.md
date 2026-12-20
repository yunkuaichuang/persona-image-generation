---
name: persona-image-generation
description: Generate realistic, memorable, non-lookalike persona images from a specific character description. Use when creating preset personas, digital-human references, or character assets, or when generated faces look fake, dated, or identical.
---

# Persona Image Generation

Generate persona images that look like a specific person, not a stock photo, and keep them as reusable character assets.

## Core judgement

Whether a persona looks fake depends mostly on how specific the description is, not on the model. A generic description (age + gender + smile + plain background) reliably produces a studio stock look. Describe who this person is.

## Writing the description

- Write one flowing, natural description of the person — identity and occupation, appearance, hairstyle, clothing, and a few meaningful personal details — rather than a labelled field list.
- Be specific and internally consistent: age, occupation, and styling should agree with each other.
- Avoid beauty-template language and stacked style buzzwords; they trigger a filtered, airbrushed look.
- Give the person a distinguishing, memorable feature instead of perfect symmetry.
- Put them in a setting that fits their life or work, with natural light, rather than a plain studio backdrop — unless the asset explicitly needs a plain background.
- Prefer a candid moment over a posed, front-facing, symmetrical stance.

## Workflow

1. Define the roster first: each persona's identity and personality in one line, with a sensible spread across the set.
2. Write a specific description per person and generate.
3. Judge the result by eye: does it look fake, does it resemble another persona in the set, are hands/face distorted, does the age read correctly? If not, revise the description and regenerate — do not ship near-misses.
4. Finalise assets with consistent cropping and naming, and record them in a manifest for reuse.
5. Preset personas must be generated people who do not exist. Never search for and use a real person's face; a user's own or authorised photo goes through an upload channel, kept separate from presets.

## Model choice

Pick by cost, licence, and how well the model handles your description language. Verify licence and pricing before integrating any external workflow.
