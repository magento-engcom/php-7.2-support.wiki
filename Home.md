This is the project for implementing support of PHP 7.2 in Magento 2.

# Approach to Implementation

See [Approach to Implementation](https://github.com/magento-engcom/php-7.2-support/wiki/Approach-to-Implementation) for the requirements and restrictions of the implementation process.

# List of Issues

See [Issues Board](https://github.com/magento-engcom/php-7.2-support/projects/1) for the list of issues ready for development or in development.

Feel free to add an issue to [the list of issues](https://github.com/magento-engcom/php-7.2-support/issues) if you know such ones. Those will be reviewed by the core team to confirm before being taken to work.

## Labels

* `confirmed` - the issue exists and needs a fix, confirmed by Magento core team
* `blocker` - the issue blocks resolution of other issue(s). For example, the issue causes a fatal error, which terminates execution of the application and so blocks validation/fixing of other scenarios
* ` 3rd-party dependency` - the issue is caused by dependency on a 3rd-party library. For example, a library doesn't support PHP 7.2
* `deprecated` - usages of functionality deprecated in PHP 7.2

# Repository

There are the following branches in the repository:
* [2.3-develop](https://github.com/magento-engcom/php-7.2-support/tree/2.3-develop) - target branch for the fixes
* [workarounds](https://github.com/magento-engcom/php-7.2-support/tree/workarounds) - this is a branch with quick-fixes/workarounds to bypass fatal errors and other blockers. The purpose of this branch is to uncover as many issues as possible not waiting for final fixes of blocking issues

# Contact Information

**Status meeting**: every Thursday at 10am CST (4pm UTC) https://magento.zoom.us/j/804681785

**Slack channel**: [#feature-php-72](https://magentocommeng.slack.com/messages/C8KAJMF3R). Send an email to engcom@magento.com to join