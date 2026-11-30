# Evidence sources

Check each source that is available. For every check, record what you looked at and the result, so the guide can cite it in one line. Never output a secret value: for configuration, report whether a key exists and where, never what it contains.

## Project and code

| Check | How | Feeds actions |
|---|---|---|
| Current version | `Kentico.Xperience.*` versions in the project file or `Directory.Packages.props` | Every action (applicability) |
| Database vs. application version | `dotnet run --no-build -- --kxp-db-status --format json` (only if already built) | `update` |
| SaaS hosting | `Kentico.Xperience.Cloud` package reference; `AddKenticoCloud` / `UseKenticoCloud` in startup code | All SaaS notes |
| Exposure of the inspected instance | `Properties/launchSettings.json` (`applicationUrl`, `ASPNETCORE_ENVIRONMENT`), hosting files | Condition line of conditional actions |
| Startup warnings | If the application is running, its console output at startup (for example a missing service domain warning) | `config-change`, `admin-passwords` |
| Admin authentication | `AdminIdentityOptions` (MFA, password and lockout options), external admin sign-in providers, `AdminSecurityStampValidatorOptions` | `admin-passwords`, `harden-admin-auth` |
| Management API | `AddKenticoManagementApi` and whether it is limited to the Development environment | `management-api-secret`, `harden-deployment` |
| Content sync | `ContentSynchronizationOptions` (source or target enabled) | `content-sync-secret` |
| Commerce or other APIs named in an advisory | Search the code for the API the advisory names (for example `IOrderCreationService.CreateOrder`) | `code-review` |
| Email Builder MJML includes | MJML templates using `<mj-include>` | `mjml-includes` |
| CDN or reverse proxy | Hosting configuration, deployment docs in the repository, or ask the user | `cdn-purge` |

Exclude `bin/` and `obj/` from code searches: generated files there produce false matches.

## Configuration (key names only)

Read `appsettings*.json` and environment-specific files as JSON and list **key paths only**. For each key below, report one of: set in `appsettings*.json`, set elsewhere (user secrets, environment variables, vault – infer from `UserSecretsId`, deployment files, or the user), or missing.

| Key | Why it matters |
|---|---|
| `CMSHashStringSalt` | Missing means the connection string is the salt, so a database password change invalidates macro signatures |
| `ConnectionStrings:CMSConnectionString` | Whether credentials are in plain text in source control. To tell Windows from SQL authentication, test the value in a script that prints only `true`/`false` (for example for `Integrated Security=true` or a `Password=` part); never print the string |
| `SystemEmailOptions:ServiceDomain` (or a restricted `AllowedHosts`) | Without it, password reset emails aren't sent |
| `AllowedHosts` | `*` allows any host |
| `MjmlInclude:RootPath`, `MjmlInclude:AllowedFileExtensions` | Required after the 2026-07-09 advisory when MJML includes are used |
| `Logging:XperienceEventLog:LogLevel` | Determines what the Event log can show |
| Any key whose name contains `Secret`, `Password`, `ApiKey`, `Key`, `Token` | Candidates for rotation; flag those stored in `appsettings*.json` |

Don't run `dotnet user-secrets list`: it prints values. Don't open `secrets.json` or `.env` files; their existence is enough.

## CI/CD

- `App_Data/CIRepository` present → Continuous Integration is used; every developer instance shares the hash salt.
- `<IncludedObjectTypes>` in a `repository.config` that lists object types instead of `<IncludeAll />` → new object types from the release notes must be added.
- `App_Data/CDRepository/repository.config` or a deployment script present → deployments carry macros that must be signed for the target.

## Event log (Kentico Management MCP)

Use `list_event_logs`. Check its parameters for filtering by date, type, or source before calling it.

The Management MCP exposes the Event log from version 31.11.0. On older versions the tool doesn't exist: list the Event log checks under *Couldn't determine*, point the user to the **Event log** application, and add an action to re-run the review after the update.

1. Find the oldest and newest entries to establish the **date range covered**. Report it in the guide.
2. Within the range, and especially around the advisory's disclosure date, look for:
   - Bursts of errors or warnings from authentication, membership, or user-management sources (failed sign-ins, lockouts, password resets nobody requested).
   - Exceptions containing SQL syntax errors or unexpected query fragments (injection attempts).
   - Errors on endpoints or features named in an advisory.
   - Administrator accounts created or roles changed unexpectedly (if *Log object actions* is enabled).
3. Summarize as counts, event types, sources, and time ranges. Never copy IP addresses, user names, emails, URLs with query strings, or full entries into the chat or the guide.

The Event log is limited by the *Event log size* setting and, by default, keeps only warnings and above from custom code. A clean log doesn't rule out exploitation.

Also use `list_channels` to find headless channels: each one may have API keys to rotate.

If the Management MCP has no tools, the application isn't running or the management API isn't enabled. List the Event log checks under *Couldn't determine*; don't enable the API yourself.

## Database (optional, read-only)

Only with the user's explicit approval, and only `SELECT` statements against a local or development database. Inspect the schema first; don't assume column names.

- Count enabled administration users, and how many use built-in (password) sign-in versus external sign-in.
- Report counts only. Don't put user names or emails in the guide unless the user asks for them.
