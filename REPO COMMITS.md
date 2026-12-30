# Contribution share by repository

Share of changed lines (added + deleted) across all branches, merge commits
excluded. Measured 2026-12-30.

These are raw `git` numbers. They include lockfiles, generated code, and
vendored files, so read them as a rough share of the work, not as a count of
hand-written code. Other contributors are shown as a group; their names and
addresses are not listed here.

| Repository | Total changed lines | Jon Snyder | Other contributors | Bots |
| --- | ---: | ---: | ---: | ---: |
| factiii.com | 5,605,742 | 59.46% (3,333,034) | 39.08% (2,190,758), 8 people | 1.46% |
| greasemoto.com | 4,528,094 | 95.00% (4,301,480) | 5.00% (226,603), 3 people | 0.00% |
| link3d.io | 1,054,081 | 67.61% (712,670) | 32.39% (341,403), 4 people | 0.00% |
| taptrack.io (web) | 1,974,555 | 39.59% (781,661) | 60.41% (1,192,894), 1 person | — |
| taptrack.io (mobile) | 92,400 | 30.20% (27,909) | 69.80% (64,491), 1 person | — |

## How it is measured

Run this in a repository. Set `ME` to a pattern that matches your own commit
addresses. It prints your share and the combined share of everyone else, and
never prints an address.

```sh
ME='jsnyder10|jons-Mac'
git log --all --no-merges --pretty='@%ae' --numstat | awk -v me="$ME" '
  /^@/ { mine = ($0 ~ me); next }
  /^[0-9]+\t[0-9]+\t/ { n = $1 + $2; total += n; if (mine) own += n }
  END {
    if (!total) { print "No lines tracked"; exit }
    printf "Total changed lines: %d\n", total
    printf "Mine:   %6.2f%%  %d\n", own / total * 100, own
    printf "Others: %6.2f%%  %d\n", (total - own) / total * 100, total - own
  }'
```
