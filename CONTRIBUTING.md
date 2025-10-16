# Contributing to Context100

Thank you for helping expand Context100, the "App Store" for trustworthy AI context sources.

## How to propose a new context

1. **Review the standards** — make sure your source satisfies every requirement in [STANDARDS.md](./STANDARDS.md).
2. **Open an issue** — choose the *New context proposal* template in [`.github/ISSUE_TEMPLATE`](./.github/ISSUE_TEMPLATE/).
3. **Draft the profiles** — add matching entries under both `contexts/en/<category>/` and `contexts/zh/<category>/`. Keep filenames aligned, provide badges, integration details, usage examples, and licensing notes in each language.
4. **Submit a pull request** — link back to the issue, explain validation steps, and attach screenshots or logs if you exercised an API or MCP package.

## Updating an existing context

- Verify that the source is still accessible and authoritative.
- Update the `Updated` badge date, refresh integration snippets, and adjust the usage example if the schema changed.
- Apply the same changes to both the English and Chinese files, noting major updates prominently in the "Notes/注意事项" section.

## Reporting problems

Use the *Bug report* template to flag broken links, deprecated APIs, or inaccurate descriptions. Please provide reproduction steps and any HTTP logs or MCP client traces.

## Code of conduct

We expect all contributors to follow inclusive, professional communication. Reports of harassment or unacceptable behavior can be sent to the maintainers at `maintainers@context100.org`.
