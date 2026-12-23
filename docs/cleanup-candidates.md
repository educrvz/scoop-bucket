# Cleanup candidates (dead-code audit, 2026-12-23)

**Status: recommendation only. Nothing has been deleted.** Consider these items when you next work on
this project. Re-check each item before acting on it: the evidence below was gathered on commit
`b932325` on 2026-12-23 and may have drifted.

- **Proven**: no imports, dynamic references, scripts, CI or scheduled jobs, or callers in Edu's other repos
  and skills were found.
- **Unproven**: it looks dead, but something is still missing (usually a deployed route, a manual use, or Edu's
  confirmation). Close that gap first.
- **Retired AI models**: these need an upgrade, not a deletion.

## How to remove an item without losing history

1. **Tag before deleting.** On the last commit that still has the files, run
   `git tag -a archive/<yyyy-mm>-<topic> -m "<what, why, audit date>"` and then `git push origin --tags`.
   A tag keeps the files reachable even if branches change later.
2. **One small PR per item.** Run the tests before and after. In the PR description, and in `docs/ARCHIVE.md`
   (create it if it doesn't exist), record the tag, the paths and the restore command:
   `git checkout archive/<tag> -- <path>`.
3. **Large binaries and data** that someone may still want: attach them to a GitHub Release on that tag
   (or move them to Drive) instead of keeping them in the tree. Deleting files from the tree does not make
   the clone smaller. Only a history rewrite does that, and it is not recommended.
4. **Docs that carry useful history**: move them to `docs/archive/` with a one-line "superseded by …"
   header instead of deleting them.
5. When an item is done or rejected, update this file and add a `PROGRESS.md` entry.

The cross-repo summary of all 51 repos is in Edu's Notion task "Dead-code cleanup across all repos".

## Findings

### Unproven
| candidate | why it looks dead | what's missing |
|---|---|---|
| whole repo (`bucket/shopper-pp-cli.json`, frozen at v1.1.0) | 14f3c44 removed the `scoops:` publisher from shopper-pp-cli's goreleaser, and the CLI's README offers only npx and `go install` | Windows users may have installed from it. Archive the repo rather than delete it, after a deprecation note. |
