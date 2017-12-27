This is the project for implementing support of PHP 7.2 in Magento 2.

# List of issues
- [All open issues](https://github.com/magento-engcom/php-7.2-support/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen)
- [Confirmed](https://github.com/magento-engcom/php-7.2-support/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aconfirmed)
- [Confirmed and not assigned to anybody](https://github.com/magento-engcom/php-7.2-support/issues?q=is%3Aissue+is%3Aopen+label%3Aconfirmed+no%3Aassignee)

Feel free to add an issue to the list if you know such ones. Those will be reviewed by the core team to confirm before being taken to work.
All confirmed issues are open for assignments. `blocker` issues should be resolved first.

# Repository

There are the following branches in the repository:
* [2.3-develop](https://github.com/magento-engcom/php-7.2-support/tree/2.3-develop) - target branch for the fixes
* [workarounds](https://github.com/magento-engcom/php-7.2-support/tree/workarounds) - this is a branch with quick-fixes/workarounds to bypass fatal errors and other blockers. The purpose of this branch is to uncover as many issues as possible not waiting for final fixes of blocking issues

# Labels

* `confirmed` - the issue exists and needs a fix, confirmed by Magento core team
* `blocker` - the issue blocks resolution of other issue(s). For example, the issue causes a fatal error, which terminates execution of the application and so blocks validation/fixing of other scenarios
* ` 3rd-party dependency` - the issue is caused by dependency on a 3rd-party library. For example, a library doesn't support PHP 7.2
* `deprecated` - usages of functionality deprecated in PHP 7.2. Low priority issues