# Implementation guide

**Documentation checked: 26 November 2026.** Use these examples in the design system or consuming product repository. This playbook itself has no application, registry server or test runner. Replace example presets, repository names, URLs and refs with real values.

Commands using `@latest` are for evaluating the current tools. Record the resolved versions, pin reviewed tools in the product repository and commit its lockfile before using the workflow in CI. Keep the repository's existing package manager.

## 1. Initialize or inspect the design system

For an existing application, start with inspection:

```bash
bunx shadcn@latest info --json
bunx shadcn@latest preset resolve --json
bunx shadcn@latest docs button
```

The preset describes supported configuration; it is not an archive of custom CSS, component code or product patterns. Read the actual theme and source files as well. Preserve the project's primitive base and API conventions. New shadcn projects default to Base UI, but existing projects may use another base. [Preset commands](https://ui.shadcn.com/docs/changelog/2026-04-preset-commands) · [Base UI default](https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default)

From a compatible React app that is new to shadcn, initialize using the code from shadcn Create. Add the primitives the pilot needs. [shadcn Create](https://ui.shadcn.com/create) · [CLI reference](https://ui.shadcn.com/docs/cli)

```bash
bunx shadcn@latest init --preset YOUR_PRESET
bunx shadcn@latest add button input table alert-dialog --dry-run
bunx shadcn@latest add button input table alert-dialog
```

`bunx shadcn@latest add --all` installs the full available component set when you want a component inventory. In an existing shadcn app, inspect its configuration and review theme and primitive changes in a branch. Capture the preset identifier, the resolved CLI version, `components.json`, the final theme CSS and the lockfile so later upgrades can be reviewed.

To apply only an approved preset's theme to an existing project:

```bash
bunx shadcn@latest apply --preset YOUR_PRESET --only theme
```

A full `apply` can reinstall components and change other configuration. Review partial theme changes too; preserve branding that the preset cannot express. This command does not import Figma. [Full preset application](https://ui.shadcn.com/docs/changelog/2026-04-shadcn-apply) · [Partial application](https://ui.shadcn.com/docs/changelog/2026-04-partial-preset-apply)

Keep the layers discoverable as the system grows.

| Layer | Typical location | Examples |
| --- | --- | --- |
| Theme | App theme stylesheet | Semantic colors, typography, spacing and radius |
| Primitives | `components/ui/` | Button, Input, Table, Alert Dialog |
| Shared product UI | `components/shared/`, `components/layouts/`, `components/blocks/` | PageHeader, ResourceTable, AppShell, empty state |
| Product screens | Feature and route directories | Project list and settings pages |

## 2. Publish and consume registry items

Choose distribution based on who owns updates. Registry installation copies source into a consumer; changing the registry does not automatically upgrade every app. Our recommendation is a registry for customizable patterns and templates, a versioned workspace/npm package for centrally maintained shared components, or a combination. Document the intended ownership. [shadcn source distribution](https://ui.shadcn.com/docs)

### Option A: a private GitHub repository

Current shadcn supports a GitHub repository with a root `registry.json` and its referenced source files as a registry. A separate HTTP service is optional. Authenticate through the GitHub CLI if needed, then validate and inspect an item before installation:

```bash
gh auth login
bunx shadcn@latest registry validate YOUR_ORG/design-system
bunx shadcn@latest view "YOUR_ORG/design-system/page-header#v1.0.0"
bunx shadcn@latest add "YOUR_ORG/design-system/page-header#v1.0.0" --dry-run
bunx shadcn@latest add "YOUR_ORG/design-system/page-header#v1.0.0"
```

The repository, item and tag above are placeholders. Prefer an immutable commit SHA for reproducibility. Pin dependency refs separately; they do not inherit their parent's ref. CI needs credentials that can read the private source repository; a consumer repository's built-in Actions token normally cannot read a different private repository. [GitHub registries, refs and authentication](https://ui.shadcn.com/docs/registry/github)

### Option B: an authenticated HTTP registry

Define items in `registry.json`, generate their JSON with `bunx shadcn@latest build`, and serve the output from an authenticated deployment. Cloudflare is one hosting option. Give items clear names, descriptions, compatibility information and upgrade notes. Protect both index and item routes, and check access with and without a token. Supply the registry index expected by discovery tools as well as individual items. [Registry setup](https://ui.shadcn.com/docs/registry/getting-started) · [Registry authentication](https://ui.shadcn.com/docs/registry/authentication) · [Registry MCP requirements](https://ui.shadcn.com/docs/registry/mcp)

Merge this registry entry into the consuming app's existing `components.json`. Supply `REGISTRY_TOKEN` to the shell, CI or MCP process through the team's secrets mechanism. [Registry namespaces](https://ui.shadcn.com/docs/registry/namespace)

```json
{
  "registries": {
    "@company": {
      "url": "https://ui.company.com/r/{name}.json",
      "headers": {
        "Authorization": "Bearer ${REGISTRY_TOKEN}"
      }
    }
  }
}
```

```bash
bunx shadcn@latest add @company/page-header @company/resource-table @company/app-shell --dry-run
bunx shadcn@latest add @company/page-header @company/resource-table @company/app-shell
```

### Update policy

Record the installed source revision, supported base/framework, token version and intentional local changes. Review upgrade diffs in each consumer; do not overwrite customizations without reconciling them. For HTTP distribution, define versioned release URLs or another documented revision scheme. A private source repository does not protect a separately deployed public endpoint.

## 3. Give Claude Code and Codex the same design context

Keep concise company rules in the consuming repository using the [product design rules template](../templates/product-design-rules.md). Link a good reference page, actual import paths, component stories, token source and runnable test commands. Add the upstream shadcn skill for CLI and component guidance. In a root-level `CLAUDE.md`, use `@AGENTS.md` to import the shared rules into Claude Code; avoid two independently maintained copies. [shadcn skills](https://ui.shadcn.com/docs/skills) · [Claude Code project memory](https://code.claude.com/docs/en/memory) · [Codex repository instructions](https://developers.openai.com/codex/guides/agents-md/)

```bash
bunx skills add shadcn/ui
```

For Codex registry discovery, use this in the Codex MCP configuration and start the agent in the consuming app's workspace. Confirm it can find the intended namespace before asking it to install an item. [shadcn MCP setup for Codex and Claude Code](https://ui.shadcn.com/docs/mcp)

```toml
[mcp_servers.shadcn]
command = "bunx"
args = ["shadcn@latest", "mcp"]
```

For Claude Code, the documented initializer is `bunx shadcn@latest mcp init --client claude`. Use the repository's tested CLI version for ongoing automation. Skills explain conventions, MCP supports discovery, and the actual repository supplies the implementation; each serves a different purpose. Confirm access to a private registry from the agent process, not only from a separate terminal.

### Connect Figma to your agent

Prefer Figma's official plugin where available; it supplies server configuration and skills. In the Codex app, use its Plugins interface. For Claude Code:

```bash
claude plugin install figma@claude-plugins-official
```

If configuring manually, choose the appropriate client command:

```bash
# Codex CLI
codex mcp add figma --url https://mcp.figma.com/mcp
codex mcp login figma

# Claude Code alternative to the plugin
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

Complete Figma authentication in the client; Claude Code exposes it under `/mcp`. Manual server configuration does not install the skills. Use Figma's current skill catalog for `figma-use`, `figma-generate-library` and Code Connect guidance. [Official setup](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/) · [Figma skills](https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP)

Before a task, verify the account, target file permissions and exposed tools. Use the remote server for native writing or browser capture; the desktop server does not expose those features. Installing a skill does not add a missing tool or plan entitlement. See the dated [access matrix](components-to-figma.md) instead of assuming that all Figma APIs share one plan requirement. Avoid duplicate manual/plugin configurations of the same server.

## 4. Review and validate in the browser

Test desktop and mobile layouts in light and dark modes. Seed deterministic fixtures, control time-dependent content and keep browsers, fonts and the operating system consistent between baseline generation and CI. Check focus order and visible focus, menu or dialog keyboard behavior, and important interactions. Make assertions about behavior before adding screenshot assertions for stable states. [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots) · [Playwright emulation](https://playwright.dev/docs/emulation)

For example, in a consuming app with a Playwright `baseURL` and a seeded project listing, test that filtering actually hides an unrelated row before taking a screenshot. Run the same test in the app's desktop and mobile viewport projects and in both themes.

```ts
import { expect, test } from "@playwright/test";

test("filters projects by name", async ({ page }) => {
  await page.goto("/projects");
  const billingProject = page.getByText("Billing", { exact: true });
  await expect(billingProject).toBeVisible();

  await page.getByRole("searchbox", { name: "Search projects" }).fill("Roadmap");

  await expect(page.getByText("Roadmap", { exact: true })).toBeVisible();
  await expect(billingProject).toBeHidden();
  await expect(page).toHaveScreenshot("projects-filtered.png", {
    animations: "disabled",
  });
});
```

Set up fixtures so both rows are initially present and adapt the locators to the app's accessible UI. Configure the product's actual theme switch for dark-mode coverage if it does not follow the system setting. Review expected, actual and diff images in CI. Regenerate baselines only after the new appearance is approved, and include the changed images in the PR. [Playwright in CI](https://playwright.dev/docs/ci)

Keep these checks distinct: designer review establishes fidelity to the approved Figma design; browser screenshot comparison detects later changes against an approved browser baseline; behavioral and accessibility checks establish whether the screen works. Figma exports and browser screenshots use different rendering engines, so pixel equality between them is not a reliable universal acceptance rule.

Add targeted accessibility scans with `@axe-core/playwright` where useful, alongside keyboard, focus and assistive-technology review. An automated scan cannot prove full accessibility. [Playwright accessibility testing](https://playwright.dev/docs/accessibility-testing)

Use the app's existing build, typecheck and test commands. Preserve useful CI reports, traces and screenshot diffs. Agents should explain a changed assertion or baseline rather than removing the check or regenerating every image to obtain a pass. Test a representative set of critical states instead of blindly multiplying every variant, viewport and theme.

## 5. Keep both directions reviewable

Use [Figma to components](figma-to-components.md) for implementation and [Components to Figma](components-to-figma.md) for the companion library. Record the source revision, Figma file/node IDs, token mapping, known differences and review outcome for each shared release. Preserve component identities and designer overrides when updating Figma. Keep experimental frames outside generated-library ownership.

Names such as `figma:sync`, `figma:validate` or `test:visual` are only usable after the product repository implements those scripts. This playbook does not provide them, and `shadcn build` generates registry JSON rather than Figma content.
