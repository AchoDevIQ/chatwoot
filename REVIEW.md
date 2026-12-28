# Code review instructions

These instructions apply to every code review of this repository. Read `AGENTS.md` first.

## Security checklist

Go through this list in every code review, whatever the size of the change. Skip only what the
change can't affect, and read the callers when the diff alone doesn't show where a value comes
from. An item that fails is a **blocker**, reported with the input that breaks it. State in the
summary that the checklist was done and what you couldn't check.

### Injection and input

- [ ] SQL values are bound as parameters. Nothing from outside is interpolated, and column,
      table and sort names come from an allowlist.
- [ ] No `eval`, `new Function`, or shell command built from input. File paths and storage keys
      can't escape their folder.
- [ ] Controllers use strong params, never `permit!` or raw `params`, in queries and updates.
- [ ] Records are loaded through the current account and authorised with a policy.

### Access

- [ ] Every new route, action, job or webhook checks who is calling. Controller actions are
      public endpoints even when no button calls them.
- [ ] The caller may act on **this** record: the owner, tenant and role are checked on the
      server, and the identity comes from the session or token, not from the request.
- [ ] A request can't set fields it shouldn't: role, owner, price, balance, status.
- [ ] Webhooks verify their signature or token and refuse when the secret isn't configured.

### Secrets and data

- [ ] No secrets, tokens or real student data in code, tests, logs, error messages or the
      browser bundle. A missing secret fails; it has no default value.
- [ ] Responses return only the fields the screen needs: never password hashes, codes, tokens or
      whole user documents, including through serializers and `as_json`.
- [ ] Errors sent to clients carry no stack trace, query or internal message.

### Web and limits

- [ ] URLs the server fetches or redirects to come from an allowlist. HTML from outside is
      sanitised.
- [ ] Sign-in, one-time codes, redeem codes and costly endpoints are rate-limited. Lists,
      uploads and page sizes have a limit.

### Dependencies and configuration

- [ ] New packages are needed, maintained and not look-alikes. Lockfile changes match the change
      to `Gemfile` or `package.json`.
- [ ] New endpoints, buckets, CORS rules and permissions are as narrow as they can be.
