# Documentation links

Fetch these on demand via the **Kentico Docs MCP**. Each link has a **When to read** hint – fetch only the pages the current review needs. The action-specific links are in `action-catalog.md`.

## Linking to a section

The guide links each step to the section that explains it. Section anchors are the heading IDs of the page (for example `#re-sign-macros`).

- **Advisories:** link the vulnerability's own heading (for example `security-advisory-2026-11-26#unauthenticated-data-exposure`). Don't use the numbered `#how-to-fix-1` anchors: they depend on the order of vulnerabilities on the page.
- **Changelog:** link a refresh by its dated anchor (for example `changelog#refresh-november-26-2026`), or an entry's own anchor when it has one. Don't use numbered anchors such as `#fixed-issues-security-1` or `#hotfix-3`: they shift each time a release is added. For a hotfix, link the changelog page and name the version.
- **New sections:** when a step isn't in `action-catalog.md`, find the section with the Kentico Docs MCP and take the anchor from the heading text: lowercase, spaces replaced with `-`, punctuation other than `-` and `.` removed. If you can't confirm the anchor, link the page.

## Pages

- **Changelog**: <https://docs.kentico.com/changelog>
  - When to read: always – release notes for every version in the update path, including the *Fixed issues – security* links to each advisory.
- **Security advisories**: <https://docs.kentico.com/changelog/security-advisories>
  - When to read: always – the advisory pages hold the CVSS score, affected versions, category, and *How to fix* steps. Advisory URLs follow the pattern `https://docs.kentico.com/changelog/security-advisories/security-advisory-YYYY-MM-DD`. If the Docs MCP returns an empty page for a new advisory, search for it with the Docs MCP or fetch the URL directly.
- **Check the database status**: <https://docs.kentico.com/documentation/developers-and-admins/installation/check-the-database-status>
  - When to read: interpreting the `--kxp-db-status` output.
- **Security guidelines**: <https://docs.kentico.com/documentation/developers-and-admins/security-guidelines>
  - When to read: an advisory step concerns authentication, roles, or permissions and the catalog has no matching action.
- **Logging**: <https://docs.kentico.com/documentation/developers-and-admins/development/logging>
  - When to read: judging what the Event log can and can't show for this project's logging configuration.
- **Reference – Management MCP capabilities**: <https://docs.kentico.com/documentation/developers-and-admins/api/management-api/reference-management-mcp-capabilities>
  - When to read: checking which instance data the Management MCP exposes (Event log, channels) before relying on it.
- **KentiCopilot security**: <https://docs.kentico.com/guides/development/kenticopilot/kenticopilot-security>
  - When to read: the user asks what data the review exposes to the AI assistant.
