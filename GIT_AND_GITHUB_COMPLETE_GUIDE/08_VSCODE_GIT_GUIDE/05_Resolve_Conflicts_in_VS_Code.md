# Resolve Conflicts in VS Code
When Git reports a conflict, VS Code marks the conflicted file and provides merge editor choices such as current, incoming and combined content (labels can vary by version). Read both versions, produce the intended final code, save, test and stage the resolved file.

```bash
git status
git add path/to/resolved-file
git status
```
Then complete the merge/rebase as indicated by Git. Never choose a side automatically without checking what it removes.
