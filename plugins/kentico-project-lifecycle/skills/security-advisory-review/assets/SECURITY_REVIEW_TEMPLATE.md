# Security update guide: {current version} → {target version}

> Contains this instance's security gaps. Don't commit this file or share it outside the team.

## Summary

- **Project:** {project name} · {SaaS | private cloud}
- **Versions:** current {current version} → target {target version} · database status: {Ready | UpdateRequired | not checked}
- **Advisories in scope:** {count} · highest severity: CVSS {score} {band}
- **Actions:** {n} required · {n} conditional · {n} recommended
- **Reviewed:** {date}

{If an advisory released after the target version affects the target, one line naming it and its fixed version.}

## Before you start

- [ ] [Back up the database, project folder and assets](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-process-overview).
- [ ] Event log covers {oldest date} – {newest date}{, or "not checked – {reason}"}.

## Actions

{One block per action, in the order set by the catalog's ordering rules. Group under the headings below and omit a heading only if it has no actions.}

### Update

#### {A1}. {Action title}

**{Required | Conditional | Recommended}** · CVSS {score} {band} · [{Advisory YYYY-MM-DD}: {vulnerability title}]({advisory URL}#{vulnerability anchor})

- **Why here:** {one line of evidence}
- **How:**
  1. [{Step, as a short imperative}]({docs URL}#{section anchor})
  2. [{Step}]({docs URL}#{section anchor})
- **Note:** {at most two lines of project-specific facts; omit if none}
- [ ] Done

### After the update

{Action blocks}

### If you suspect exploitation

{One line stating the condition and the Event log findings, then the action blocks.}

### Recommended hardening

{Action blocks; the severity part of the title line is omitted for actions not tied to an advisory.}

## Not applicable

| Advisory item | Reason |
|---|---|
| {advisory date – title} | {one line} |

## Couldn't determine

| Check | What to verify yourself |
|---|---|
| {check} | {one line} |

## Advisories reviewed

| Advisory | Vulnerability | CVSS | Affected | Fixed in |
|---|---|---|---|---|
| [{YYYY-MM-DD}]({advisory URL}#{vulnerability anchor}) | {title} | {score} {band} | {range} | {version} |

CVSS details beyond the base score (vector, CVE, CWE) are not published in Kentico advisories. Severity bands follow the [FIRST CVSS scale](https://www.first.org/cvss/).
