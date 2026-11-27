# Components to Figma

**Last verified: 26 November 2026.** This guide starts with an existing branded shadcn/ui codebase and produces the Figma assets designers need. For the reverse direction, see [Figma to components](figma-to-components.md).

Use the implemented theme, component source and browser examples as the reference for this transfer. Figma remains a place to explore changes; reconcile approved changes through the shared design system. There is no documented `shadcn export figma` command or automatic, lossless synchronization of arbitrary React components. [shadcn CLI](https://ui.shadcn.com/docs/cli)

## Choose the output

| Need | Approach | What designers receive |
| --- | --- | --- |
| Bring branding and theme values into Figma | Import supported design tokens, or create variables through the Figma Plugin API via MCP | Variables and modes; typography and effects may need separate styles |
| Review an implemented screen or flow | Remote MCP code-to-canvas capture | Editable design layers representing the rendered UI |
| Assemble new screens with reusable primitives | Remote MCP native canvas writing with the library-generation skill, or a maintained custom generator | Native components, variants, editable properties, instances and variable bindings |

Screen capture does not automatically create reusable library instances. Figma can bind matching variables from a library already available in the destination, but that does not reconstruct React component identity. A runnable Figma Make project or code layer is another output, separate from editable design layers and native component sets. [Code to canvas](https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/) · [Figma code workflows](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-code-workflows/SKILL.md)

## 1. Inspect what the application actually ships

Before exporting anything, record:

- The source commit, package-manager lockfile, `components.json`, component base and installed shadcn configuration.
- Actual CSS variables in each theme, Tailwind mappings, custom utility classes and component-local overrides.
- Component implementations and approved props, including custom variants absent from the original preset.
- Font family, available weights, line heights, letter spacing, icons and other required assets.
- Browser stories or a component gallery showing supported sizes, states and representative content.
- The target Figma file, its existing variables/components and the subset designers need.

A preset describes configuration; it is not an archive of later source edits. Inspect actual CSS and rendered controls as well as preset metadata. The same inventory also reveals hooks and behavioral utilities that do not need a visual Figma component. [shadcn CLI and project information](https://ui.shadcn.com/docs/cli) · [shadcn theming](https://ui.shadcn.com/docs/theming)

Start with **Button, Input and Badge**. Agree on their variants and states, then expand only after the pilot can be updated without breaking instances. Record unresolved design/code differences before generating assets.

## 2. Transfer the tokens

### Native JSON import

Figma now supports importing and exporting variable modes as JSON using its supported subset of the Design Tokens Community Group format. In Variables, import files into a new collection, or use **Import mode** to update an existing mode. Export modes from the same interface when inspecting or comparing the current Figma values. [Figma variable modes and token import/export](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables/)

Prepare the conversion deliberately:

| Source value | Figma import requirement / decision |
| --- | --- |
| shadcn OKLCH color | Convert to supported sRGB or HSL; review out-of-gamut colors and keep original values in the source manifest |
| `rem` spacing or radius | Convert to `px` using the application's agreed root size |
| Font fallback stack | Import the intended available font; the supported `fontFamily` value is one name |
| Millisecond duration | Convert to seconds if importing a duration token |
| Semantic alias | Preserve its reference; resolve cross-collection references using the supported Figma metadata |
| Composite typography or shadow | Create the corresponding text/effect style; do not assume importing variables creates it |

For several mode files, ensure names and types agree across files: Figma creates variables only for compatible tokens present in every imported file. Check normalized names for collisions. Importing into an existing mode updates matching names and types. [Supported import types and matching rules](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables/)

Keep a small conversion manifest recording source token, Figma name, mode, type, alias, transformed value and transformation rule. Preserve semantic meaning: two tokens with the same current color can still have different roles. Decide which source wins before subsequent imports.

### MCP or a custom generator

For repeatable native generation, use compatible existing variables/styles and create only missing foundations. Bind semantic tokens to the component properties they control. Set variable scopes and web code syntax to the actual CSS usage, such as `var(--primary)`. Keep light/dark modes separate from component interaction states. [Official library-generation skill](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-library/SKILL.md)

Token conversion scripts are team-maintained tooling. Names such as `tokens:figma` or `figma:sync` are **proposed custom scripts**, not built-in shadcn commands.

## 3. Connect and check access

Follow [Connect Figma to your agent](implementation.md#connect-figma-to-your-agent). Prefer the remote server, `https://mcp.figma.com/mcp`, for this workflow. The desktop server does not provide native canvas writing or code-to-canvas capture. [Remote setup](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/) · [Desktop limitations](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/)

| Capability | Current plan/access requirement |
| --- | --- |
| Code-to-canvas capture | Starter, Professional, Education, Organization or Enterprise; supported remote MCP client; edit access for an existing destination |
| Native MCP canvas writing | Professional, Education, Organization or Enterprise; edit access; Full seat to write outside drafts |
| Code Connect on Professional | Full or Dev seat. Create connections in the Code Connect UI or CLI. MCP reads connections for one active library and framework. [Plan details and verification results](figma-to-components.md#code-connect-on-professional) |
| Create Code Connect mappings directly through MCP | Unavailable on Professional. Figma's mapping tool requests an Organization or Enterprise library. Native MCP canvas writing has its own access rules. |
| Direct Variables REST API | Enterprise entitlement plus the applicable membership, seat, file and token permissions |

[Capture access](https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/) · [Writing access](https://developers.figma.com/docs/figma-mcp-server/) · [Code Connect access](https://developers.figma.com/docs/code-connect/) · [Variables REST API](https://developers.figma.com/docs/rest-api/variables/)

Have the agent confirm its authenticated account, destination access and exposed tools. Native generation needs `use_figma`; capture needs `generate_figma_design`. Check for the installed `figma-use` and `figma-generate-library` skills, or install the supported Figma plugin/skills for that client. A skill supplies instructions; it does not grant permissions or add a missing server capability. [Figma skills](https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP)

## 4. Generate a small native library

Use the target file's conventions and existing assets. Build foundations first, then the three pilot components with their agreed variants and properties. Use text properties for editable labels and instance swaps for icons where appropriate. Show the pilot as component instances so reviewers can exercise the properties designers will actually use.

Map properties against the current source API. For example, a Figma `Variant = Outline` may map to `variant="outline"`, while `Size = Small` maps to `size="sm"`. Record hover/focus presentation as design states without pretending every state is a public React prop. Auto layout and resizing should express intended behavior, but browser validation remains necessary for actual layout, focus and interaction behavior.

Native writing is beta and can require cleanup. Required fonts must be available through the Figma account; local-only fonts are unavailable to the remote operation. Report missing assets or unsupported behavior instead of silently substituting. [Write-to-canvas capabilities and limitations](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/)

### Agent prompt

```text
Create a native Figma pilot from this repository.
Target file: <Figma Design URL>
Reference commit: <commit SHA>
Scope: shared foundations required by Button, Input and Badge, followed by
only their agreed variants, states and editable properties.

Inspect actual CSS, component source, fonts, assets and browser stories.
Inspect the target file and reuse compatible variables, styles and components.
Use figma-use and figma-generate-library if available; report missing tools
or access instead of claiming the export succeeded.

Before changes, show the scoped inventory and resolve code/Figma differences.
Preserve semantic aliases and record color/unit conversions. Bind variables
and text/effect styles. Use real component instances in a compact review frame.

Track source commit, stable component keys and created/updated Figma IDs.
Update existing assets in place when possible. Do not delete and recreate
published main components or silently remove supported variants.

Validate structure, properties, bindings and appearance against browser stories.
Use same-file instances before publication. Prepare a limited pilot release
for manual library publication. After publication, create consumer-file
instances, apply a small source-token change, update and republish the pilot,
then accept its update in the consumer and check links and overrides.
Report evidence, remaining gaps and any necessary migration. Keep manual
library publication separate from publishing Code Connect mappings.
```

## 5. Validate, publish and maintain

Review structure and appearance in the source file first. Manually publish a limited pilot library, then insert its components into a separate consumer file. Change one source token, reconcile the Figma library, republish it and accept the update in the consumer. Verify that the intended value actually changed as well as checking links and overrides. If libraries depend on one another, publish and accept their updates in dependency order. [Library and mode update behavior](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables/)

The pilot is ready for wider adoption when:

- All agreed variants, labels, icon slots and supported states exist and use the intended tokens/styles.
- Light/dark examples and resizing have been visually reviewed with the correct fonts and assets.
- Browser interactions, keyboard behavior and accessibility are verified in code.
- A controlled update preserves main-component identity, nested instances and intended overrides.
- The team can trace the Figma result to the source commit and explain any remaining differences.

Compare Figma and browser images to review design fidelity. Keep Playwright regression baselines browser-to-browser under a controlled environment; a Figma export is not an interchangeable pixel baseline. [Playwright screenshot comparisons](https://playwright.dev/docs/test-snapshots)

Publish the reviewed shared release manually after the pilot checks. Code Connect mappings can refer to published components; mapping publication is a separate operation and does not synchronize their visual structure. Follow [Figma to components](figma-to-components.md) for implementation mappings. [Publishing prerequisite](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/) · [Code Connect](https://developers.figma.com/docs/code-connect/)

On later runs, diff the source inventory, update affected tokens/components and verify their dependents. Keep component IDs and alias relationships stable where possible. Renamed or removed variants require an explicit migration. Keep exploratory product screens outside generator-owned assets. If repeatability justifies a dedicated generator, use [the custom-generator guide](code-to-figma.md) as the next step.

Check the linked access and [rate-limit documentation](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/) when adopting the workflow. Canvas writing is currently free during beta, with future usage-based pricing announced; avoid treating that as a permanent cost guarantee.
