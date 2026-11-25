# Generate a Figma library from code

Cloudflare's Kumo design system produces an editable Figma UI kit from its React component library. The same component metadata powers the registry that engineers and agents can inspect. Designers can use the generated Figma components as library instances while exploring screens. [Kumo Figma guide](https://kumo-ui.com/figma/) · [Kumo component registry](https://kumo-ui.com/registry/)

## How Kumo does it

1. **Build a component registry from code.** Kumo generates JSON containing component props, defaults, variant options, usage examples and semantic token references from its component definitions.
2. **Sync variables to Figma.** A separate script reads semantic colors from Kumo's theme CSS and writes them to a Figma variable collection with light and dark modes. The plugin binds component colors to those variables.
3. **Run the Figma plugin.** Cloudflare writes a generator for each supported component. The Button generator, for example, creates an editable Figma component set from the registry data. The generators define how to translate web layouts and styles into native layers, auto layout and variants.
4. **Check for drift.** Kumo validates that registry components and their generators stay in sync. Its published workflow rebuilds generated Figma content on each run, so manual edits to those components are overwritten. [Plugin architecture and update workflow](https://kumo-ui.com/figma/#plugin-architecture) · [Plugin source](https://github.com/cloudflare/kumo/tree/main/packages/kumo-figma)

The reusable idea is the combination of shared tokens, structured component metadata and explicit Figma generators. Each generator still needs to describe how its component is drawn on the canvas.

## Apply the pattern to shadcn

Keep creative exploration and brand work in Figma. Turn agreed design decisions into the shadcn theme and React components, then generate a corresponding Figma library for designers to use in the next round of screen design.

| Input | How we would use it |
| --- | --- |
| Versioned shadcn theme | Export semantic variables and theme modes from the implemented theme. |
| Private shadcn registry | Keep distributing React source through the existing registry. Add a small design manifest alongside the source, or use the registry item's `meta` field for generator inputs. |
| Component metadata | Record a stable component key, approved variants and defaults, editable properties, supported states and token references. Check these against the actual React component API. |
| Figma plugin | Create or update native component sets, bind variables, and keep stable main-component and variant identities across updates. |

[shadcn registry item metadata](https://ui.shadcn.com/docs/registry/registry-item-json#meta) · [Figma component set API](https://developers.figma.com/docs/plugins/api/ComponentSetNode/)

Try **Button, Input and Badge** in a sandbox Figma file. For Button, map Figma's `Variant = Outline` and `Size = Small` to the React props `variant="outline"` and `size="sm"`. Give designers an editable label, then compare each supported variant with a browser story in both themes. Keep interaction and accessibility checks in the browser.

Before publishing to a shared library, place instances in a second file and rerun generation after a token and variant update. Confirm the instances stay linked and preserve their label overrides. Handle removed or renamed variants as explicit migrations. Keep manually maintained explorations in product design files.

Code Connect can then link the generated Figma components to their actual React usage in Dev Mode. Add those mappings once the library identities are stable. [Figma Code Connect](https://github.com/figma/code-connect)
