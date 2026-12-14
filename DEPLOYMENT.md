# Static releases · 14 December 2026

## Preflight

Use the native Terminal from the parent directory. Check `gh auth status` and `gh api user --jq .login` for srcincotta-com. Check each repository with `git status -sb`, `git remote -v`, `git fetch origin` and `git rev-list --left-right --count HEAD...origin/main`. With a clean tree and zero local-only commits, use `git merge --ff-only origin/main`. If either side diverged or a tracked or untracked path would be replaced, stop and compare. Keep local edits and index state. Never force push. A sandbox DNS error is not evidence of invalid authentication. Changes made through GitHub's contents API are already commits. Fetch those commits instead of committing the same files again.

Verify Cloudflare identity, account, active zone, script names, custom domains, Pages projects, DNS and Worker routes. The proxied wildcard already supplies DNS. Leave DNS, Access and unrelated deployments alone. Record the current deployment ID before a release.

## Release roots

- srcincotta-work-journal on work.srcincotta.com/* serves only index.html and dated YYYY/MM/DD/index.html pages from work/main. Add a dated page and link it from the archive.
- srcincotta-mail-directory on mail.srcincotta.com/* serves only websites/mail.srcincotta.com/index.html. Test links open drafts. Never include the private registry.
- srcincotta-portfolio-copy serves the two scoped paths on site.srcincotta.com from portfolio-archive/public. Keep the design page separate. Do not deploy the websites repository as a whole.

## Asset upload

Use the authenticated Cloudflare connector and [Workers Static Assets direct upload](https://developers.cloudflare.com/workers/static-assets/direct-upload/). Under /accounts/{account}/workers/scripts/{name}, POST /assets-upload-session with a manifest of every public path starting with / mapped to its byte size and first 32 hex characters of SHA-256 as hash. Verify content types. For each returned bucket POST multipart FormData to /accounts/{account}/workers/assets/upload?base64=true with the session bearer token and one base64 file part per hash, named by hash. For large transfers stage smaller manifests first, then request the complete manifest again. Upload any missing hashes. Keep tokens in memory.

PUT the script as multipart with a metadata JSON part containing compatibility_date 2026-10-01, assets.jwt set to the completion token and assets.config.html_handling set to force-trailing-slash. No code, database or paid plan is required. For new sites only, POST an unoccupied route under /zones/{zone}/workers/routes with pattern and script. On updates leave existing routes alone.

Verify HTTPS responses and page content at the archive, dated entry and each modified route. Check images and fonts, narrow and wide layouts, gallery navigation and 404 responses. Roll back the affected Worker to its recorded version in Deployments if checks fail. GitHub changes alone do not trigger a deployment.
