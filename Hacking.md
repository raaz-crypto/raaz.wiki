# Hacking on Raaz

## Sending pull requests.

Please send your pull requests to me
(i.e. piyush-kurur  at github). Please make sure of the following
before sending pulls.

1. Follow, as much as possible, the guidlines in [Programming
   Guidelines on Haskell Wiki][guidelines]. Use tools like
   [hlint][hlint].

2. By default emacs uses the GNU style of indentation for C code. I
   (piyush-kurur) really cannot stand this style. Please use the linux
   kernel style. Here is the relevant portion of my `.emacs`

         ;; C coding style
         ;;
         (setq c-default-style "linux"
               c-basic-offset 4)

   For vim users set the following in the `vimrc`

         set tabstop=4 shiftwidth=4 expandtab

2. Make sure that your version compiles, and the tests succeeds. We
   have a continuous build system set up at Travis so we would not
   merge unless Travis build succeeds. However, it is good to try
   building and testing it yourselves before sending the pull
   request. See the section on travis build for more details

3. Make sure that there are no trailing blanks at the end of lines and
   string of newlines at the end of the file. An easy way to ensure
   this is to enable the git hook called pre-commit. If you are in the
   root directory of the repository, the following command will do the
   trick. For more information see
   <http://git-scm.com/book/en/Customizing-Git-Git-Hooks>

         mv .git/hooks/pre-commit.sample .git/hooks/pre-commit

4. Make sure that all lines end with `\n` instead of `\r\n`. In case
   you are using windows, please consider setting `core.autocrlf`
   true. The suggested settings for a windows user are

        git config core.autocrlf true
        git config core.safecrlf warn

5. Separate sematic patches (patches that add
   feature/fixes a bug etc) from cosmetic patches (fixing
   typos). Documentation changes (other than typos) need to be
   considered as semantic patch as they alter the semantics (in the
   human terms)

6. For bug fixes against issues use fixes #issue-number in the commit
   messages so that the issues is closed.

7. From time to time I (i.e. ppk) might push experimental branches to
   the main repository. These are usually half baked idea and might be
   deleted in a future event. While you can collaborate by sending
   pull requests on the experimental branches, be aware that the
   branch might get rebased and/or deleted if the experiment was a
   disaster.

## Workflow for hacking on Raaz.

The raaz system consists of a collection of haskell packages each in a
directory on its own. Usually commits gets merged to the master
branch.  Normally, for simple patches you might want to send the pull
requests to the master branch. However, in case of collaboration on an
experimental branch, please feel free to send me pull requests there
as well.

## Experimental branch.

Experimental branches as the name suggests are to try out certain
features which are half backed. By convention, any branch that starts
with the name "x-" will be treated experimental. An experimental
branch may be deleted, rebased, renamed or merged.  However no
rebasing/deleting should happen on the main branches.

## The Travis build system.

We now use the [travis] continuous build system. The
[travis build][travis-raaz] is entirely fired by the `Makefile` that
exists in the root directory. The travis build starts by making a
local repo with all raaz packages in the directory `local-repo` of the
repository. For the build to work, your cabal config should contain
the following configuration line

```bash
$ cat ~/.cabal.config
...
local-repo: /path/to/raaz/local-repo
...
```

If you are using [hsenv] or some such virtual environment update the
appropriate cabal config file.  The build target make install should
then install all the raaz packages from the `/path/to/raaz/local-repo`
and if need the dependencies.


```bash
# set up the appropriate local-repo directory
make install # this is what the travis install command runs
make tests   # this is what the travis script command runs

```

The command `make clean` will remove all installed raaz packages and
clean up the local-repo.

The current build status is indicated by the icon
[![][travis-status]][travis-raaz]. Click on it to for details.

[travis-status]: <https://travis-ci.org/piyush-kurur/raaz.png> "Build status"

[travis-raaz]: <https://travis-ci.org/piyush-kurur/raaz>


[guidelines]: <http://www.haskell.org/haskellwiki/Programming_guidelines>
[hlint]: <http://community.haskell.org/~ndm/hlint/>

[travis]: <https://travis-ci.org/>
[hsenv]: <https://github.com/Paczesiowa/hsenv>
