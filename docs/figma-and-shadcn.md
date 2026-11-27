# Figma and shadcn

**Documentation checked: 26 November 2026.** Figma remains useful for exploration, branding, comparing concepts, screen design and review throughout development. Designers also review and refine the working product with engineering.

For an operational walkthrough, choose [Components to Figma](components-to-figma.md) or [Figma to components](figma-to-components.md).

## Move from creative direction to an implemented theme

1. Explore freely in Figma. Keep the agreed visual direction, representative screens and key states together for review.
2. Record the approved semantic tokens for light and dark modes. Include typography, density, component spacing, radii, border colors and focus treatment alongside the core palette.
3. Use shadcn Create to choose the closest preset for the component base, typography, visual style, icons and radius. Apply the team's exact values to the generated theme, including decisions the preset cannot express. Review representative controls and page layouts in the browser. [shadcn Create](https://ui.shadcn.com/create) · [shadcn theming](https://ui.shadcn.com/docs/theming)
4. Commit the theme and primitive changes in code. When a later change starts in either Figma or code, agree on the outcome in review, update the implemented theme and reflect the approved values in the Figma library if the team uses one.

Create is a preset editor, not an importer that can infer a complete design system from a Figma file. Preserve an existing branded theme unless a reviewed change is intended. Choose one canonical token source: the committed theme in our default workflow, or a versioned token repository that generates the theme. Figma variables and code must not evolve as unrelated authoritative copies.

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

## Share a published library with designers

1. **Invite designers to the library.** In the published library file, open **Share**, enter the designers’ email addresses, choose **Can view** and click **Invite**. Reserve **Can edit** on the library for maintainers. Give designers **Can edit** on the separate product design file where they build screens. [Figma library permissions](https://help.figma.com/hc/en-us/articles/1500008731201-Add-or-remove-a-library-from-a-design-file)
2. **Build screens with linked components.** In the product file, open **Assets → Libraries**, find your team’s library by name and select **Add to file**. Everyone editing that file can now drag components from **Assets** onto their screens. For example, drag in a Button and change its label to “Create project” through its text property. Keeping it as an instance preserves its link to the library. [Add a library to a design file](https://help.figma.com/hc/en-us/articles/1500008731201-Add-or-remove-a-library-from-a-design-file)
3. **Publish changes and review them in each product file.** When a maintainer updates the main Button, they publish the change from the library file with a short description. Figma flags the update in each file using that Button. An editor opens **Review library updates → Updates**, checks the change on a screen and clicks **Update** beside Button to apply it to linked instances across that file. [Review and accept library updates](https://help.figma.com/hc/en-us/articles/360039234193-Review-and-accept-library-updates)

## Share a screen for review

- **For a presentation, share the prototype.** Select the screen’s top-level frame, click **Present** and confirm the preview opens on the intended screen. Click **Share prototype**, choose the audience and invite reviewers by email. On paid Figma plans, a prototype-only invitation grants access to the prototype. On Starter, viewers can also open the source file. [Share files and prototypes](https://help.figma.com/hc/en-us/articles/360040531773-Share-files-and-prototypes)
- **For teammates who already have file access, share a frame link.** Right-click the screen’s frame and choose **Copy/Paste as → Copy link**. The link opens the design file at that frame. The file’s sharing permissions determine which other screens each recipient can browse. [Copy a link to a frame](https://help.figma.com/hc/en-us/articles/360045942953-Add-links-to-text)

## Choose how much to mirror in Figma

Start with Figma for exploration and design reviews, and a browser playground or Storybook for the implemented component library. A native Figma kit is useful when designers routinely need editable instances, component properties and auto layout while composing screens on the canvas. The shadcn CLI installs React source. An editable Figma library comes from a separate kit or a generator. [shadcn Figma resources](https://ui.shadcn.com/docs/figma)

| Option | What to evaluate |
| --- | --- |
| Existing community or commercial kit | Check its license, actual component base, API/variant coverage and update process. Paid kits purchase a maintained Figma representation; they are optional. Start with [shadcn's listed resources](https://ui.shadcn.com/docs/figma). |
| Generate a native pilot with an agent | Use the actual implemented components and theme, inspect the resulting Figma structure and preserve IDs through updates. [Components to Figma](components-to-figma.md) |
| Maintain a custom generator | Consider this when repeated synchronization justifies owning the generators and migrations. [Kumo architecture](code-to-figma.md) |
| Use Figma for exploration and browser previews for detailed iteration | Start here when a maintained native library would cost more than it saves. Capture screens for review when needed. |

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

Code Connect maps usage; it does not keep component visuals synchronized. Screen capture produces editable layers; it does not automatically reconstruct reusable instances. Use the [current access and output guide](components-to-figma.md) to choose the operation that matches the design team's needs.
