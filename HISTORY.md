# Website history

Short list of what changed on the live website, newest first.

| Date | What changed | Commit |
| --- | --- | --- |
| 1 Jan 2027 | Terms page: the line about prices now says that the cakes show prices and the juices do not, in all 4 languages. New date on that page. | `f7e6bc1` |
| 31 Dec 2026 | Website loads faster: pictures sized for the screen, letters (fonts) from our own address, first screen loads first. Same look, prices and texts. | `930f7b4` |
| 31 Dec 2026 | Prices: all cakes 250 IQD, only Extra Soslu 500 IQD | `d4316b9` |
| 28 Dec 2026 | Small 3D cake at the top of the first page | `41d3d42` |
| 28 Dec 2026 | Nine 3D cakes added: Mozaik, BOB and Extra Soslu | `9d150d6` |
| 1 Nov 2026 | Orange 1 L juice added | `2b26abd` |

All older changes are in the commit list of this repository.

## Backup of the original

The website as it was before the faster version is saved in the branch `backup-original-2026-12-31` (commit `d4316b9`). Do not delete that branch.

## How to go back to the original

This keeps the full history. It undoes the faster version and the Terms page change that was made on top of it:

```
git checkout main
git pull
git revert --no-edit f7e6bc1 930f7b4
git push origin main
```

The live website changes back after a few minutes. The old line on the Terms page ("does not show prices") comes back too, so correct it again afterwards.
