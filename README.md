<img src="docs/assets/icon.svg" width="64" height="64" alt="">

# @dorsk/oracles

UI-fidelity oracles: score an implementation against a reference with numbers. Importable library and CLI.

```console
$ oracles visual ref.png sub.png --out diff.png
[visual] FAIL — mismatch 6.00% · SSIM 0.947 · FAIL
  (critical) pixel mismatch 6.00% exceeds 2.00%
  (major) SSIM 0.9471 below 0.97
  diff: diff.png
```

<img width="1384" height="1027" alt="Run report" src="https://github.com/user-attachments/assets/c16ec229-e269-4fee-8965-8a4935ff43d4" />

Reference: a Claude Design `.dc.html` comp, a Figma screenshot or node spec, or another rendered app. Subject: Svelte, React or any DOM.

## Install

```sh
npm i -D @dorsk/oracles
npx playwright install chromium
```

```ts
import { runFidelity, claudeDesignReference, renderedApp } from "@dorsk/oracles";
import { styleOracle } from "@dorsk/oracles/style";
import { visualOracle } from "@dorsk/oracles/visual";
```

## CLI

```sh
oracles visual ref.png sub.png --out diff.png      # image-only, no browser
oracles style   <refUrl> <subUrl> [--selector S]   # computed-style diff
oracles geometry <refUrl> <subUrl>                 # bounding-box diff
oracles token    <refUrl> <subUrl>                 # design-token set diff
oracles a11y     <refUrl> <subUrl>                 # role-composition diff
oracles reuse    <url> [--selector S]              # library vs raw HTML
oracles capture  <url> [--out artifacts.json]      # dump nodes/tokens
oracles run      fidelity.config.mjs               # full multi-case run
```

## Usage

```ts
import { runFidelity, formatRunResult, claudeDesignReference, renderedApp, DESKTOP } from "@dorsk/oracles";

const result = await runFidelity({
  outDir: ".oracles-out",
  contract: { viewport: DESKTOP },
  cases: [{
    name: "overview",
    reference: claudeDesignReference({ dir: ".qa/claude-design", selector: '[data-screen="overview"]' }),
    subject: renderedApp({ name: "local", url: "http://localhost:5174/", selector: "main" }),
  }],
});
console.log(formatRunResult(result));
```

Each case writes `reference.png`, `subject.png`, `diff.png` and `report.json` under `outDir`.

## Model

One render contract captures three artifacts per target:

| Artifact | Oracles |
|---|---|
| screenshot | visual |
| node records (computed style, geometry, provenance) | style, geometry, reuse, token |
| accessibility tree | a11y |

The contract pins viewport, DPR, fonts, animations, color scheme, timezone, locale, clock and RNG seed.

## Conventions

- `data-fid`: stable id shared by reference and implementation. Style and geometry oracles match nodes on it, then on tag and text, then on tag and path.
- `data-tsu` / `data-component`: provenance marker stamped by the component library. The reuse oracle flags raw elements without it. ESLint rule: `@dorsk/oracles/lint/no-raw-intrinsics`.

## Reference adapters

| Adapter | Source | Oracles |
|---|---|---|
| `claudeDesignReference` | `*.dc.html` | all |
| `renderedApp` / `staticSite` | live URL / static bundle | all |
| `figmaImageReference` | flat PNG | visual |
| `figmaApiReference` | Figma REST (`FIGMA_TOKEN`) | style, geometry, token, visual |

## Limitations

- Pixel-perfect is asymptotic: gate on a threshold and masks.
- Node-level oracles depend on `data-fid` correspondence.
- Absolute-positioned Figma frames map with lower confidence.
- Font differences dominate pixel scores.

## Development

```sh
npm ci
npm test
npm run build
```

## License

MIT, see [LICENSE](LICENSE).
