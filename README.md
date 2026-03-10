# FiveM Blip Images

A collection of all FiveM/GTA V blip images, organized by blip index. This repository contains 700+ blip sprites extracted from the game, available in PNG and GIF formats.

## Structure

```
blips/
├── 0.gif
├── 1.png
├── 2.gif
├── ...
└── 957.png
```

Each file is named with its corresponding blip index (e.g., `1.png` corresponds to blip sprite index 1).

## Image Formats

- **PNG** - Static blip images (majority of blips)
- **GIF** - Animated blip images (blips with animations)

### Animated Blips (GIF)

The following blip indices are animated and stored as GIF files:
- 0, 2, 3, 11, 12, 13, 14, 15, 41, 42, 161, 353, 422

All other blips are static PNG images.

## Installation

Copy the `blips` folder into your project's assets directory.

## TypeScript Helper

Use this helper to get the correct image path for a given blip index:

```typescript
/**
 * Set of blip indices that are animated (GIF format)
 */
const ANIMATED_BLIPS: ReadonlySet<number> = new Set([
  0, 2, 3, 11, 12, 13, 14, 15, 41, 42, 161, 353, 422
]);

/**
 * Gets the file extension for a given blip index
 * @param blipIndex - The blip sprite index
 * @returns The file extension ('gif' for animated blips, 'png' for static)
 */
export function getBlipExtension(blipIndex: number): 'png' | 'gif' {
  return ANIMATED_BLIPS.has(blipIndex) ? 'gif' : 'png';
}

/**
 * Gets the filename for a given blip index
 * @param blipIndex - The blip sprite index
 * @returns The filename with correct extension (e.g., "1.png" or "0.gif")
 */
export function getBlipFilename(blipIndex: number): string {
  return `${blipIndex}.${getBlipExtension(blipIndex)}`;
}

/**
 * Gets the path to a blip image relative to your assets directory
 * @param blipIndex - The blip sprite index
 * @param basePath - Base path to the blips folder (default: 'blips')
 * @returns The path to the blip image
 */
export function getBlipPath(blipIndex: number, basePath: string = 'blips'): string {
  return `${basePath}/${getBlipFilename(blipIndex)}`;
}

/**
 * Checks if a blip index has an animated sprite
 * @param blipIndex - The blip sprite index
 * @returns True if the blip is animated (GIF), false if static (PNG)
 */
export function isAnimatedBlip(blipIndex: number): boolean {
  return ANIMATED_BLIPS.has(blipIndex);
}
```

### Example Usage

```typescript
// Get the path for blip index 1 (static)
const path1 = getBlipPath(1);  // "blips/1.png"

// Get the path for blip index 0 (animated)
const path0 = getBlipPath(0);  // "blips/0.gif"

// With custom base path
const customPath = getBlipPath(1, 'assets/images/blips');  // "assets/images/blips/1.png"

// Check if a blip is animated
const isAnimated = isAnimatedBlip(161);  // true

// Use in an img element (React example)
<img src={getBlipPath(blipId)} alt={`Blip ${blipId}`} />
```

## FiveM Integration

These blip indices correspond to the sprite IDs used in FiveM's native functions:

```lua
SetBlipSprite(blip, 1)  -- corresponds to blips/1.png
```

## Reference

For a complete list of blip IDs and their meanings, refer to the [FiveM Blips Documentation](https://docs.fivem.net/docs/game-references/blips/).

## License

These images are extracted from Grand Theft Auto V and are property of Rockstar Games. This repository is intended for reference and development purposes within the FiveM community.