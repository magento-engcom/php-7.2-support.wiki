# Assumptions

1. Both PHP 7.1 and 7.2 MUST be supported
2. Builds on `2.3-develop` branch are green at any given time

## Technical Requirements to Fixes

1. All fixes MUST follow:
   * [Magento Definition of Done](http://devdocs.magento.com/guides/v2.2/contributor-guide/contributing_dod.html)
   * [Technical guidelines](http://devdocs.magento.com/guides/v2.2/coding-standards/technical-guidelines.html)
2. All builds for the PR MUST be green
   * Travis CI - visible for the community
   * Internal Magento builds  - results provided by the Magento team, if there are any issues

# Work Breakdown Structure

## Fix Blockers

1. Main tests are run on PHP 7.1 environment during this stage
   1. Additional tests are run on temporary branches to prove that a specific fix solves the issue. Such branch may have workarounds to bypass other issues. All workarounds MUST be applied o top of the branch with the fix, so that no fix is missed during the merge
2. Make Composer pass environment requirements with PHP 7.2
   1. PHP requirements updated in `composer.json` to support 7.2
   2. Update 3rd-party libraries to support PHP 7.2

### `libs-upgrade` branch

`libs-upgrade` branch is used for a combination of issues that can't be fixed one by one. The branch will be merged to mainline (`2.3-develop`) when Definition of Done is met (tests are green, QA passed).

PRs merged to `libs-upgrade` branch can be found by [libs-upgrade search query](https://github.com/magento-engcom/php-7.2-support/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged+base%3Alibs-upgrade+).

Issues that should be merged to `libs-upgrade` branch have a note in the description:
> Important: Use libs-upgrade branch as base for this task and as target for the PR.

## Fix Other Backwards Incompatible Issues

These include all issues NOT marked with `deprecated` or `blocker` labels.

## Fix Issues Caused by Deprecated Functionality

These include all issues marked with `deprecated` label.