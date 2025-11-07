## npm

```bash
npm install video-ambient-glow
```

## yarn

```bash
yarn add video-ambient-glow
```

## pnpm

```bash
pnpm add video-ambient-glow
```

## Import Methods

The package **automatically detects your environment** and serves the optimal format. No configuration needed!

### ES Modules (ESM) - Recommended

Modern bundlers and environments automatically use this format:

```typescript
import { AmbientGlow } from 'video-ambient-glow'

// Import types (TypeScript)
import type { GlowOptions } from 'video-ambient-glow'
// or directly from types export
import type { GlowOptions } from 'video-ambient-glow/types'
```

### CommonJS (CJS) - Node.js

Automatically used in Node.js environments:

```javascript
const { AmbientGlow } = require('video-ambient-glow')
```

### UMD (Browser Script Tags)

For direct browser usage without bundlers:

```html
<!-- UMD Bundle - Creates global VideoAmbientGlow -->
<script src="https://unpkg.com/video-ambient-glow/dist/index.umd.js"></script>
<script>
  const video = document.querySelector('video')
  const glow = new VideoAmbientGlow.AmbientGlow(video, {
    blur: 96,
    opacity: 0.65
  })
  video.play()
</script>
```

### CDN (ES Modules)

For modern browsers with native ES module support:

```html
<script type="module">
  import { AmbientGlow } from 'https://unpkg.com/video-ambient-glow/dist/index.js'
  // Alternative CDNs:
  // import { AmbientGlow } from 'https://cdn.jsdelivr.net/npm/video-ambient-glow/dist/index.js'
  // import { AmbientGlow } from 'https://cdn.skypack.dev/video-ambient-glow'

  const video = document.querySelector('video')
  const glow = new AmbientGlow(video)
  video.play()
</script>
```

### Dynamic Import

For code-splitting and lazy loading:

```javascript
// Basic dynamic import
const { AmbientGlow } = await import('video-ambient-glow')

// In a function
async function loadGlow() {
  const { AmbientGlow } = await import('video-ambient-glow')
  return new AmbientGlow(video)
}

// With error handling
try {
  const { AmbientGlow } = await import('video-ambient-glow')
  const glow = new AmbientGlow(video)
} catch (error) {
  console.error('Failed to load video-ambient-glow:', error)
}
```

## TypeScript Support

TypeScript type definitions are included in the package. No additional `@types` package is needed.

## Auto-Detection & Bundler Support

### Supported Bundlers

The package automatically works with all modern bundlers:

- ✅ **Webpack 5+** - Auto-detects ESM/CJS, tree-shaking enabled
- ✅ **Vite** - Native ESM support with optimal dev/build experience  
- ✅ **Rollup** - Tree-shaking and code-splitting compatible
- ✅ **Parcel 2+** - Zero configuration, automatic format detection
- ✅ **esbuild** - Fast builds with ESM support
- ✅ **Snowpack/Astro** - Native ESM, no transpilation needed

### Package Exports

The package uses Node.js [conditional exports](https://nodejs.org/api/packages.html#conditional-exports) to serve the right format:

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "browser": "./dist/index.js",      // Browser bundlers
      "import": "./dist/index.js",       // ESM imports  
      "require": "./dist/index.cjs",     // CommonJS
      "default": "./dist/index.js"       // Fallback
    },
    "./umd": "./dist/index.umd.js",      // UMD build
    "./types": "./dist/types.d.ts"       // Direct type access
  }
}
```

## Package Size

- **ESM Build**: ~5.8KB minified, ~2.0KB gzipped
- **CJS Build**: ~5.9KB minified, ~2.1KB gzipped  
- **UMD Build**: ~6.2KB minified, ~2.2KB gzipped
- **Zero runtime dependencies**
- **Tree-shakeable** (`sideEffects: false`)

## Requirements

### Browser Support

- **Modern browsers** with support for:
  - HTML5 Video API
  - Canvas 2D Context  
  - CSS Filters (for blur, brightness, saturation)
  - ES2022 features (or transpiled by your bundler)

### Node.js (for development)

- **Node.js 18+** (specified in package.json engines)

## Next Steps

After installation, check out the [API Reference](API-Reference) to get started, or see [Framework Integration](Framework-Integration) for examples with your favorite framework.
