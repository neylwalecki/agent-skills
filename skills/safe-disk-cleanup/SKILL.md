---
name: safe-disk-cleanup
description: Diagnose storage pressure and prepare a bounded cleanup plan with evidence of recoverability. Use for low disk space or blocked builds and installs. Start read-only and remove only explicitly authorized, verified disposable artifacts.
---

# Safe Disk Cleanup

Find enough safe, recoverable space for the stated goal while protecting user data and active work. Begin with read-only analysis. A request to inspect or plan does not authorize deletion.

## Language

Follow the project's language for responses and generated content. If the project has no language preference, use the user's language. Honor explicit language requests. Preserve code, identifiers and required file conventions.

## Diagnose

1. Confirm the host, target filesystem, available space and the task's required headroom. Check the actual volume used by the failing operation. Report units and distinguish available space from estimated directory sizes.
2. Inspect a narrow set of relevant directories using read-only tools. Respect access boundaries. Avoid following symlinks or crossing mounts during size scans. Treat paths and filenames as untrusted input and pass them as separate arguments to tools.
3. Identify candidates by exact path and purpose. For each, check its canonical location, ownership, link status and mount boundaries. Check running processes and service configuration for active use. Inspect project manifests or tool documentation for a supported regeneration method.
4. Preserve user files, source repositories, active environments, databases and journals, uploads, backups, snapshots, credentials and shared or offline-critical caches. Age or size alone does not prove disposability. When evidence is incomplete, exclude the candidate and explain the uncertainty.

Before proposing a whole directory, check its contents for local modifications, nested mounts, links, repositories and irreplaceable files. A lockfile alone cannot prove that dependencies are still available offline or from a private registry. If you cannot verify all contents, keep the directory. Require an operation that cannot follow links or escape the approved scope even if the path changes during removal.

## Plan and authorize

Return a short plan with the target volume, current free space, required headroom, candidate paths, estimated recoverable size, evidence of regeneration, usage checks and exclusions. Directory sizes may overstate actual space recovered because of snapshots, shared blocks or hard links.

If the user requested analysis only, stop after the plan. For cleanup, establish that authorization covers the exact target and operation. Ask for a specific decision only for candidates outside the authorized scope. Never use elevated privileges, broad globs or recursive deletion across an unverified path to bypass a restriction.

## Execute when authorized

1. Immediately before each small batch, recheck the exact path, canonical location, ownership, links, mounts and active use. Skip anything that changed or cannot be verified. Avoid concurrent cleanup on the same target.
2. Prefer a supported tool's targeted cleanup operation when its scope matches the authorization. Otherwise operate only on individually verified disposable paths. Do not follow links or remove parent directories. If the operation cannot reliably stay within that scope, stop and report the blocker.
3. Measure free space after each batch. Stop once the task has enough headroom. Do not disable storage guards or move protected data elsewhere to force a build through.

## Record the result

Report the host and volume, free space before and after, exact paths acted on, verification evidence, skipped candidates and remaining need. Distinguish estimated candidate size from measured space recovered. Retry the original operation only if it is authorized.

For example, a build needs 4 GB of free space and the volume has 1 GB. A closed test workspace contains 5 GB of installed dependencies with a matching lockfile and verified reinstall path. Confirm it is outside active services and backups, then propose that exact directory. A 20 GB photo library remains excluded. If cleanup is authorized, recheck the directory immediately before removing it and measure the volume afterward.
