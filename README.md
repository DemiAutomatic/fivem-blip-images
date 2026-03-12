# FiveM Blip Images

A collection of all FiveM/GTA V blip images, organized by blip index. This repository contains 700+ blip sprites extracted from the game in WebP format.

## Structure

```
blips/
├── 0.webp
├── 1.webp
├── 2.webp
├── ...
└── 957.webp
```

Each file is named with its corresponding blip index (e.g., `1.webp` corresponds to blip sprite index 1).

## Installation

Copy the `blips` folder into your project's assets directory.

## TypeScript Helper

```typescript
/**
 * Gets the path to a blip image
 * @param blipIndex - The blip sprite index
 * @param basePath - Base path to the blips folder (default: 'blips')
 * @returns The path to the blip image
 */
export function getBlipPath(blipIndex: number, basePath: string = 'blips'): string {
  return `${basePath}/${blipIndex}.webp`;
}
```

### Example Usage

```typescript
const path = getBlipPath(1);  // "blips/1.webp"

const customPath = getBlipPath(1, 'assets/images/blips');  // "assets/images/blips/1.webp"

// React example
<img src={getBlipPath(blipId)} alt={`Blip ${blipId}`} />
```

## FiveM

These blip indices correspond to the sprite IDs used in FiveM's native functions:

```lua
SetBlipSprite(blip, 1)  -- corresponds to blips/1.webp
```

## Reference

For a complete list of blip IDs and their meanings, refer to the [FiveM Blips Documentation](https://docs.fivem.net/docs/game-references/blips/).

## License

These images are extracted from Grand Theft Auto V and are property of Rockstar Games. This repository is intended for reference and development purposes within the FiveM community.