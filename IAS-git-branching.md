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

## Release
We create release following the git flow schema. The name of each release is prepended by a 'v' followed by three numbers, like v1.3.7.
All releases started with a 0 are those not yet ready to go in production. For them we do not create a branch.
Release v1.0.0 is intended to be usable in control room even if not complete. For such releases there will be a branch associated.

### Release numbering

The release numbering schema does not follow the classic [semantic versioning](https://semver.org/) schema because the &brvbar;AS is composed of many repositories. Managing releases across many repository is a known problem and there aremany articles in the web that mainly suggests to 
* avoid  multiple repositories in favor of a big monolithic repository; eventually splitting into many read-only repositories with tools like [splitsh](https://github.com/splitsh/lite)
* use [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

Both approaches have pros and cons as you can read in [Rotislav Vitek´s blog](https://blog.shopsys.com/how-to-maintain-multiple-git-repositories-with-ease-61a5e17152e0).