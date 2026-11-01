# Third-Party Notice: infinite-canvas

The Art001 canvas app in `apps/canvas` is a fork of the `web/` application from:

- Source: https://github.com/basketikun/infinite-canvas
- Upstream commit: `9cd3deacbcc598361807afc16c059a80dd18b6f9`
- License: MIT

Copyright (c) 2026 basketikun

The upstream MIT license text is preserved verbatim in
[`apps/canvas/LICENSE`](./apps/canvas/LICENSE).

## Art001 modifications

Art001 modified the package/workspace configuration and added its canvas
integration layer:

- The package was renamed to `@art001/canvas`, integrated into the Art001 pnpm
  workspace, and given Vitest tests; nested lockfiles were removed and
  `VERSION`/`CHANGELOG.md` were copied into the package.
- **Tool integration layer**: `apps/canvas/src/tool/` (bridge, operations,
  history, generation, bundle, active-project, manifest, mode, Carbon theme)
  is original Art001 code.
- **Carbon theme**: `apps/canvas/src/tool/carbon-theme.ts` and
  `apps/canvas/src/tool/theme.css` map the canvas palette and shadcn/antd
  surfaces to the Art001 theme.
- **Two small edits to vendored files**: `canvas-node.tsx` uses the theme
  selection color and exposes `data-selected` for the registration marks. The
  tool busy overlay no longer uses `backdrop-filter`.
- One upstream compatibility edit remains in
  `apps/canvas/src/components/layout/model-script-editor.tsx` (the antd 6
  `styles.content` key was changed to `styles.container`).

The upstream application's business logic is otherwise unchanged.

## Licensing

The upstream infinite-canvas code is licensed under MIT. Art001's
modifications to upstream files remain available under the upstream MIT
license to the extent they are derivative works. Art001's independently added
integration and theme files are proprietary, as is the rest of Art001; see
[LICENSE](./LICENSE). The release packages include this code only as part of
the combined Art001 product.

## MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
