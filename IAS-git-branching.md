# Branching Model

## Branches and their use:
We adopt the **Git Flow** [branching model](http://nvie.com/posts/a-successful-git-branching-model/) suggested by [Vincent Driessen](http://nvie.com/about/):
* the **master** branch contains code ready to go on production
* the **develop** branch contains the code of the features that have been developed but not yet put in production
* the **feature** branches are used to develop new features, when the feature is finished the branch is closed and merged to *develop*. They follow the name convention: **feature/my_feature_name**
* the **hotfix** or **bugfix** branches are used to work on hotfixes and bugfixes respectively. Once finished they are merged to BOTH *develop* and *master*
* the **release** branches are used to make final adjustments when putting code in production, from *develop* branch to *master* branch

## git flow tool:
In order to facilitate this, we use the [git flow](https://github.com/nvie/gitflow) tool. To understand how to use git flow (a.k.a the workflow of git flow) check the [cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/) created by Daniel Kummer