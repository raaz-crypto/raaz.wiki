## Coding style.

1. Follow, as much as possible, the guidlines in
   [Programming Guidelines on Haskell Wiki][guidelines]. As much as
   possible the code should compile and haddock with out
   warnings. Also use tools like [hlint][hlint] and
   [stylish-haskell][stylish-haskell]

2. By default emacs uses the GNU style of indentation for C code. I
   (piyush-kurur) really cannot stand this style. Please use the linux
   kernel style. Here is the relevant portion of my `.emacs`

         ;; C coding style
         ;;
         (setq c-default-style "linux"
               c-basic-offset 4)

   For vim users set the following in the `vimrc`

         set tabstop=4 shiftwidth=4 expandtab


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


[![][travis-status]][travis-raaz]. Click on it to for details.

[travis-status]: <https://travis-ci.org/raaz-crypto/raaz.png> "Build status"

[travis-raaz]: <https://travis-ci.org/raaz-crypto/raaz>

[stylish-haskell]: <https://github.com/jaspervdj/stylish-haskell>

[guidelines]: <http://www.haskell.org/haskellwiki/Programming_guidelines>
[hlint]: <http://community.haskell.org/~ndm/hlint/>

[travis]: <https://travis-ci.org/>
[hsenv]: <https://github.com/Paczesiowa/hsenv>
