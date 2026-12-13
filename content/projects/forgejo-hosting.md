---
title: Forgejo hosting plan
type: project
status: seed
tags:
  - homelab
  - forgejo
  - self-hosting
---

# Forgejo hosting plan

## Recommendation

Host Forgejo on the existing VPS behind Traefik, back it up to Cloudflare R2, and run CI jobs on a separate machine or VM. This is a proposal, not a deployed or tested setup.

## Hosting

- Add a dedicated Forgejo stack to the homelab repository and deploy it using the existing stack management workflow.
- Use a dedicated PostgreSQL database and private application network. Persist both database and Forgejo data; document the actual deployment paths and recovery procedure.
- Route HTTPS through Traefik. Start with Git over HTTPS; SSH requires a separate port or additional SSH configuration because the host already uses port 22.
- Disable public registration unless needed. Consider Pocket ID OIDC for interactive login, retain an independently protected admin recovery method, and test Git, API, and runner access before adding proxy-level authentication.
- Keep an independent Git mirror for availability. A mirror does not back up issues, settings, secrets, or other Forgejo data.

## Backups to R2

R2 supports an S3-compatible API, so encrypted Restic backups are a reasonable fit with the existing homelab backup approach. R2 used as live object storage is not itself a backup.

- Create a dedicated bucket and narrowly scoped credentials; store the Restic password and recovery instructions independently of the VPS.
- Schedule a daily consistent backup. Forgejo recommends stopping the instance during backup to avoid inconsistencies between the database and files. Include the database, repositories, configuration and secret keys, attachments, LFS, packages, and any Actions data worth retaining; check the installed version's backup documentation and any external storage separately.
- Start with 7 daily, 4 weekly, and 6 monthly recovery points. Alert on failed or missed backups and test restores into an isolated environment periodically.
- Protect against compromised credentials deleting all history with an independently protected copy or a suitable R2 retention mechanism; test retention compatibility with Restic pruning first.
- Check [current R2 pricing](https://developers.cloudflare.com/r2/pricing/) before enabling it: storage, API operations, retention, and retrieval choices affect cost.

## CI/CD

- Use Forgejo Actions with a runner on a separate home server or dedicated VM, if available. An offline home runner cannot process jobs until it reconnects.
- Register runners narrowly, use disposable job environments, and limit concurrency. Do not give a runner with a Docker socket access to the production VPS: workflows could compromise the host and its other services.
- For untrusted pull requests, use strongly isolated disposable VMs without production secrets; containers alone are not a sufficient boundary for hostile jobs.
- Start by building and testing, publishing an image to an existing registry, then deploying with narrowly scoped credentials and protected production branches or approvals. Keep a recovery/deployment path independent of Forgejo.
- GitHub Actions workflows may need changes; test action availability, permissions, and integrations rather than assuming full compatibility.

## Open decisions

- Is there an always-on home machine suitable for running CI, or is a separate runner VM needed?
- Will workflows run only for trusted repositories, or also for outside contributors?
- What recovery time, backup frequency, and downtime during backups are acceptable?

## References

- [Forgejo backup and restore](https://forgejo.org/docs/latest/admin/setup/backup/)
- [Forgejo Actions deployment security](https://forgejo.org/docs/latest/admin/actions/security/)
- [Cloudflare R2 S3 compatibility](https://developers.cloudflare.com/r2/api/s3/api/)
