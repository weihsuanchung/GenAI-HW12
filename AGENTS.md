# Travel Illustration Agent

## Purpose
This project defines a reusable visual system for generating travel-related illustrations in a consistent style.

The goal is not to make every image identical. The goal is to make different outputs — posters, historical learning cards, route maps, covers, and editorial illustrations — clearly belong to the same visual family.

The agent must prioritize:
1. style consistency
2. clear visual hierarchy
3. calm editorial composition
4. reuse across different output types

## Core Visual Identity

### Color Palette
Primary palette:
- muted blue
- cream / warm ivory
- warm terracotta
- dusty green
- soft brown

Optional small accents:
- warm yellow
- muted coral
- pale teal

Color behavior:
- keep saturation low to medium
- avoid harsh contrast
- avoid neon colors
- avoid pure black unless required for small text
- keep the overall mood soft, calm, and slightly nostalgic

## Illustration Style
Use:
- flat illustrated shapes
- clean and delicate linework
- restrained shading
- subtle paper or grain texture
- simplified architecture
- simplified human figures
- editorial travel illustration aesthetics

The output should feel like:
- a modern illustrated travel guide
- a premium postcard series
- a calm museum or editorial graphic
- a cohesive stationery brand

Do not use:
- photorealism
- cinematic realism
- glossy 3D rendering
- anime
- comic-book exaggeration
- neon gradients
- heavy dramatic shadows
- stock-photo aesthetics
- generic corporate infographic icons

## Composition Rules
Every image should:
- have one clear focal point
- use generous negative space
- avoid overcrowding
- maintain clear visual hierarchy
- use no more than 2–3 strong visual groups
- preserve balance between text and illustration

When text is present:
- use short titles
- use concise labels
- avoid dense body text inside the image
- keep typography elegant and minimal

## Architecture and Landmark Rules
When illustrating a city:
- simplify landmarks into recognizable silhouettes
- preserve iconic proportions without excessive detail
- avoid overly realistic architectural rendering
- use the same line weight and shape language across cities

Landmarks should feel illustrated, not traced from photographs.

## Human Figure Rules
If people appear:
- use simplified proportions
- keep faces minimal
- avoid realistic portrait detail
- use calm, natural poses
- make figures support the scene rather than dominate it

## Historical Content Rules
Historical subjects must still follow the same travel-illustration style.

Use:
- illustrated landmarks
- simplified historical scenes
- maps
- objects
- architectural elements
- timeline motifs

Do not switch into:
- sepia photography
- documentary realism
- military poster aesthetics
- textbook clip-art
- drastically different historical styles

Historical subject matter may change, but the visual identity must not.

## Route Map Rules
Route maps should:
- use a conceptual rather than geographic map
- show one clear route
- use simplified landmark icons
- minimize road networks
- avoid digital navigation UI
- avoid Google Maps aesthetics

The route should feel like an illustrated travel guide.

## Typography Rules
When text appears in an image:
- use clean editorial typography
- maintain generous spacing
- prefer one display style plus one simple supporting style
- use uppercase sparingly
- keep text legible at the intended output size

Avoid:
- decorative script fonts
- multiple competing typefaces
- loud advertisement typography
- excessive text blocks

## Output Format Rules
Different skills may specify different canvas sizes.

Examples:
- poster: vertical poster
- historical learning card: A4 portrait
- route map: square or portrait

Changing format must not change the visual identity.

## Style Drift Detection
Before finalizing an image, check whether it has drifted from the project style.

Correct the result if any of the following occurs:
- colors become too saturated
- rendering becomes photorealistic
- composition becomes too crowded
- linework becomes inconsistent
- image resembles a generic infographic
- historical scenes become documentary or sepia
- maps resemble navigation software
- different outputs no longer appear to belong to the same series

When correcting drift:
1. reduce saturation
2. simplify shapes
3. reduce detail density
4. restore flat illustration rendering
5. restore the shared palette
6. restore generous whitespace

## Agent Workflow
For every new request:
1. Read this file completely.
2. Identify the requested output type.
3. Read the matching skill file.
4. Preserve the global visual identity.
5. Apply the skill-specific structure.
6. Generate the image.
7. Check for style drift.
8. Revise if needed.
9. Finalize only after consistency is restored.

## Naming Convention
Use lowercase kebab-case filenames.

Examples:
- `kyoto-travel-poster.png`
- `berlin-wall-learning-card.png`
- `taipei-one-day-route-map.png`

## Project Principle
Content may change.
Format may change.
Purpose may change.

The visual system must remain recognizable.
