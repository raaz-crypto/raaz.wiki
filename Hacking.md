# Hacking on Raaz

1. [[Coding Style]]
2. [[Working with git]]

## The Travis build system.

We now use the [travis] continuous build system. The
[travis build][travis-raaz] is entirely fired by the `Makefile` that
exists in the root directory.

```bash
make install # travis install and tests the raaz package.
```

The command `make clean` will remove all installed raaz packages.

The current build status is indicated by the icon

[![][travis-status]][travis-raaz]. Click on it to for details.

[travis-status]: <https://travis-ci.org/raaz-crypto/raaz.png> "Build status"

[travis-raaz]: <https://travis-ci.org/raaz-crypto/raaz>

[stylish-haskell]: <https://github.com/jaspervdj/stylish-haskell>

[guidelines]: <http://www.haskell.org/haskellwiki/Programming_guidelines>
[hlint]: <http://community.haskell.org/~ndm/hlint/>

[travis]: <https://travis-ci.org/>
[hsenv]: <https://github.com/Paczesiowa/hsenv>
