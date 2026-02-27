---
description: Example for a gitlab ci setup
---

# Gitlab Repositories

When you execute the cs-scale-project-template script to initialize the project, it will give you a structure that is built to support gitlab-ci pipelines for separated repositories. The default setup will be a monorepository with all of your subfolders being included. You will see one `.gitlab-ci.yml` file at the top including other yml files. You can also choose to execute the cs-scale-project-template with the option `--multirepo`.

{% hint style="info" %}
The `.gitlab-ci.yml` files in each project define pipelines to follow git flow. Meaning for example within `mycustomer-infra`:&#x20;

* pushing onto `develop` or `master` will deploy to the environment `int`
* pushing tags onto `master` will deploy to the environment `stage`
* running manual pipelines on tags will deploy to the environment `prod`

This is only the initial setup. You will probably want to make a couple of changes during project development
{% endhint %}

