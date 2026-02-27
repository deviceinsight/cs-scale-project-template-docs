---
description: cs-scale-project-template requirements before you execute the template
---

# Prerequisits

#### Required command line tools

* **jq** - [https://stedolan.github.io/jq/](https://stedolan.github.io/jq/)
* **az** - [https://docs.microsoft.com/en-us/cli/azure/install-azure-cli](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
* **grep** (version 3 or higher) - unix built-in command
* **npm** - version 8
* **node** - version 16
* **gpg** - [https://gnupg.org/download/](https://gnupg.org/download/)

{% hint style="info" %}
**Note for Mac users**: The various scripts and tools are written in Bash and use various GNU binaries. Some binaries are not present under macOS, or only with a limited feature set. MacOS users need to install the GNU binaries with following command:

`brew install bash coreutils grep`
{% endhint %}

Make sure you are logged in in your terminal using `az login`

Make sure you have a GiLlab account for device-insight that has "Developer" access to the [ng-environments](https://gitlab.device-insight.com/ng/ng-environments) repository.

Make sure you have an active VPN connection to Device Insight. You can validate your connection and a correct npm setup by executing the following

{% code overflow="wrap" %}
```
npx --registry=https://npm.device-insight.com/repository/npm-all @deviceinsight/cs-scale-project-template --version
```
{% endcode %}

The output should be `0.15.0` or higher. If this is not the case, clean your npx cache by removing everything inside of `~/.npm/_npx` (manually clearing the npx cache) and execute the command again.
