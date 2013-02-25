# Hacking on Raaz

## Sending pull requests.

Please send your pull requests to me
(i.e. piyush-kurur  at github). Please make sure of the following
before sending pulls.

1. Follow, as much as possible, the guidlines in [Programming
   Guidelines on Haskell Wiki][guidelines]. Use tools like
   [hlint][hlint].

2. Make sure that your version compiles, and the tests succeeds. We
   have a continuous build system set up at Travis so we would not
   merge unless Travis build succeeds. However, it is good to try building
   and testing it yourselves before sending the pull request. See the section
   on travis build for more details

3. Make sure that there are no trailing newlines or blanks in the end
   of the file. An easy way to ensure this is to enable the git hook
   called pre-commit. If you are in the root directory of the
   repository, the following command will do the trick. For more
   information see
   <http://git-scm.com/book/en/Customizing-Git-Git-Hooks>

```bash
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit
```
   
4. Separate sematic patches (patches that add
   feature/fixes a bug etc) from cosmetic patches (fixing
   typos). Documentation changes (other than typos) need to be
   considered as semantic patch as they alter the semantics (in the
   human terms)

5. For bug fixes against issues use fixes #issue-number in the commit
   messages so that the issues is closed.

6. Developement happens in the experimental branches. I (i.e. ppk)
   usually put half baked idea on to the experimental branches so that
   others can get to see what is happening. Most likely you would need
   to send the patch to one of these experimental branches
   (appropirately rebased). The execption is the branch `x-merge`
   whose only purpose is to merge all the package branches so that one
   can browse a coherant source on github. Do not ever send pull
   requests to `x-merge`. For more details refer to the description of
   Experimental branches and `x-merge`.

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
experimental branch on the github repository. By convention, any
branch that starts with the name "x-" will be treated experimental. An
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

## The Travis build system.

We now use the travis continuous build system. The travis build is
entirely fired by the Makefile that exists in the root directory. You
can try them out yourselves (before sending a pull request for
example) by the following commands.


```bash
make install # this is what the travis install command runs
make test    # this is what the travis script command runs

```

The current build status is indicated by the icon
[![][travis-status]][travis-raaz]. Click on it to for details.

[travis-status]: <https://travis-ci.org/piyush-kurur/raaz.png> "Build status"

[travis-raaz]: <https://travis-ci.org/piyush-kurur/raaz>


[guidelines]: <http://www.haskell.org/haskellwiki/Programming_guidelines>
[hlint]: <http://community.haskell.org/~ndm/hlint/>
