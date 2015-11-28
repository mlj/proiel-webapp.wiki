**The current recommended production version is [version 1.6.0](https://github.com/mlj/proiel-webapp/tree/rel-1.6.0).**

## Branches and tags in the git repository

In the git repository releases are tagged `rel-1.5.0`, `rel-1.5.1` etc. Each minor version is maintained on a separate branch which is called `1.5-branch`, `1.6-branch` etc.

The master branch is currently not ready for use.

## Upgrading

The recommended upgrade path is from one minor version to the next, e.g. from version 1.4.x to 1.5.x. We do *not* recommend upgrading directly to higher versions, e.g. from version 1.4.x to 1.6.x, as this has not been tested.

Upgrade by checking out the new release from git:

```shell
git fetch origin
git checkout rel-1.6.0
```

Then upgrade dependencies and migrate the database:

```shell
bundle install
RAILS_ENV=production bundle exec rake db:migrate
```

Make sure to read the [change log](https://github.com/mlj/proiel-webapp/blob/1.5-branch/ChangeLog) before upgrading for an overview of user-visible changes.

For further details of each change see the commit messages in the git repository:

* [Between 1.4.0 and 1.4.1](https://github.com/mlj/proiel-webapp/compare/rel-1.4.0...rel-1.4.1)
* [Between 1.4.1 and 1.5.3](https://github.com/mlj/proiel-webapp/compare/rel-1.4.1...rel-1.5.3)
* [Between 1.5.3 and 1.6.0](https://github.com/mlj/proiel-webapp/compare/rel-1.5.3...rel-1.6.0)
* [Between 1.6.0 and 1.7.0 (unreleased)](https://github.com/mlj/proiel-webapp/compare/rel-1.6.0...1.7-branch)
