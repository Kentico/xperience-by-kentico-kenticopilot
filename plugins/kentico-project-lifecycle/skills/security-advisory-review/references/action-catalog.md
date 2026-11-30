# Action catalog

Map each advisory step and release-note item to one of these actions. Each action lists:

- **Applies when** – the evidence that makes the action apply.
- **Steps** – copy them into the guide's **How** list. Each step links to the documentation section that explains how to do it. Keep only the steps the evidence makes relevant; a step prefixed with a condition (*CI used*, *SaaS*, …) is included only when that condition holds, and the prefix is dropped.
- **Notes** – project-specific facts worth adding when the evidence shows them; skip notes that don't apply.

Kentico documentation is preferred. Microsoft Learn links cover ASP.NET Core and SQL Server steps that the Kentico docs leave to the platform.

## Update and fixes

### `update` – Update to the fixed version

- **Applies when:** the current version is in a vulnerability's affected range.
- **Steps:**
  1. [Back up the database, project folder and assets](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-process-overview)
  2. [Update the NuGet packages](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-nuget-packages)
  3. [Update the database and files](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-data-and-files)
  4. *CI used:* [Update the other development instances through CI](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-development-projects-with-continuous-integration)
  5. *SaaS:* [Deploy the update to the SaaS environment](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-projects-in-the-saas-environment)
  6. *Management API registered:* [Restart the Management MCP](https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects#update-the-management-mcp)
  7. [Check that the database status is Ready](https://docs.kentico.com/documentation/developers-and-admins/installation/check-the-database-status#reported-states)
- **Notes:** Name the target version. Mention the `update-xperience` skill. Link the release's *Manual update steps* when it has them.

### `workaround` – Apply the advisory's interim workaround

- **Applies when:** the update can't be applied right away and the advisory gives a workaround.
- **Steps:**
  1. [Apply the workaround]({advisory URL}#{vulnerability anchor}) – the advisory's *How to fix* section
  2. Link the documentation page the workaround names (for example the permission or setting it changes)
- **Notes:** Remove the workaround's restrictions after updating if the advisory says so.

### `code-review` – Adapt custom code to changed API behavior

- **Applies when:** the advisory names an API whose behavior changed and the project calls it.
- **Steps:**
  1. [Review the changed behavior]({advisory URL}#{vulnerability anchor})
  2. Link the documentation page of the API, found with the Kentico Docs MCP
- **Notes:** List the files that call the API.

### `config-change` – Add configuration the fix requires

- **Applies when:** the release notes or advisory require a configuration key and the key is missing.
- **Steps** (include the ones that apply):
  - *MJML includes used:* [Configure `MjmlInclude` root path and extensions](https://docs.kentico.com/documentation/developers-and-admins/development/builders/email-builder/develop-email-builder-components#configure-mjml-includes)
  - *No system email service domain:* [Set the service domain for system emails](https://docs.kentico.com/documentation/developers-and-admins/configuration/notifications#service-domain)
  - *No email client:* [Configure an SMTP server](https://docs.kentico.com/documentation/developers-and-admins/configuration/email-configuration#smtp-servers) or [SendGrid](https://docs.kentico.com/documentation/developers-and-admins/configuration/email-configuration#sendgrid-integration)
  - *Other keys:* the key's row in [Reference – Configuration keys](https://docs.kentico.com/documentation/developers-and-admins/configuration/reference-configuration-keys)
- **Notes:** SaaS manages the service domain itself.

### `manual-repair` – Repair data an update fix doesn't correct automatically

- **Applies when:** the release notes describe a fixed security issue that existing data may still carry (for example page permissions after a CI/CD restore) and the project uses the affected feature.
- **Steps:**
  1. [Read the release-note entry](https://docs.kentico.com/changelog#{release anchor}) – use the entry's own anchor when the changelog provides one
  2. Link the documentation section for the repair (for example [Edit page permissions](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/role-management/page-permission-management#edit-page-permissions) or [Restore permission inheritance](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/role-management/page-permission-management#restore-page-permission-inheritance))
- **Notes:** Say how to tell whether the project is affected.

### `cdn-purge` – Purge cached files from a CDN or reverse proxy

- **Applies when:** the advisory asks for it and the project uses a CDN or proxy.
- **Steps:**
  - *SaaS with the Xperience CDN:* nothing to do; Kentico purges the Xperience CDN after deployments ([Use your own CDN or WAF](https://docs.kentico.com/documentation/developers-and-admins/configuration/saas-configuration/use-your-own-content-delivery-network-or-web-application-firewall#how-it-works))
  - *SaaS with your own CDN:* [Purge your CDN's cache](https://docs.kentico.com/documentation/developers-and-admins/configuration/saas-configuration/use-your-own-content-delivery-network-or-web-application-firewall#configure-your-cdn-or-waf)
  - *Private cloud:* link the CDN provider's purge documentation when the provider is known; otherwise write the step `(not covered in docs)`
- **Notes:** Name the CDN found in the evidence.

## Investigation

### `event-log-review` – Review the Event log for signs of exploitation

- **Applies when:** any advisory has a conditional "if you suspect exploitation" step.
- **Steps:**
  1. [Open the Event log and filter by source and event code](https://docs.kentico.com/documentation/developers-and-admins/configuration/event-log)
  2. [Check the log size and object action settings](https://docs.kentico.com/documentation/developers-and-admins/configuration/event-log#configure-the-event-log)
  3. [Check which levels the logging configuration keeps](https://docs.kentico.com/documentation/developers-and-admins/development/logging#configure-logging)
  4. *SaaS:* [Review the Event log and Exceptions in Xperience Portal](https://docs.kentico.com/documentation/developers-and-admins/deployment/deploy-to-the-saas-environment/manage-saas-deployments#event-log-and-exceptions)
- **Notes:** Give the findings and the date range covered. This action decides whether the conditional actions below apply.

## Conditional rotations

### `headless-api-keys` – Replace headless API keys

- **Applies when:** conditional, and headless channels exist.
- **Steps:**
  1. [Create a new API key](https://docs.kentico.com/documentation/developers-and-admins/configuration/headless-channel-management#create-api-keys)
  2. [Update the consumers that send the key](https://docs.kentico.com/documentation/developers-and-admins/configuration/headless-channel-management#securely-use-api-keys)
  3. [Disable or delete the old key](https://docs.kentico.com/documentation/developers-and-admins/configuration/headless-channel-management#disable-api-keys)
- **Notes:** Name the headless channels. Keys are shown only once.

### `management-api-secret` – Rotate the management API secret

- **Applies when:** conditional, and the management API is registered.
- **Steps:**
  1. [Store a new secret of at least 32 characters in user secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets#set-a-secret)
  2. [Check that `AddKenticoManagementApi` reads it](https://docs.kentico.com/documentation/developers-and-admins/api/management-api/configure-management-mcp-server#enable-the-management-api)
  3. [Update `MANAGEMENT_API_SECRET` in every developer's MCP configuration](https://docs.kentico.com/documentation/developers-and-admins/api/management-api/configure-management-mcp-server#add-the-mcp-server)
- **Notes:** Name where the secret is read from. If the API is registered outside Development, flag `harden-deployment` as Required.

### `content-sync-secret` – Rotate the content sync secret

- **Applies when:** conditional, and content sync is configured.
- **Steps:**
  - *Private cloud:* [Set the same new secret on the source and the target](https://docs.kentico.com/documentation/developers-and-admins/configuration/content-sync-configuration#source-and-target-configuration)
  - *SaaS:* [Delete and recreate the connection in Xperience Portal](https://docs.kentico.com/documentation/developers-and-admins/configuration/content-sync-configuration#manage-synchronization-connections)
  - *SaaS with a local source:* [Copy the new connection secret to the local source](https://docs.kentico.com/documentation/developers-and-admins/configuration/content-sync-configuration#add-connections-from-local-development-environments)
- **Notes:** Source and target must change together.

### `other-secrets` – Rotate other application secrets

- **Applies when:** conditional, and keys for an email provider, external sign-in, storage or another service exist in configuration.
- **Steps:**
  1. Rotate the secret at the provider – link the provider's documentation when the provider is known; otherwise write the step `(not covered in docs)`
  2. Store the new value: [user secrets for development](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets#set-a-secret), [Azure Key Vault for deployed environments](https://learn.microsoft.com/en-us/aspnet/core/security/key-vault-configuration#secret-storage-in-the-production-environment-with-azure-key-vault)
  3. *SaaS:* [Use environment-specific settings files or deployment-time injection](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/administration-registration-and-authentication/administration-external-authentication#xperience-by-kentico-saas)
- **Notes:** List the key names found.

### `db-credentials` – Rotate the database credentials

- **Applies when:** conditional, and the connection string uses SQL authentication.
- **Steps:**
  1. [Change the SQL login's password](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-login-transact-sql#b-change-the-password-of-a-login)
  2. [Update `CMSConnectionString`](https://docs.kentico.com/documentation/developers-and-admins/configuration/reference-configuration-keys#connection-string), stored outside source control
  3. *`CMSHashStringSalt` missing:* [Re-sign macros](https://docs.kentico.com/documentation/developers-and-admins/configuration/macro-expressions/macro-signatures#re-sign-macros) – the connection string is the salt
- **Notes:** Not applicable with Windows or managed identity authentication.

### `hash-salt` – Rotate `CMSHashStringSalt` and re-sign macros

- **Applies when:** conditional on suspected exploitation (application secrets exposed).
- **Steps:**
  1. [Set a new random `CMSHashStringSalt` value](https://docs.kentico.com/documentation/developers-and-admins/configuration/macro-expressions/macro-signatures#configure-the-hash-salt-for-macro-signatures), stored outside source control
  2. [Re-sign macros with `--old-salt`](https://docs.kentico.com/documentation/developers-and-admins/configuration/macro-expressions/macro-signatures#re-sign-macros)
  3. *CI used:* [Set the same salt on every development instance](https://docs.kentico.com/documentation/developers-and-admins/ci-cd/continuous-integration#configure-instances-to-synchronize-macros)
  4. *CD used:* [Sign macros for each deployment target](https://docs.kentico.com/documentation/developers-and-admins/ci-cd/continuous-deployment#synchronize-macro-signatures)
  - *SaaS:* replace steps 1–2 with [the salt of the Xperience Portal project](https://docs.kentico.com/documentation/developers-and-admins/saas/xperience-portal#hash-string-salt-for-the-xperience-portal-project); the docs don't describe rotating it, so write "Ask Kentico support to rotate the salt `(not covered in docs)`"
- **Notes:** Prefer `--old-salt` over `--sign-all`: `--sign-all` also signs macros an attacker may have planted.

### `admin-passwords` – Reset administration user passwords

- **Applies when:** conditional on suspected exploitation, or required by an advisory.
- **Steps:**
  1. *No email client:* [Configure an SMTP server](https://docs.kentico.com/documentation/developers-and-admins/configuration/email-configuration#smtp-servers) or [SendGrid](https://docs.kentico.com/documentation/developers-and-admins/configuration/email-configuration#sendgrid-integration)
  2. *No service domain:* [Set the service domain for system emails](https://docs.kentico.com/documentation/developers-and-admins/configuration/notifications#service-domain)
  3. [Have each administrator reset their password through *Forgotten password*](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/user-management#reset-password)
  4. [Change your own password last](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/user-management#change-password)
  5. *Sign-out must be immediate:* [Shorten the security stamp validation interval](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/administration-registration-and-authentication/administration-forms-authentication#security-stamp-validation)
- **Notes:** Users with external sign-in are unaffected. A changed password signs that user out at the next security-stamp check (30 minutes by default).

### `data-protection-keys` – Rotate the ASP.NET Core Data Protection key ring

- **Applies when:** conditional, and the key ring is stored where the exposed data could include it.
- **Steps:**
  1. [Revoke the existing keys with `IKeyManager`](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-management#automatic-key-ring-refresh)
  2. [Restart every application instance so each reloads the key ring](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-management#automatic-key-ring-refresh)
- **Notes:** Signs out **every** user, including the operator. Put it last. SaaS: managed by `AddXperienceCloudDataProtection`; not applicable.

## Hardening

### `harden-deployment` – Deployment hardening

- **Applies when:** the evidence shows a gap. Add one step per gap found, from this list:
  - *`AllowedHosts` is `*`:* [Restrict `AllowedHosts` to your host names](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/host-filtering)
  - *Secrets in `appsettings*.json`:* [Use user secrets in development](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets#use-the-secret-manager-tool) and [Azure Key Vault in deployed environments](https://learn.microsoft.com/en-us/aspnet/core/security/key-vault-configuration#secret-storage-in-the-production-environment-with-azure-key-vault)
  - *Management API not limited to Development:* [Register it only in Development](https://docs.kentico.com/documentation/developers-and-admins/api/management-api/configure-management-mcp-server#enable-the-management-api)
  - *CI enabled on production:* [Disable Continuous Integration](https://docs.kentico.com/documentation/developers-and-admins/ci-cd/continuous-integration#command-line)
  - *Other gaps:* the matching item in the [Security checklist – deployment phase](https://docs.kentico.com/guides/architecture/xperience-implementation-handbook/security-checklists/security-checklist-deployment-phase#asp.net-core-application-settings)

### `harden-admin-auth` – Administration sign-in hardening

- **Applies when:** MFA isn't enabled for built-in authentication. Recommended only.
- **Steps:**
  1. [Enable MFA in `AdminIdentityOptions`](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/administration-registration-and-authentication/administration-forms-authentication#multifactorauthenticationoptions)
  2. [Tell administrators how to set up their authenticator](https://docs.kentico.com/documentation/developers-and-admins/configuration/users/user-management#initial-mfa-setup)

## Ordering rules

1. `update` (or `workaround` if the update must wait), then `config-change` and `code-review` that the update needs.
2. `cdn-purge` and `manual-repair` right after the update is deployed.
3. `event-log-review`, which decides whether the conditional actions apply.
4. Conditional rotations, least disruptive first: `headless-api-keys`, `management-api-secret`, `content-sync-secret`, `other-secrets`, then `db-credentials` and `hash-salt` together.
5. `admin-passwords` for other administrators, then the operator's own password.
6. `data-protection-keys` last: it signs everyone out.
7. Recommended hardening after all required and conditional actions.

## Gaps in Xperience to state, not work around

- There is no "change password at next sign-in" option, and administrators can't set other users' passwords. The *Forgotten password* flow is the supported path.
- Advisories don't list which secrets to rotate. List the secret-bearing keys found in the project instead of guessing.
