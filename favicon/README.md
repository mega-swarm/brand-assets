# Favicon

Simplified bee badge (no antennae, bolder strokes) so it holds up at 16px. Filled Navy so it reads on any browser tab colour.

| File | Use |
| --- | --- |
| `favicon.svg` | Modern browsers |
| `favicon.ico` | Legacy fallback (16, 32, 48) |
| `favicon-16.png`, `favicon-32.png` | Explicit PNG sizes |
| `apple-touch-icon.png` | iOS home screen (180x180) |
| `android-chrome-192.png`, `android-chrome-512.png` | Android / web manifest |

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```
