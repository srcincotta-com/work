# Domain infrastructure conventions

Use srcincotta.com as the reference project. Apply these conventions independently in each owner's environment. This document grants no access to any domain.

## Start a separate workspace

Use one workspace root and one Codex project per domain. Keep the repository names below where practical. Inspect existing files before adopting a layout and preserve established routes and conventions.

```
<domain-workspace>/
  work/
    index.html
    YYYY/MM/DD/index.html
    DEPLOYMENT.md
  websites/
    <hostname>/index.html
  media/
    README.md
    ARCHITECTURE.md
  providers/
    <provider>/
```

Keep private inventories, raw asset archives, recovery material and device data outside public repositories and deployment roots. Use a separate private workspace for each owner. Only share reviewed templates, documentation and synthetic tests.

## Ownership and identity

- Before a write, verify the Git author, authenticated GitHub owner, remote URL, branch, Cloudflare account, active zone and exact hostname. Review existing routes, domains, DNS and bindings for conflicts. Stop on a mismatch.
- Use separate account profiles, scoped authorizations, Access applications, allowlists, audiences, storage and recovery keys. Never copy identifiers, tokens, identity lists, cookies, private URLs or user records into a template. Sign-in to one domain confers no role in another.
- Keep approval for billing, DNS changes, public sharing and domain transfers with the relevant owner. A shared convention does not authorize modifications elsewhere.

## Journal and registry

Maintain a responsive archive linking dated pages. Each entry records the local date, completed work in order, verification results, public links, outstanding checks and any required Terminal commands. Keep secrets and personal details out of the journal. Update both the versioned source and the deployed pages, then verify the live content.

In the private register use one row per exact hostname. Record purpose, owner role, deployment status, access level, relevant public paths, repository, verification date and next action. Distinguish proposed, deployed, restricted and retired sites. Preserve singular and plural hostnames separately. Record the primary mailbox and alias mappings privately. A website entry does not establish DNS or mail delivery. Publish only an approved subset. Use shared Git exclusions, local checks and an explicit release file list.

## Media

Keep approved public assets in a dedicated static release tree. Store originals, metadata and backups separately. Inventory files, dimensions, order, credits and byte counts before choosing storage. Preserve source hashes. Rebuild in a clean directory and compare the release manifest before deployment. Reserve separate routes for a faithful copy and design experiments.

For private intake, validate identity and permissions before reading or writing. Keep public storage endpoints disabled. Separate immutable content identified by SHA-256 from capture events with device, dimensions and timestamps. Create objects conditionally, verify downloaded bytes, and retry incomplete events without overwrites. Test allowed and denied users, direct originals and signed-out sessions. Publication requires a separately reviewed derivative, explicit destination approval and a withdrawal plan.

## Releases and recovery

1. Inspect Git status and compare local and remote heads. Preserve uncommitted work. Fast-forward only when safe. Avoid duplicate local commits when using connectors.
2. Keep a deployment guide in each domain describing prerequisites, approved public directories, tests, route scope, version IDs in private records, rollback and the owner responsible for billing.
3. Deploy only the intended service. Verify content and negative access tests. Record the result in the journal. Preserve unrelated routes and email DNS.
4. Keep versioned encrypted backups off the source device. Check permissions and hashes, retain keys separately and rehearse restoration to an empty directory. Record when the last restore actually passed.
5. Track storage and request usage per account. Check provider pricing and allowances before repeating an implementation in a new account.
