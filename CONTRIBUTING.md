# Contributing

New FIPs follow [FIP-0001](FIPS/fip-0001.md) and the checklist in the pull request template.

## Pull request titles

PRs are squash-merged, so the PR title becomes the commit message on `master`. Use one of these forms:

| Change | Title |
|---|---|
| New draft (no number yet) | `FIP-XXXX: <title>` (or `FRC-XXXX:`) |
| Content change to a FIP or FRC | `FIP-NNNN: <change>`, e.g. `FIP-0124: Disable creation of payment channel actors` |
| Status change | `FIP-NNNN: Update to <Status>`, e.g. `FIP-0123: Update to Accepted` |
| Several FIPs, same change | `FIP-0121, FIP-0122: Update to Final` |
| FIP editor list | `FIP-0001: Add <name> as a FIP editor` or `FIP-0001: Remove <name> as a FIP editor` |
| README, templates and other repository docs | `docs: <change>` |

- Use the four-digit number with a hyphen (`FIP-0123`, not `FIP 123` or `fip-0123.md`).
- Use the status names from FIP-0001: Draft, Last Call, Accepted, Final, Active, Deferred, Rejected, Superseded.
- Start the part after the colon with a capital letter, in the imperative, with no full stop.
- Before squash-merging, make sure the title follows these forms.
