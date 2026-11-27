# Figma to components

**Documentation checked: 26 November 2026.** Use this guide to turn approved Figma decisions into the existing shadcn-based product. For the reverse direction, see [Components to Figma](components-to-figma.md).

The deliverable is a reviewed implementation that uses our real components, tokens and behavior. Figma provides design intent and structure; the agent still has to understand the application. The Figma MCP server provides design context, and Code Connect can supply references to existing implementations. Neither replaces application architecture or product decisions. [Figma tools](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/) · [Code Connect integration](https://developers.figma.com/docs/figma-mcp-server/code-connect-integration/)

## 1. Prepare a small, complete design brief

Start with one component or one representative screen. Give the agent:

- The exact Figma frame or component URL, including its node ID, and the approved revision or review date.
- The target repository, route, component directory and reference implementation.
- The intended theme, viewport sizes, content and important states.
- Interaction decisions: navigation, validation, loading, empty results, errors, permissions and destructive actions.
- The design-system version and any intentional departures from it.

For implementation-ready frames, use descriptive layer names, auto layout where appropriate, native instances and semantic variables. Keep exploratory frames separate from approved references. Designers can continue exploring and changing direction; record an agreed change before turning it into a shared API or token update.

A desktop image does not specify mobile behavior, keyboard operation, data rules or all states. List missing decisions. Make small reversible layout choices using established product patterns, and bring consequential UX conflicts to the designer with a concrete proposed resolution.

## 2. Inspect the repository before generating UI

Follow the [agent setup](implementation.md#3-give-claude-code-and-codex-the-same-design-context). Read the repository instructions, `components.json`, theme, installed component source, stories and nearby routes. Use the [shadcn inventory commands](implementation.md#1-initialize-or-inspect-the-design-system) to identify the actual component base and APIs. Preserve the existing Base UI, Radix or React Aria choice.

Build a short mapping before implementation:

| Design element | Existing implementation | Decision |
| --- | --- | --- |
| Button: Outline / Small | `Button` with `variant="outline"`, `size="sm"` | Reuse the actual supported props |
| Searchable resource listing | Existing `ResourceTable` and filter pattern | Reuse layout and behavior; supply feature data |
| Approved new status treatment | Existing `Badge` plus a proposed semantic status token | Review a shared addition if needed |
| New product interaction | No suitable existing composition | Specify and implement the missing behavior |

These names are examples, not mandatory components. Prefer the repository's established equivalents. A different Figma label does not justify duplicating a component. Conversely, do not silently replace a deliberate new design with the closest existing control.

## 3. Read design context and preserve component identity

Connect through the [Figma setup](implementation.md#connect-figma-to-your-agent). Verify the signed-in account, file access and tools actually exposed by the client.

Ask the agent to retrieve design context, a screenshot and the variables/styles used by the selected frame. Use lightweight metadata to locate relevant children when a frame is large, then read those sections. Use available Code Connect mappings to find the correct source and imports. A screenshot alone cannot supply those relationships. [Read tools](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)

Treat returned sample code as implementation context. Adapt it to the product's routing, state management, semantic HTML, styling and component composition. Preserve useful layout relationships rather than translating every Figma coordinate into absolute positioning.

If Code Connect is unavailable, keep a small reviewed mapping document with the Figma file/node, code export/import path, supported prop mappings and source revision. That is enough to start; it does not create a live synchronization service.

## 4. Translate tokens deliberately

For a new visual direction, agree on the mapping from Figma variables and styles to semantic application tokens. Figma now supports DTCG JSON import/export through its variable-mode UI. Use that export or the relevant MCP variable context as input, then reconcile it against the repository's canonical values. [Figma variable modes and token exchange](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables/)

| Check | Implementation decision |
| --- | --- |
| Names and aliases | Map `color/action/primary` to the agreed semantic token; preserve its relationship to foreground and surface tokens. |
| Light/dark modes | Resolve every required value in each supported mode; do not infer dark colors by inversion. |
| Dimensions | Record the intended px/rem conversion and root-size assumption. |
| Color conversion | Convert color spaces explicitly and inspect the resulting contrast and appearance. |
| Typography and effects | Implement font family, weights, line height, tracking and shadows; a color export cannot represent the full design. |
| Responsive rules | Specify wrapping, overflow, density and breakpoints separately from static token values. |

Use shadcn Create to select a compatible starting preset when useful. Apply exact approved values in the project's theme and component styles. **There is no documented shadcn command that imports an arbitrary Figma file into a complete theme and component system.** In an established branded application, retain the existing configuration and change the reviewed values. [shadcn theming](https://ui.shadcn.com/docs/theming) · [CLI](https://ui.shadcn.com/docs/cli)

For this workflow, the committed theme is authoritative for the shipped implementation. If the team instead adopts a versioned DTCG token repository, generate the CSS from that source. Choose one canonical value source and reconcile changes through review; do not maintain two independently authoritative copies.

## 5. Add Code Connect when repeated implementation justifies it

Code Connect associates published Figma components with their real code usage in Dev Mode and agent context. [Code Connect overview](https://developers.figma.com/docs/code-connect/)

### Code Connect on Professional

With a Full or Dev seat, create connections in Figma's Code Connect UI or publish them with the Code Connect CLI. Professional allows one active library and one active framework. The first publication sets both. On 27 October 2026, Figma Support answered a report of the same error from `send_code_connect_mappings`. Support confirmed that MCP can read active connections on Professional and that direct MCP creation is unavailable on that plan. [Figma Help Center](https://help.figma.com/hc/en-us/articles/23920389749655-Code-Connect) · [Figma Support confirmation](https://forum.figma.com/ask-the-community-7/code-connect-on-the-professional-plan-docs-say-it-s-supported-but-there-s-no-code-connect-token-scope-and-mappings-are-rejected-59258) · [MCP integration](https://developers.figma.com/docs/figma-mcp-server/code-connect-integration/)

Figma's GitHub skill still lists Organization or Enterprise as a prerequisite for all Code Connect use. The `add_code_connect_map` tool reference omits the plan restriction, and the CLI's GitHub release notes document publishing on Professional. Use the Help Center and Support clarification for plan access. [Figma GitHub skill](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-code-connect/SKILL.md#prerequisites) · [MCP tool reference](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/#add_code_connect_map) · [CLI v2.0.2 release notes](https://github.com/figma/code-connect/releases/tag/v2.0.2)

On 26 November 2026, we tried `add_code_connect_map` on a published Button component with a Professional Full seat. `get_code_connect_suggestions` worked, and the write returned the following text even though the tool result showed `isError: false`.

> Code connections can only be made in libraries that are in Organization or Enterprise plans.

We then saved Button, Input, Badge and Table mappings in the Code Connect UI. MCP read back all four source paths and returned a Code Connect snippet for a Button instance in a separate file. After either publishing route, use `get_code_connect_map` on a linked instance in a separate design file to confirm the expected source path. [MCP read tool](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/#get_code_connect_map)

### Publish versioned mappings with the CLI

Use **`.figma.ts` or `.figma.js` template files** for new CLI mappings. Figma stopped actively maintaining its legacy framework-specific parsers in August 2026. Migrate existing mappings incrementally. [Template migration](https://developers.figma.com/docs/code-connect/templates-migration-guide/)

In the product or design system repository, install the CLI with the project's package manager and commit the resolved version and lockfile. Keep an existing pinned version unless intentionally upgrading. For pnpm:

```bash
pnpm add --save-dev --save-exact @figma/code-connect
```

For Bun, use `bun add --dev --exact @figma/code-connect` and replace `pnpm exec figma` in the examples with `bun run figma`. Configure the template include paths, label and language in `figma.config.json`. In Figma account settings, open **Security → Personal access tokens → Generate new token**. Select `file_code_connect:write` under **Development** and `file_content:read` under **Files**. Supply the token through `FIGMA_ACCESS_TOKEN` using the team's secrets mechanism. This token authenticates the CLI separately from MCP OAuth. [Figma token setup](https://help.figma.com/hc/en-us/articles/8085703771159-Manage-personal-access-tokens) · [CLI quickstart](https://developers.figma.com/docs/code-connect/quickstart-guide/)

After the native component has been manually published to a Figma library, substitute its real URL:

```bash
pnpm exec figma connect create "FIGMA_COMPONENT_URL" --outDir src/figma
```

Complete the generated template's imports, example and property mappings against the real API. A Figma `Size = Small` might map to `size="sm"`, but only if that prop exists. Keep hover/focus illustration variants distinct from application props; an example state does not automatically belong in the React API.

```bash
pnpm exec figma connect preview
pnpm exec figma connect publish --dry-run
```

After reviewing the rendered usage and mapping diff, publish the mappings with `pnpm exec figma connect publish`. Publishing mappings is separate from publishing the Figma component library. Use `pnpm exec figma connect migrate` for existing parser-based mappings. Inspect the result and retain the originals until replacement mappings are verified. [CLI reference](https://developers.figma.com/docs/code-connect/cli-reference/) · [Manual library publication requirement](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/)

**CLI verification, 26 November 2026.** On Professional with a Full seat, Code Connect CLI 2.1.0 validated and published one React template for a previously unmapped Checkbox. We targeted only that template with `bun run figma connect publish --file src/figma/Checkbox.figma.ts`, first with `--dry-run` and then without it. We placed a linked Checkbox with `Value=Checked` and `State=Disabled` in a separate design file. Before publication, `get_code_connect_map` returned an empty map. After publication, it returned `hasTemplate: true`, the source `src/components/ui/checkbox.tsx`, the named import and the JSX below. The existing Button connection was still readable.

```tsx
import { Checkbox } from '#/components/ui/checkbox.tsx'

<Checkbox aria-label="Select agreement" defaultChecked disabled />
```

## 6. Implement, review and validate the working screen

Compose existing primitives and patterns, then add feature-specific data and behavior. Extend shared components when the need is reusable; keep one-off business rules in the feature. Review new component APIs and registry changes before distributing them to other applications.

Use three distinct checks:

| Check | What it establishes |
| --- | --- |
| Designer review of Figma and the live browser | The implementation expresses the approved visual and UX intent. Match viewport, theme, content and state. |
| Behavioral and accessibility checks | The controls work with real data, keyboard interaction, focus and accessible names. |
| Browser screenshot regression | Later changes preserve a previously reviewed rendered state, within the chosen tolerance. |

Do not use a Figma export as a pixel-exact Playwright baseline. The rendering engines differ. Establish fidelity with review, then create browser baselines in the same environment used by CI. Automated accessibility scans supplement keyboard and assistive-technology review. [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots) · [Accessibility testing](https://playwright.dev/docs/accessibility-testing)

## Copyable agent brief

```text
Implement the reviewed design at [FIGMA_FRAME_URL] in [REPO / ROUTE].
The approved design revision is [DATE / VERSION].

Read repository instructions, components.json, theme CSS, existing components,
stories and the reference route [PATH] before editing.
Read the selected Figma frame, screenshot, variable context and available
Code Connect mappings. Map the design to existing imports and supported props.

Reuse our actual component base and semantic tokens. Propose any missing
shared component or token as an explicit change. Preserve the intended design;
identify consequential interaction or responsive gaps instead of hiding them.

Implement [STATES / INTERACTIONS] and [VIEWPORTS / THEMES].
Show a working preview, report deliberate differences and validate behavior,
keyboard/focus access and relevant visual regressions. Do not accept new
snapshot baselines just to make failing tests pass.

Deliver the implementation diff, component/token mapping, preview, check results
and any corresponding library/Code Connect updates needed.
```

## Definition of done

- The reference frame/revision and implemented code revision are recorded.
- Existing imports, semantic tokens and correct primitive APIs are reused.
- Approved responsive behavior and important states work in the browser.
- Design reviews the live implementation; intentional differences are documented.
- Relevant behavior, accessibility and visual checks pass; baseline changes are reviewed.
- Shared changes have upgrade notes and any required Figma/mapping update.

Use the [pilot](pilot.md) to exercise this with one resource page before expanding it across applications.
