The current recommended production version is [version 1.7.0](https://github.com/mlj/proiel-webapp/tree/rel-1.7.0).

Please see the [change log](https://github.com/mlj/proiel-webapp/blob/1.7-branch/ChangeLog) for an overview of recent changes. For further details see the commit log:

* [Between 1.6.0 and 1.7.0](https://github.com/mlj/proiel-webapp/compare/rel-1.6.0...rel-1.7.0)
* [Between 1.5.3 and 1.6.0](https://github.com/mlj/proiel-webapp/compare/rel-1.5.3...rel-1.6.0)
* [Between 1.4.1 and 1.5.3](https://github.com/mlj/proiel-webapp/compare/rel-1.4.1...rel-1.5.3)
* [Between 1.4.0 and 1.4.1](https://github.com/mlj/proiel-webapp/compare/rel-1.4.0...rel-1.4.1)

## Upgrading

The recommended upgrade path is from one minor version to the next, e.g. from version 1.4.x to 1.5.x. We do *not* recommend upgrading directly to higher versions, e.g. from version 1.4.x to 1.6.x, as this has not been tested.

Make sure that you are familiar with the changes that have been made before starting the upgrade. The change log will highlight any breaking changes and/or changes that will require manual intervention.

Start the upgrade by checking out a newer release from git:

```shell
git fetch origin
git checkout rel-1.6.0
```

Then upgrade dependencies and migrate the database:

```shell
bundle install
RAILS_ENV=production bundle exec rake db:migrate
```

## Versioning

In the git repository releases are tagged `rel-1.5.0`, `rel-1.5.1` etc. Each minor version is maintained on a separate branch which is called `1.5-branch`, `1.6-branch` etc.

The master branch is currently not ready for use.

## Version milestones

These are planned major versions and associated milestones:

* 1.x: Delegate all non-annotation tasks to other components (proiel, proiel-viewer, proiel-cli).
* 2.0: Update frameworks (Rails 5.0, modern JS libraries, Semantic UI)
* 3.0: Replace morphological representation and tokenisation tools (online POS tagging, probabilistic FSTs, lexically aware tokenisers)
* 4.0: Replace and unify annotation UIs (replace 'wizard' with a single-page app design)