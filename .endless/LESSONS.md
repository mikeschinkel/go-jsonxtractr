# Lessons Learned

A capture log of corrections, newest last. Entries are appended by
`endless lesson write`, which commits this file on the main checkout as it
writes — so recording a lesson never waits on a task landing, and never
dirties a worktree.

## Format

```
### [YYYY-MM-DD] One-line summary
<the lesson — what went wrong, why, and the rule that replaces it>
- **Project**: <project>
```

---

## Entries

### [2026-10-30] Keep backticks and double quotes out of a Release workflow description in go-pkgs
go-pkgs repos' release.yml pastes inputs.description unquoted into a shell echo (echo "${{ inputs.description }}"), so a backtick in it runs as command substitution and a double quote ends the string. When handing Mike a release description to paste into the workflow, write plain prose. Found while preparing go-jsonxtractr v0.1.2 (E-2432), 2026-10-30. E-2471/E-2474's generated workflows may change how the input is passed; check the release.yml in use.
- **Project**: go-jsonxtractr
