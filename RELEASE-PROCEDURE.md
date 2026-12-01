# How to notes

## New versions

Manually add one version:

1. Grab build config from either:
	- <https://github.com/mdX7/ngdp_data/>
	- <https://github.com/mdX7/ribbit_data>
2. `.\CascView.exe /online "D:\Work-BUILDNUMBER\*w3t*us*ae5...4fd"`
	- CascView may be picky about having a separate folder each. It's best to have a new folder per build to avoid weird errors.
3. Go to scripts/ folder
4. Extract & wait `war3.w3mod:scripts` (make sure the extract path is correct for the current build number)
5. Extract `war3.w3mod:_balance\custom_v0.w3mod:scripts`
6. Extract `war3.w3mod:_balance\melee_v0.w3mod:scripts`
7. Put the extracted files in `/jass-history/war3extract/<tag name>`
8. Commit
9. Add tag name to `version-list-sorted.txt`
10. Copy-paste & replace folder contents into `/jass-history/timeline/`
11. Commit as `version: <tag name>`
12. `git tag <tag name>`
13. git push && git push --tags
	- this way the diff commit only contains the `timeline/` changes

## Verify a Reforged snapshot

Record the product (`w3` for live or `w3t` for the test realm), game version,
build configuration key, and extractor version with the archive commit. Keep
the paths for base, custom, and melee scripts from the extraction steps above.
Check that the `timeline/` tree has the same path inventory before tagging the
timeline commit. Review any added or removed path against the source build.

You can replay the archive check on the verified live `3.0.1.24370` import.
It used `casc-ts` and build configuration `dd382f4ea7c51b38468f31d4d97f4986`.
Use the tag to keep the verification tied to that snapshot.
[Import PR #2](https://github.com/wurstscript/jass-history/pull/2)

```sh
tag=Reforged-v3.0.1.24370-w3-dd382f4
git rev-parse "${tag}^{commit}"
git ls-tree -r --name-only "${tag}:timeline" | wc -l
git diff --exit-code --ignore-space-at-eol "${tag}:war3extract/${tag}" "${tag}:timeline"
git diff --name-status "${tag}^:timeline" "${tag}:timeline"
```

The tag resolves to `1d81a69bba954cd522d9a780b94a4eaee960a936` and the
timeline has 378 paths. The archive comparison tolerates the line-ending
differences in `scripts/prologue03` and `scripts/reforgedcampaignaiupdates`.
The last command compares the timeline with the preceding archive commit
and reports `M scripts/common.j`. A fresh extraction also needs the matching
game build.

## Downstream projects

1. Update jassdoc
2. For common.j + blizzard.j changes: Update Notepad++ syntax highlighter
