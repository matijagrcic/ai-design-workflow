# Figma and shadcn

## Move from creative direction to an implemented theme

1. Explore freely in Figma. Keep the agreed visual direction, representative screens and key states together for review.
2. Record the approved semantic tokens for light and dark modes. Include typography, density, component spacing, radii, border colors and focus treatment alongside the core palette.
3. Use shadcn Create to choose the closest preset for the component base, typography, visual style, icons and radius. Apply the team's exact values to the generated theme, including decisions the preset cannot express. Review representative controls and page layouts in the browser. [shadcn Create](https://ui.shadcn.com/create) · [shadcn theming](https://ui.shadcn.com/docs/theming)
4. Commit the theme and primitive changes in code. When a later change starts in either Figma or code, agree on the outcome in review, update the implemented theme and reflect the approved values in the Figma library if the team uses one.

### Example token mapping

| Design intent | Example Figma variable | CSS variable |
| --- | --- | --- |
| Page surface and text | `background`, `foreground` | `--background`, `--foreground` |
| Primary action and label | `primary`, `primary-foreground` | `--primary`, `--primary-foreground` |
| Secondary action | `secondary` | `--secondary` |
| Subtle surfaces and text | `muted`, `muted-foreground` | `--muted`, `--muted-foreground` |
| Border and keyboard focus | `border`, `ring` | `--border`, `--ring` |
| Destructive action | `destructive` | `--destructive` |
| Base corner radius | `radius` | `--radius` |

Record typography and spacing against the app's theme configuration as well. Use stable semantic names across light and dark modes, and review each foreground and background pairing in context.

## Choose how much to mirror in Figma

Start with Figma for exploration and design reviews, and a browser playground or Storybook for the implemented component library. A native Figma kit is useful when designers routinely need editable instances, component properties and auto layout while composing screens on the canvas. The shadcn CLI installs React source. An editable Figma library comes from a separate kit or a generator. [shadcn Figma resources](https://ui.shadcn.com/docs/figma)

| Option | What to evaluate |
| --- | --- |
| shadcncraft | Existing native library and a plugin that can import shadcn Create presets or CSS themes. Prototype with your own preset before committing to a kit. [Plugin](https://shadcncraft.com/figma/plugin) |
| Obra shadcn/ui | A Community Edition to try when evaluating native components. [Obra](https://shadcn.obra.studio/) |
| shadcndesign, shadcn/studio, shadcn/ui Pro | Other kits to compare for component coverage, variables, variants, licensing and the workflow for updating themes. [shadcndesign](https://www.shadcndesign.com/) · [shadcn/studio](https://shadcnstudio.com/) · [shadcn/ui Pro Figma kit](https://pro.shadcn.co/docs/figma-kit) |
| Generate a company library | Consider this when repeated maintenance of tokens, variants and icons justifies automation. Cloudflare's Kumo is a public example. [Kumo source](https://github.com/cloudflare/kumo) |

If you adopt a kit, duplicate it into the team workspace subject to its license, import your preset or CSS using the kit's supported workflow, then verify both themes and the variants you actually ship. Maintain custom variants and structural changes in both places. Compare the Figma instance with the rendered component before publishing a shared change.

### Map variants to real props

| Example Figma property | React API |
| --- | --- |
| `Variant = Outline` | `variant="outline"` |
| `Variant = Destructive` | `variant="destructive"` |
| `Size = Small` | `size="sm"` |
| `Disabled = True` | `disabled={true}` |

```tsx
<Button variant="outline" size="sm">
  Create project
</Button>
```

Group foundations, primitives, product components, blocks and templates in the shared Figma library as it grows. Keep feature explorations in product files. Use Figma Code Connect to map frequently used variants to their real component examples in Dev Mode when your team has plan access. Figma MCP can provide design context to a coding agent and shadcn MCP can help that agent discover available code components. [Code Connect](https://github.com/figma/code-connect) · [Figma on code and canvas](https://www.figma.com/blog/the-future-of-design-is-code-and-canvas/) · [shadcn MCP](https://ui.shadcn.com/docs/mcp)
