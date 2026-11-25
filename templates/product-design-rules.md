# Product design rules

Copy the rules below into the consuming repository's `AGENTS.md` and adjust them to match the product. Link the app's component directory, registry, reference screens and test commands in that file.

## Components

- Check the app and shared registry for an existing component before creating one.
- Use shadcn primitives from `components/ui` and compose shared product components from them.
- Explain any primitive or shared API changes in the PR and update the component examples.

## Visual design

- Use semantic theme tokens for colors, type, spacing and radius.
- Use 14 px as the default application text size and sentence case for headings.
- Follow the product's existing density. Use cards where they group related content or actions.

## Product patterns

- Use PageHeader for resource pages, ResourceTable for listings and AppShell for shared navigation and layout.
- Use the shared loading, empty and error states and the established confirmation pattern for destructive actions.
- Put reusable changes in the shared component source and document how consumers can adopt them.

## Validation

- Review the working screen at desktop and mobile widths in both themes.
- Verify keyboard navigation, focus visibility and important interactions.
- Run the relevant Playwright checks and review screenshot differences before updating baselines.
