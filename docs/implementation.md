# Implementation guide

Use these examples in the design system or consuming product repository. Replace the preset and company namespace with the team's values.

## 1. Initialize and version the theme

From a compatible React app that is new to shadcn, initialize using the code from shadcn Create. Add the primitives the pilot needs. [shadcn Create](https://ui.shadcn.com/create) · [CLI reference](https://ui.shadcn.com/docs/cli)

```bash
bunx shadcn@latest init --preset YOUR_PRESET
bunx shadcn@latest add button input table alert-dialog
```

`bunx shadcn@latest add --all` installs the full available component set when you want a component inventory. In an existing shadcn app, inspect its configuration and review theme and primitive changes in a branch. Capture the preset identifier, the resolved CLI version, `components.json`, the final theme CSS and the lockfile so later upgrades can be reviewed.

Keep the layers discoverable as the system grows.

| Layer | Typical location | Examples |
| --- | --- | --- |
| Theme | App theme stylesheet | Semantic colors, typography, spacing and radius |
| Primitives | `components/ui/` | Button, Input, Table, Alert Dialog |
| Shared product UI | `components/shared/`, `components/layouts/`, `components/blocks/` | PageHeader, ResourceTable, AppShell, empty state |
| Product screens | Feature and route directories | Project list and settings pages |

## 2. Publish and consume registry items

In the design system source repo, define the themed components and their dependencies in `registry.json`. Build the registry JSON with `bunx shadcn@latest build` and serve it from an authenticated Cloudflare deployment. Give items clear names and descriptions, and document variants, expected states and upgrade notes alongside the source. Protect the index and item routes, then check access with and without a token. [Registry setup](https://ui.shadcn.com/docs/registry/getting-started) · [Registry authentication](https://ui.shadcn.com/docs/registry/authentication)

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
bunx shadcn@latest add @company/page-header @company/resource-table @company/app-shell
```

The CLI copies source into each app. When a shared item changes, update the registry, review the resulting diff in each consumer and preserve intentional local changes. A private GitHub repository and an authenticated component registry control separate access paths.

## 3. Give Claude Code and Codex the same design context

Keep company rules in the consuming repository using the [product design rules template](../templates/product-design-rules.md). Attach a good reference page and component stories so agents and teammates can check actual usage. Add the upstream shadcn skill for knowledge of the CLI, primitives and project configuration. In a root-level `CLAUDE.md`, use `@AGENTS.md` to import the same rules into Claude Code. [shadcn skills](https://ui.shadcn.com/docs/skills) · [Claude Code project memory](https://code.claude.com/docs/en/memory)

```bash
bunx skills add shadcn/ui
```

For Codex registry discovery, use this in the Codex MCP configuration and start the agent in the consuming app's workspace. Confirm it can find the intended namespace before asking it to install an item. [shadcn MCP setup for Codex and Claude Code](https://ui.shadcn.com/docs/mcp)

```toml
[mcp_servers.shadcn]
command = "bunx"
args = ["shadcn@latest", "mcp"]
```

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
