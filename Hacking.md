# Hacking on Raaz

## Code quality.

Have a look at the [Programming Guidelines on Haskell
Wiki][guidelines]. Use tools like [hlint][hlint].

## Workflow for hacking on Raaz.

The raaz system consists of a collection of haskell packages each in a
directory on its own. For each package there is a branch in the
repository where development would occur. For example if there is a
raaz-foo packaged there would be a branch foo where the commits.  At
the time of release all these branches would be merged to the master
branch and tagged. Please include in the commit message the changelog.

Once a change is commited to the main repository please do not
change/rebase -i it. Please use experimental branch for RFC's

## Experimental branch.

To facilitate collaboration, you may create and publish an
experimental branch on the github repository. By convention any branch
that starts with the name "x-" will be treated experimental. An
experimental brach may be deleted, rebased, renamed or merged.
However no rebasing/deleting should happen on the main branches.

### The Experimental branch `x-merge`

Recall that all package branches are to be merged to the master branch
before release. The `x-merge` is the special experimental branch which
is the merge of all the experimental package branches. In that sense
it is the snapshot of the latest commits (including the experimental
ones) on the repository. On a release, the `master` usually catches up
with `x-merge`.

As the name suggests the `x-merge` branch can be deleted, rebased and
modified as the other experimental branches progress. In fact the
`x-merge` branch will be deleted as often as there is a
snapshotting. This means the following:

1. Prepare to ignore the `x-merge` branch in a cloned repository

2. Never send a pull request to/from an x-merge branch. Chances are
   that the x-merge branch you started out with has been deleted
   and/or modified in between.

[guidelines]: <http://www.haskell.org/haskellwiki/Programming_guidelines>
[hlint]: <http://community.haskell.org/~ndm/hlint/>
